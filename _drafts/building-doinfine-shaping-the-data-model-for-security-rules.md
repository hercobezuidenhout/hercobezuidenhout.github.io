---
layout: post
title: "Building Doinfine: Firestore Data Model and Security Rules"
date: 2026-12-29
categories: [doinfine]
tags: [firebase, firestore, security]
excerpt: The Firestore collections and document paths in Doinfine, and how each shape makes the matching security rule short.
---

A Firestore rule can only check what it can see in the request and the path. If a rule gets long, the data shape is usually the problem. These are the Doinfine collections and the changes I made to keep the rules short.

## Collections and paths

- `users/{userId}` with fields `name`, optional `photoUrl`
- `users/{userId}/blocked/{blockedUserId}` with `userId`, `reason`, `createdAt`
- `groups/{groupId}` with fields `name`, optional `photoUrl`
- `groups/{groupId}/members/{memberId}` with `userId`, `role`, `inviteId`, `joinedAt`
- `groups/{groupId}/posts/{postId}` with `issuedBy`, `createdAt`, `description`, `type`, `metadata`, `media`, plus `reported`, `reportedBy`, `reports` for moderation
- `invites/{inviteId}` with `groupId`, `groupName`, `createdBy`, `createdByName`, `expiresAt`, `revokedAt`
- `challenges/{challengeId}` with `description`, `value`
- `waitlist/{emailHash}` with `email`, `createdAt`, `source`

## Members as documents

Commit `e1f5681` on 4 November: `refactor: Create group members for stricter firestore rules`. Membership moved from an array on the group document into a `members` subcollection where the document id is the user id.

That gives one helper at the top of `firestore.rules`:

```
function isMember(groupId) {
  return isSignedIn()
    && exists(/databases/$(database)/documents/groups/$(groupId)/members/$(uid()));
}
```

And the owner check builds on it:

```
function isOwner(groupId) {
  return isMember(groupId)
    && get(/databases/$(database)/documents/groups/$(groupId)/members/$(uid())).data.role == 'owner';
}
```

Creating a group writes the group and its owner member in one batch. `lib/data/repositories/group/group_repository_firebase.dart`:

```dart
final groupRef = _firestore.collection(_collectionName).doc();
final memberRef = groupRef.collection(_membersCollectionName).doc(owner.userId);
final batch = _firestore.batch();
batch.set(groupRef, <String, dynamic>{"name": group.name});
batch.set(memberRef, <String, dynamic>{
  "userId": owner.userId,
  "role": owner.role.name,
  "joinedAt": FieldValue.serverTimestamp(),
});
await batch.commit();
```

The rule allows the owner member doc only when the group doc does not exist yet, so the order inside the batch works.

## Posts under their group

Commit `acc817f` on 16 December: `refactor: store posts in group subcollections`. A post now lives at `groups/{groupId}/posts/{postId}`. The group id is in the path, so the rule calls `isMember(groupId)` directly. There is no `groupId` field a client can forge.

Fines and challenges share the `posts` collection and differ by `type`.

Fine metadata has `issuedTo`, `paidBy`, `approvedBy`. The rule helper:

```
function validFineMetadata(metadata, groupId) {
  return metadata is map
    && metadata.keys().hasOnly(['issuedTo', 'paidBy', 'approvedBy'])
    && metadata.get('issuedTo', null) is string
    && metadata.issuedTo != uid()
    && exists(/databases/$(database)/documents/groups/$(groupId)/members/$(metadata.issuedTo))
    && metadata.get('paidBy', null) == null
    && metadata.get('approvedBy', []) == [];
}
```

Challenge metadata has `challengeId`, `challengeDescription`, `challengeValue`, `witnessedBy`, `paidFineIds`. The rule checks that description and value match the challenge document:

```
function validChallengeMetadata(metadata) {
  return metadata is map
    && metadata.keys().hasOnly(['challengeId', 'challengeDescription', 'challengeValue', 'witnessedBy', 'paidFineIds'])
    && metadata.get('challengeId', null) is string
    && exists(/databases/$(database)/documents/challenges/$(metadata.challengeId))
    && metadata.get('challengeDescription', null) == get(/databases/$(database)/documents/challenges/$(metadata.challengeId)).data.description
    && metadata.get('challengeValue', null) == get(/databases/$(database)/documents/challenges/$(metadata.challengeId)).data.value
    && metadata.get('witnessedBy', []) == []
    && metadata.get('paidFineIds', []) == [];
}
```

## Challenges are read-only

Challenges are the list of possible punishments. The rule is only:

```
match /challenges/{challengeId} {
  allow read: if isSignedIn();
}
```

Writes are denied. Challenges are added in the console. Because the post rule compares the metadata to the challenge document, a client cannot claim a different value.

## Invites

The invite link contains the invite id. The rules allow `get` by id for any signed-in user so the join screen can show the group name, but no list queries. Creating an invite requires membership:

```
match /invites/{inviteId} {
  allow get: if isSignedIn();
  allow create: if isSignedIn()
    && request.resource.data.keys().hasOnly(['groupId', 'groupName', 'createdBy', 'createdByName', 'expiresAt', 'revokedAt'])
    && request.resource.data.get('createdBy', null) == uid()
    && request.resource.data.get('groupId', null) is string
    && isMember(request.resource.data.groupId)
    && request.resource.data.get('groupName', null) is string
    && request.resource.data.get('createdByName', null) is string
    && request.resource.data.get('revokedAt', null) == null
    && (request.resource.data.get('expiresAt', null) == null
      || (request.resource.data.expiresAt is timestamp && request.resource.data.expiresAt > request.time));
}
```

Update and delete are denied. The Cloud Functions do the deleting.

## Waitlist

The landing page writes to `waitlist/{emailHash}`, where the document id is the lowercased email. The rule allows one create and no reads:

```
match /waitlist/{emailHash} {
  allow create: if request.resource.data.keys().hasOnly(['email', 'createdAt', 'source'])
    && request.resource.data.get('email', null) is string
    && request.resource.data.email == emailHash
    && request.resource.data.email.matches('^[^@ ]+@[^@ ]+[.][^@ ]+$')
    && request.resource.data.get('createdAt', null) == request.time
    && request.resource.data.get('source', null) == 'landing';
  allow read, update, delete: if false;
}
```

## Collection group indexes

`firestore.indexes.json` has `fieldOverrides` for the queries that cross groups:

- `members.userId`: ascending and descending single-field indexes, a `CONTAINS` index and a `COLLECTION_GROUP` ascending index. This is for `collectionGroup('members').where('userId', isEqualTo: userId)` in `getUserGroups`.
- `posts.reportedBy`: `CONTAINS` on both the collection scope and the collection-group scope. This is for the reported posts query.
- There is also a `notifications` collection index that came with the project setup.

## Conclusion

Members became documents, posts moved under their group, challenges are read-only, invites are get-and-create only, and the waitlist is create-only. Each rule in `firestore.rules` is short because the path and fields carry the context.

Cheers!
