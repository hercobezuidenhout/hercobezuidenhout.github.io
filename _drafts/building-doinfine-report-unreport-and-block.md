---
layout: post
title: "Building Doinfine: Post Reporting, Unreporting and Blocking"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, firestore, moderation]
excerpt: How reports and blocks are stored, the rule functions that limit post updates to report and unreport, the reported posts query, and the blocked users subcollection.
---

Moderation in Doinfine is mostly database rules. The screens call the rules, and the rules decide what a client can change. Commit `f8e1d09` added post reporting and user blocking, and `9d4c3c4` added the blocked users and reported posts screens, both on 18 December.

## Data on a post

A report is stored on the post document:

- `reported`: boolean
- `reportedBy`: list of user ids
- `reports`: list of maps with `userId`, `reason`, `createdAt`

`reportPost` in `lib/data/repositories/post/post_repository_firebase.dart`:

```dart
await ref.set({
  'reported': true,
  'reportedBy': FieldValue.arrayUnion([userId]),
  'reports': FieldValue.arrayUnion([
    {'userId': userId, 'reason': reason, 'createdAt': Timestamp.now()},
  ]),
}, SetOptions(merge: true));
```

`unreportPost` removes the caller's id and one report entry with `FieldValue.arrayRemove` and sets `reported` to `reportedBy.isNotEmpty`. The full method is in the rule fixes post.

## The rules

Reporting is an update to the post, not a create. The post update rule allows only five helpers: approve, unapprove, witness, report and unreport. `reportsPost()` and `unreportsPost()` are in the `groups/{groupId}/posts/{postId}` match block in `firestore.rules`. `reportsPost()` is in the rules post; `unreportsPost()` is in the rule fixes post.

The critical checks: the caller cannot report the same post twice, the new report entry must be for the caller, and the reported flag only becomes false when the last reporter removes their report.

## The reported posts query

The reported posts screen runs a collection group query:

```dart
_firestore
    .collectionGroup(_postsCollectionName)
    .where('reportedBy', arrayContainsAny: [userId])
    .snapshots()
```

A collection group query needs its own read rule and an index. The rule:

```
match /{path=**}/posts/{postId} {
  allow read: if isSignedIn()
    && resource.data.reportedBy.hasAny([uid]);
}
```

It uses `hasAny([uid])` because it must match an `array-contains-any` query. The index is a field override on `posts.reportedBy` with `arrayConfig: "CONTAINS"` in both `COLLECTION` and `COLLECTION_GROUP` scope in `firestore.indexes.json`.

## Blocking

Blocking uses `users/{userId}/blocked/{blockedUserId}` with `userId`, `reason`, `createdAt`. The rules are in the `users/{userId}` match block in `firestore.rules`, and only `uid() == userId` can read, create, update or delete. The full rule block is in the rules post.

In `user_repository_firebase.dart`:

```dart
Future<Result<void>> blockUser({
  required String userId,
  required String blockedUserId,
  required String reason,
}) async {
  try {
    await _firestore
        .collection(_collectionName)
        .doc(userId)
        .collection(_blockedCollectionName)
        .doc(blockedUserId)
        .set({
          'userId': blockedUserId,
          'reason': reason,
          'createdAt': Timestamp.now(),
        });
    return Result.ok(null);
  } on Exception catch (e) {
    return Result.error(e);
  }
}
```

The doc id is the blocked user's uid, so blocking again overwrites the same doc. `unblockUser` deletes it. `getBlockedUsers` reads the subcollection. The old `blockedUsers` array on the user doc is gone and the user rule no longer allows writing it.

## Screens

`lib/ui/settings/blocked_users/` and `lib/ui/settings/reported_posts/` hold the screens and ViewModels. `lib/ui/core/widgets/moderation_reason_sheet.dart` is the reason picker. Routes are in `lib/routing/router.dart`: `Routes.blockedUsers` and `Routes.reportedPosts`.

## The test

`test/rules/firestore.rules.test.js` has `approve, witness, report and unreport only change allowed fields`. It checks a first report succeeds, a second report by the same user fails, and an unreport that also changes `description` fails. It also checks that setting `metadata.paidBy` or `metadata.paidFineIds` directly fails.

## Conclusion

Reports live on the post, `reportedBy` and `reports` change only through the five helper functions, the reported posts screen has its own wildcard read rule and index, and blocks live in a private subcollection.

Cheers!
