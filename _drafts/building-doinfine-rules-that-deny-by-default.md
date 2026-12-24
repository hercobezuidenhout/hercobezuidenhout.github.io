---
layout: post
title: "Building Doinfine: Firestore and Storage Rules That Deny by Default"
date: 2026-12-30
categories: [doinfine]
tags: [firebase, firestore, storage, security]
excerpt: The old starter rules were open to any signed-in user and expired on 31 December 2026. I replaced them with rules that start from nothing and allow only what the app needs.
---

When a Firebase project is new, the console gives you starter rules. They usually look something like this:

```
match /{document=**} {
  allow read, write: if request.auth != null;
}
```

Any signed-in user can read and write anything. For a prototype on a laptop that is fine. For an app that is about to be installed by real people, it is a hole the size of a house. My starter rules also had an expiry date: 31 December 2026. So on the 18th of December I sat down, deleted the catch-all rule, and wrote rules from scratch with one principle:

**Deny everything by default. Allow only what the app actually does.**

The full write-up lives in `docs/SECURITY_RULES.md` in the repo. This post is the story and the reasoning behind the main rules.

## The principles

Before writing a single rule, I wrote down four sentences:

- All access needs a signed-in user.
- A user can only touch their own data or groups they are a member of.
- A group owner manages the group, its members and its posts.
- The server (Cloud Functions with the Admin SDK) does cleanup work. It bypasses rules.

That last one is important. Rules cannot list or delete documents in a query they are not part of. Anything that needs to sweep across documents belongs in a Cloud Function.

## Firestore rules

The Firestore rules live in `firestore.rules`. Once the catch-all is gone, any path you do not list is simply denied. Here is what each collection allows.

### `users/{userId}`

Any signed-in user can read a user document. That is needed so members of a group can show each other's names.

Create and update are only for the owner, and only `name` and `photoUrl` are allowed. The `name` must be a string of at most 100 characters. Nothing else can be written. Delete is denied completely, because `cleanupUserData` deletes the document on account deletion.

The blocked list used to be a `blockedUsers` array on this document. The new rules do not allow writing it at all, and the app no longer reads it. More on that in its own post.

### `groups/{groupId}`

Read requires membership. Create is allowed for any signed-in user, but only `name` and `photoUrl` are allowed, with the name between 1 and 100 characters. Update and delete are for the group owner only.

### `groups/{groupId}/members/{memberId}`

This is the interesting one.

A signed-in user can `get` their own member document, even when it does not exist yet. That is a small change I made later, in commit `30ef519`, because the invite flow checks membership before joining and it needs a clean "not a member" answer rather than a permission error.

Reading the full member list needs membership.

Creating a member document is strict. The document id must be the caller's user id, `userId` must equal the caller's user id, only `userId`, `role`, `inviteId` and `joinedAt` are allowed, and `joinedAt` must equal `request.time`.

Then there are two cases:

- **The owner document.** `role` must be `owner`, `inviteId` must be null, and the group document must not exist yet. This is the create-group batch. The group and its first owner member are written in one batch, so the owner document is created just before the group exists.
- **A member document.** `role` must be `member`, `inviteId` must be a string that points to an invite for this group that is not revoked and not expired. This is the join-by-invite flow.

So nobody can add themselves as owner of an existing group. There is a rules test for exactly that.

Updating a member is for the owner only, and the only thing that can change is `role`, to `owner` or `member`. That is transfer ownership. Deleting is for the owner, but another owner document can only be deleted by that owner, so the group delete works and the owner cannot delete another user's owner document.

One more thing was needed for the group list: a collection group query over `members` where `userId == uid`. Collection group queries need their own rule with a wildcard:

```
match /{path=**}/members/{memberId} {
  allow read: if isSignedIn() && resource.data.userId == uid();
}
```

### `groups/{groupId}/posts/{postId}`

Read is for group members. There is also a second read path for reported posts, covered below.

Create is for members, with a long list of checks. `issuedBy` must be the caller. `createdAt` must be `request.time`. `description` is a string from 1 to 1000 characters. `media` is a list of at most 5 items. And then:

- For a **fine**: `metadata` may only have `issuedTo`, `paidBy` and `approvedBy`. `issuedTo` must be another member of the group (not yourself). `paidBy` must be null and `approvedBy` must be empty.
- For a **challenge**: media must not be empty, and `metadata` may only have `challengeId`, `challengeDescription`, `challengeValue`, `witnessedBy` and `paidFineIds`. The description and value must match the `challenges/{challengeId}` document. `witnessedBy` and `paidFineIds` must be empty.

