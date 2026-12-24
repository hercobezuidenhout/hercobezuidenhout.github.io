---
layout: post
title: "Building Doinfine: Report, Unreport and Block"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, firestore, moderation]
excerpt: Every app store wants a way to report content and block people. In Doinfine those features live in the database rules as much as in the screens.
---

Moderation is one of those features you build because a store will reject your app without it. Then you build it and realise it is also the right thing to do. Doinfine lets friends post fines with photos and videos about each other. That can go wrong, and there needs to be a way to flag it and a way to stop seeing someone.

On the 18th of December I added report and block in a few commits:

- `feat(moderation): add post reporting and user blocking`
- `feat(settings): add blocked users and reported posts screens`
- plus the rule fixes and tests around them

What I like about this feature is that the rules are not just guarding it. The rules are the feature. Without the strict rules, a client could report a post ten times, or set `reported` to false while other people were still reporting it, or write to someone else's block list. So this post is about both the data and the rules.

## Reporting a post

A post in Doinfine is a fine or a challenge. To report it, a member of the group taps report, picks a reason and submits.

The report is stored on the post document itself:

- `reported`: boolean
- `reportedBy`: an array of user ids who reported the post
- `reports`: an array of report entries, each with `userId`, `reason` and `createdAt`

Storing reports on the post keeps the query for the moderation screen simple. The reported posts screen needs "all posts that I have reported". That is a collection group query:

```
collectionGroup('posts').where('reportedBy', arrayContains: uid)
```

With a collection group index on `posts.reportedBy` with `array-contains` in `firestore.indexes.json`.

The rule for this query is a wildcard read rule on posts:

```
match /{path=**}/posts/{postId} {
  allow read: if isSignedIn()
    && resource.data.reportedBy.hasAny([uid]);
}
```

`hasAny([uid])` is the Firestore rules function that lets the rules engine prove an `array-contains-any` query. The client uses `array-contains-any` with a list of one for the reported posts query. If the rule used something else, Firestore could not prove the query is safe and rejects it.

Reporting is a post **update**, not a create. The rule piece looks like this:

- the only changed keys are `reported`, `reportedBy` and `reports`
- `reported` becomes `true`
- the caller is not already in `reportedBy`
- `reportedBy` is the old list plus the caller
- the reports list grew by exactly one, and still has all the old entries
- the new entry is a map with `userId` equal to the caller, a `reason` string of 1 to 1000 characters, and `createdAt` a timestamp

That is a lot of checks, but they are all in one helper function called `reportsPost()` inside the posts match block. If any client tries to report a post twice, or edit another person's report, the write fails.

## Unreporting

A user can unreport a post. This is where it gets subtle.

Two things need to happen: the caller comes off the `reportedBy` list and their report entry comes off the `reports` list. And `reported` should only become false if no one is left in `reportedBy`.

The client code in `post_repository_firebase.dart` uses `FieldValue.arrayRemove` for `reportedBy`. The rules check that:

- the prior `reportedBy` list contains the caller and the new one does not
- the new `reportedBy` is the old one minus one entry
- `reported` in the new document equals `newReportedBy.size() > 0`
- the reports list is either unchanged in size (if the client only touched `reportedBy`) or has exactly one fewer entry and is a subset of the old list

The rules cannot compare list-of-maps removal entry by entry. They can check the size and that the new list is a subset. So the client removes one entry, the rules prove nothing else changed, and the last line closes the obvious hole: you cannot clear a post's `reported` flag while someone else is still reporting it.

## The reported posts screen

The settings screen has a "Reported posts" entry. That screen runs the collection group query above and shows the posts the current user reported. Because the query only returns posts where the user is in `reportedBy`, the rules let the user read those posts even if they are no longer in the group (for example after leaving it). That is what the wildcard rule is for.

In `PUBLISH.md` and the store forms, having a place to report content and a place to review what you reported is also part of the answer to the store review. The store does not see the code, it sees that the feature exists.

## Blocking a user

Blocking used to be a `blockedUsers` array on the user document. As I wrote in the rules fixes post, that array was readable by every signed-in user. So blocking moved to a subcollection:

`users/{userId}/blocked/{blockedUserId}`

Each document has `userId`, `reason` and `createdAt`. The rules only let the owner of the user document read, create, update or delete these documents, and they check the field shape.

A small side effect of the subcollection design: the document id is the blocked user's uid, so blocking someone again overwrites the same document. No duplicates, no checking for an existing entry first.

The settings screen has a "Blocked users" entry that lists the current user's blocked subcollection, and a way to unblock. `user_repository_firebase.dart` reads, blocks and unblocks through that subcollection.

Why does blocking matter for a small friends app? At minimum, the store wants it. Beyond that, blocking a user removes content and fines involving them from what you see, and deleting your account also cleans up other users' entries that point to you, which is the `cleanupUserData` Cloud Function doing its job.

## Why the rules matter so much here

Moderation data is easy to get wrong in a way that makes the whole moderation list useless. If any user can modify `reported` or `reports`, they can hide their own reports from the moderation view or fill someone's list with junk.

Putting the report and unreport logic into the rules means the moderation data can only be changed in the ways the product defines. A report is an append. An unreport is a removal by the person who made the report. Nothing else.

The rules tests cover all of this in one long test case: "approve, witness, report and unreport only change allowed fields". It goes through a valid report, a second report by the same person (fails), a report by someone else, then unreporting and checks the `reported` flag logic. It is one of the tests I am most glad I wrote, because it covers five different update paths on the same collection.

## What I took away

Moderation features look like UI work. Report a post, show a list, block a user. But the part that makes them trustworthy is the data rules. If you can report something once and only once, and only you can remove your own report, and the reported flag stays true while anyone still reports it, the moderation list actually means something.

That was the last big feature before the store. After moderation came the polish, the release, and the app review.

Cheers!
