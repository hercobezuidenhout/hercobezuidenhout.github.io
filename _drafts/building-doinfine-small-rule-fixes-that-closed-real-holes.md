---
layout: post
title: "Building Doinfine: Four Small Rule Fixes That Closed Real Holes"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, firestore, security]
excerpt: Locking down the rules exposed a public block list, leftover invites, a broken unreport and a membership check that could not run. Here is how each one got fixed.
---

Writing strict security rules is not the end of the work. It is the start of a treasure hunt. The moment I made the rules deny by default, the app started showing me all the places where it was doing something it should not.

I found four. None of them were dramatic, but three of them were real leaks or real breakage. Here is what each one was and how I fixed it.

## 1. The block list was public

The original shape of blocking was a `blockedUsers` array on the user document: `users/{userId}.blockedUsers`.

That sounds fine until you remember that every signed-in user can read every user document, because the app needs to show member names in a group. So every signed-in user could read every other user's block list. In a small app for friend circles, your block list is sensitive. It says who you have a problem with.

The fix was to move it into a subcollection:

`users/{userId}/blocked/{blockedUserId}`

Each document has `userId`, `reason` and `createdAt`. The rules only allow the owner of the parent user document to read, create, update or delete these documents. The field checks are tight: `userId` must match the document id, `reason` must be a string of at most 1000 characters, and `createdAt` must be a timestamp.

In the app, `user_repository_firebase.dart` now reads, blocks and unblocks through the `blocked` subcollection, and it no longer reads `blockedUsers` from the user document. Blocking overwrites the document for that user id, so blocking the same person twice does not create duplicate entries.

The rules also stop anyone from writing `blockedUsers` to the user document again. Only `name` and `photoUrl` can be written there now.

## 2. Group delete left invites behind

The app used to delete a group's invites itself when a group was deleted. When I denied invite deletes in the rules, that client code broke.

The invites had to go somewhere. They cannot stay: an invite for a group that no longer exists is junk, and worse, an invite id is a link. Rules cannot run a query like "find all invites where groupId is this". A client can only delete a document it knows the id of.

So the cleanup moved to a Cloud Function called `cleanupGroupInvites`:

```ts
export const cleanupGroupInvites = functions.firestore
  .document("groups/{groupId}")
  .onDelete(async (_snapshot, context) => {
    const db = getFirestore();
    const deleted = await deleteInvites(db, "groupId", context.params.groupId);
    functions.logger.info("Group invites deleted", {
      groupId: context.params.groupId,
      invites: deleted,
    });
  });
```

It triggers when a group document is deleted, finds every invite where `groupId` matches, and deletes them in batches. The client still deletes the group document, the member documents, the post documents and the Storage files. It just no longer touches invites.

There was one ordering detail that mattered. The client deletes Storage files **before** the Firestore documents. The Storage delete rule checks that the caller is the group owner, and that check reads the member document in Firestore. If the member document is already gone, the owner check fails and the files stay behind forever. So the files go first, while the owner document still exists.

And the deploy order had to change: functions first, then rules, then app. Otherwise clients start deleting groups before the function is deployed and the invites leak.

## 3. Unreport was doing the wrong thing

The report flow stores two things on a post: a list of user ids called `reportedBy` and a list of report entries with a reason and timestamp in `reports`.

When a user unreports a post, `unreportPost` in `post_repository_firebase.dart` removes the user from `reportedBy`. The old code rewrote the list. The fix was to use `FieldValue.arrayRemove` so only that one id is removed.

The rule for unreporting also had a subtle part. Setting `reported` to false when other people still report the post would hide the post from the moderation view. So the rule allows an unreport only if:

- the caller is in the old `reportedBy`
- the caller is not in the new `reportedBy`
- the new list is the old list minus exactly one entry
- `reported` in the new document equals `newReportedBy.size() > 0`
- the reports list either stays the same size, or loses exactly one entry

That last "or" is there because the rule cannot verify which entry was removed from the `reports` list (the entries are maps, and comparing arbitrary list removal in rules is painful). It can verify the size went down by one and the remaining entries are a subset. So the client removes one entry and the rules prove the rest. It is not perfect, but it closes the obvious abuse: you cannot clear everyone's reports with one write.

## 4. A user could not check their own missing membership

This one was not a leak. It was a broken flow caused by a good rule.

The join-by-invite flow needs to check whether the current user is already a member of the group before trying to join. It does a `get` on the user's own member document. But if the user is not a member, that document does not exist.

The rule for reading member documents said only group members can read. So a non-member asking "am I a member?" got a permission error instead of "no document". That makes the flow awkward, and working around it with error handling is the wrong fix.

The right fix was one line in the rules:

```
allow get: if isSignedIn() && memberId == uid();
```

A signed-in user can get their own member document by id, even when it does not exist. Reading the full member list still requires membership. So a non-member learns only about themselves: they are not in the group. Nothing leaks.

I added a test for this in `test/rules/firestore.rules.test.js` at the same time, named "a non-member can check their own missing membership", and updated `docs/SECURITY_RULES.md` to explain why the rule exists.

## What these four had in common

None of them came from a clever attack. They came from the app doing normal things in a slightly wrong place.

A field that felt private but sat on a public document. Cleanup that belonged on the server. A list edit that needed an atomic operation. A read that needed to answer "not found" instead of "forbidden".

That is the real value of writing the rules yourself instead of copying a template. You end up looking at every operation the app performs and asking what it would let a stranger do.

And every time you change a rule, you add a test so the fix stays fixed. Which brings me to the rules tests.

Cheers!