Updates are the clever part. A post is not generally editable. A client update is allowed only if it matches one of five actions, and each action has its own function in the rules:

- **Approve a fine**: adds the caller to `metadata.approvedBy`. The caller must not be the person fined.
- **Unapprove a fine**: removes the caller from `metadata.approvedBy`. Only works on a fine. Witnessed challenges cannot be changed.
- **Witness a challenge**: adds the caller to `metadata.witnessedBy`. The caller must not be the person who posted the challenge.
- **Report a post**: sets `reported` to true, adds the caller to `reportedBy`, adds one report entry with `userId`, `reason` and a timestamp. The caller cannot report twice.
- **Unreport a post**: removes the caller from `reportedBy`, removes one report entry, and sets `reported` to true only if `reportedBy` is not empty.

`metadata.paidBy`, `metadata.paidFineIds` and every other field cannot be changed by a client. The `payChallengeFines` Cloud Function sets them, and the Admin SDK does not care about rules.

Deleting a post is allowed for the post author or the group owner.

The reported posts rule uses `reportedBy.hasAny([uid])` on a wildcard match:

```
match /{path=**}/posts/{postId} {
  allow read: if isSignedIn()
    && resource.data.reportedBy.hasAny([uid]);
}
```

It uses `hasAny` so Firestore can prove that the collection group query with `array-contains-any` is allowed. That query also needs the index on `posts.reportedBy`.

### `invites/{inviteId}`

Get by id is allowed for any signed-in user. List is not. Create is for group members, with the allowed fields and checks I described in the data model post. Update and delete are denied. The Cloud Functions do the deleting.

### `challenges/{challengeId}`

Read for signed-in users. Write denied.

### Anything else

Denied by default. There is no catch-all.

## Storage rules

Storage has the same idea, but paths map to files rather than documents. The rules are in `storage.rules`.

Storage rules can also read Firestore. That is how they check group membership:

```
function isMember(groupId) {
  return isSignedIn()
    && firestore.exists(/databases/(default)/documents/groups/$(groupId)/members/$(uid()));
}
```

This needs the cross-service IAM role during deploy. The Firebase CLI asked for it on the first deploy and could grant it.

The file rules:

- **`users/{userId}/{fileName}`**: the file name must be `profile` with an optional extension. Any signed-in user can read it. Only the owner can write it. It must be an image and at most 5 MB.
- **`groups/{groupId}/{fileName}`**: the file name must be `picture` with an optional extension. Any signed-in user can read it (group pictures show in places before you are a member). Only the owner can write it. Image, at most 5 MB.
- **`groups/{groupId}/posts/{postId}/{fileName}`**: the file name must be a number like `0.jpg` or `12.mp4`, checked with `^[0-9]{1,2}(\.[A-Za-z0-9]+)?$`. Group members can read and write. Images may be at most 10 MB, videos at most 100 MB. Deletes are for the group owner only.
- **Anything under `groups/{groupId}`**: the group owner can delete any file.

The reason for the 100 MB video limit is simple: video files from phone cameras are big. Compression is planned for later, and once media is compressed the limits can be lowered to match the compressed output. For now the rules enforce real numbers instead of nothing.

## A known limit I found

A Firebase download URL contains an access token. Anyone with the URL can read the file, even after the rules change. For profile and group pictures I save the URL in Firestore and show it with `Image.network`, so those are readable by URL. Post media is different: I call `getDownloadURL` on demand, so the rules are checked each time. I wrote this limit down in the docs so I would not forget it.

## Deploy order

Rules, functions and data are coupled. The deploy order in the docs:

1. Deploy the Cloud Functions first (`firebase deploy --only functions`), so `cleanupGroupInvites` exists before clients delete groups.
2. Deploy the rules.
3. Run the migration for old blocked users data.
4. Deploy the updated app.

If you deploy rules before the functions, clients start deleting groups and the invites stay behind. If you deploy the app before the rules, the app still tries to delete invites and gets permission errors. Order matters.

## The migration

Old user documents could still hold a `blockedUsers` array. The new rules block writes to that field, but reads still return it. So before or right after the deploy I moved any existing entries into `users/{userId}/blocked/{blockedUserId}` documents and removed the old field. `cleanupUserData` also scans the old field, so old documents still get cleaned up when a user deletes their account.

## What I learned

Rules are not documentation. They are the actual API of your database. Writing them forced me to look at every field the app writes and ask whether a user should be allowed to write it at all.

Deny by default felt uncomfortable for about an hour. After that it was the easiest part of the whole app to reason about.

And tests made it possible to sleep at night. Which is the next post.

Cheers!
