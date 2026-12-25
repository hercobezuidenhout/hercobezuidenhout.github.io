---
layout: post
title: "Building Doinfine: Rule Fixes for Block Lists, Group Invites and Unreporting"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, firestore, security]
excerpt: Four fixes that came from the deny-by-default rules: the blocked users subcollection, server-side invite cleanup, unreporting with arrayRemove, and reading your own missing membership.
---

These are four changes that came after the first deny-by-default rules. Three are in commit `14f6c8a` and `ac1a82a` on 18 December, and the membership one is commit `30ef519` on 22 December.

## 1. Blocked users moved to a subcollection

Before: `users/{userId}.blockedUsers`, an array. User documents are readable by any signed-in user, so any signed-in user could read any user's block list.

Now: `users/{userId}/blocked/{blockedUserId}` with `userId`, `reason`, `createdAt`. The rules are in the `users/{userId}` match block in `firestore.rules` (the full block is in the previous post). Key checks:

```
request.resource.data.keys().hasOnly(['userId', 'reason', 'createdAt'])
  && request.resource.data.get('userId', null) == blockedUserId
  && request.resource.data.get('reason', null) is string
  && request.resource.data.get('reason', '').size() <= 1000
  && request.resource.data.get('createdAt', null) is timestamp;
```

In `lib/data/repositories/user/user_repository_firebase.dart`, `blockUser` sets the doc at `users/{userId}/blocked/{blockedUserId}` and `unblockUser` deletes it. Using the blocked user's uid as the document id means blocking twice overwrites the same doc, so there are no duplicates.

The user document rule also no longer allows writing `blockedUsers`. Only `name` and `photoUrl` are allowed.

## 2. Group invite cleanup moved to a Cloud Function

The client used to delete a group's invites in `deleteGroup`. The new rules deny invite deletes, so that step was removed from `lib/data/repositories/group/group_repository_firebase.dart`.

A rule cannot run a query like "delete every invite where `groupId` is this". That needs the Admin SDK. `functions/src/index.ts` now has:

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

`deleteInvites` queries `invites` where the given field equals the value, then deletes the docs in batches of 450 with `deleteDocs`.

The client still deletes the group document, the member docs and the post docs. It deletes Storage files **before** the Firestore docs:

```dart
final storageList = await _storage.ref('groups/$groupId').listAll();
for (final item in storageList.items) {
  await item.delete();
}
for (final prefix in storageList.prefixes) {
  await _deleteStoragePrefix(prefix);
}
```

The Storage delete rule checks `isOwner(groupId)`, which reads the member doc in Firestore. If the member doc is deleted first, the owner check fails and the files stay. So files first, then Firestore docs, in batches of 400.

Deploy order also changed: functions first, then rules, then app.

## 3. Unreport uses arrayRemove

`unreportPost` in `lib/data/repositories/post/post_repository_firebase.dart` removes the caller's id with `FieldValue.arrayRemove` and sets `reported` from the remaining list:

```dart
final reportedBy = (data['reportedBy'] as List? ?? const [])
    .whereType<String>()
    .where((id) => id != userId)
    .toList();
final updates = <String, dynamic>{
  'reportedBy': FieldValue.arrayRemove([userId]),
  'reported': reportedBy.isNotEmpty,
};
if (toRemove != null) {
  updates['reports'] = FieldValue.arrayRemove([toRemove]);
}
await ref.update(updates);
```

The matching rule helper is `unreportsPost()` in `firestore.rules`:

```
function unreportsPost() {
  let oldReportedBy = resource.data.get('reportedBy', []);
  let oldReports = resource.data.get('reports', []);
  let newReportedBy = request.resource.data.get('reportedBy', []);
  let newReports = request.resource.data.get('reports', []);
  return changedKeys().hasOnly(['reported', 'reportedBy', 'reports'])
    && uid() in oldReportedBy
    && !(uid() in newReportedBy)
    && oldReportedBy.hasAll(newReportedBy)
    && newReportedBy.size() == oldReportedBy.size() - 1
    && request.resource.data.get('reported', false) == (newReportedBy.size() > 0)
    && (newReports.size() == oldReports.size()
      || (oldReports.size() == newReports.size() + 1 && oldReports.hasAll(newReports)));
}
```

The reports list check allows either no size change or one entry removed with the rest still present. Rules cannot compare a removed map entry directly, so it checks size and subset. The `reported` line stops a user from setting `reported` to false while someone else still reports the post.

## 4. Reading your own missing membership

The join flow calls `isMember` in `group_repository_firebase.dart`, which does a `get` on `groups/{groupId}/members/{userId}`. For a non-member the doc does not exist. Before the fix, the read rule required membership, so the request failed with a permission error instead of returning a non-existent doc.

The fix is one line in the members match block in `firestore.rules`:

```
allow get: if isSignedIn() && memberId == uid();
```

A signed-in user can get their own member doc by id even when it is missing. Reading the member list still needs membership. A test was added to `test/rules/firestore.rules.test.js`:

```js
test('a non-member can check their own missing membership', async () => {
  const dave = testEnv.authenticatedContext('dave').firestore();
  const snapshot = await assertSucceeds(
    getDoc(doc(dave, 'groups/g1/members/dave')),
  );
  assert.strictEqual(snapshot.exists(), false);
  await assertFails(getDoc(doc(dave, 'groups/g1/members/bob')));
});
```

`docs/SECURITY_RULES.md` was updated in the same commit to explain the rule.

## Conclusion

The blocked list moved to a private subcollection, invite cleanup moved to `cleanupGroupInvites`, unreport uses `FieldValue.arrayRemove`, and a user can `get` their own membership doc. Each change has a rules test.

Cheers!
