---
layout: post
title: "Building Doinfine: Firestore and Storage Security Rules"
date: 2026-12-30
categories: [doinfine]
tags: [firebase, firestore, storage, security]
excerpt: The Firestore rules in firestore.rules and the Storage rules in storage.rules, what each collection allows, and the deploy order.
---

The starter Firestore rules had a catch-all rule and an expiry date of 31 December 2026. On 18 December I replaced them. Commit `b3af966`: `feat(security): restrict Firestore and Storage to group members`. Commit `d12f638` added `docs/SECURITY_RULES.md`.

The rule set denies by default. Any path without a rule is denied.

Each collection in this post is in `firestore.rules`. The Storage rules are in `storage.rules`. Deploy from the repo root:

```sh
firebase deploy --only functions
firebase deploy --only firestore:rules,storage
```

Deploy the functions before the rules. `cleanupGroupInvites` must exist before clients can delete groups (see the rule fixes post).

## The helpers

At the top of `firestore.rules`:

```
function isSignedIn() {
  return request.auth != null;
}

function uid() {
  return request.auth.uid;
}

function validUserName(name) {
  return name is string && name.size() > 0 && name.size() <= 100;
}

function validGroup(data) {
  return data.keys().hasOnly(['name', 'photoUrl'])
    && validUserName(data.get('name', ''))
    && (data.get('photoUrl', null) == null || data.photoUrl is string);
}
```

The invite check:

```
function isUsableInvite(inviteId, groupId) {
  return exists(/databases/$(database)/documents/invites/$(inviteId))
    && get(/databases/$(database)/documents/invites/$(inviteId)).data.groupId == groupId
    && get(/databases/$(database)/documents/invites/$(inviteId)).data.get('revokedAt', null) == null
    && (get(/databases/$(database)/documents/invites/$(inviteId)).data.get('expiresAt', null) == null
      || get(/databases/$(database)/documents/invites/$(inviteId)).data.get('expiresAt', null) > request.time);
}
```

## users

```
match /users/{userId} {
  allow read: if isSignedIn();
  allow create: if isSignedIn()
    && uid() == userId
    && request.resource.data.keys().hasOnly(['name', 'photoUrl'])
    && validUserFields(request.resource.data);
  allow update: if isSignedIn()
    && uid() == userId
    && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['name', 'photoUrl'])
    && validUserFields(request.resource.data);

  match /blocked/{blockedUserId} {
    allow read, delete: if isSignedIn() && uid() == userId;
    allow create, update: if isSignedIn()
      && uid() == userId
      && request.resource.data.keys().hasOnly(['userId', 'reason', 'createdAt'])
      && request.resource.data.get('userId', null) == blockedUserId
      && request.resource.data.get('reason', null) is string
      && request.resource.data.get('reason', '').size() <= 1000
      && request.resource.data.get('createdAt', null) is timestamp;
  }
}
```

Users can read each other's names. Only the owner writes `name` and `photoUrl`. Delete is denied; `cleanupUserData` deletes the document.

## groups

```
match /groups/{groupId} {
  allow read: if isMember(groupId);
  allow create: if isSignedIn() && validGroup(request.resource.data);
  allow update: if isOwner(groupId)
    && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['name', 'photoUrl'])
    && validGroup(request.resource.data);
  allow delete: if isOwner(groupId);
```

## members

```
match /members/{memberId} {
  allow get: if isSignedIn() && memberId == uid();
  allow read: if isMember(groupId);
  allow create: if isSignedIn()
    && memberId == uid()
    && request.resource.data.get('userId', null) == uid()
    && request.resource.data.keys().hasOnly(['userId', 'role', 'inviteId', 'joinedAt'])
    && request.resource.data.get('joinedAt', null) == request.time
    && (
      (request.resource.data.get('role', null) == 'owner'
        && request.resource.data.get('inviteId', null) == null
        && !exists(/databases/$(database)/documents/groups/$(groupId)))
      || (request.resource.data.get('role', null) == 'member'
        && request.resource.data.get('inviteId', null) is string
        && isUsableInvite(request.resource.data.inviteId, groupId))
    );
  allow update: if isOwner(groupId)
    && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['role'])
    && request.resource.data.get('role', null) in ['owner', 'member'];
  allow delete: if isOwner(groupId)
    && (resource.data.get('role', null) != 'owner' || memberId == uid());
}
```

The owner doc is allowed only when the group does not exist yet, which is the create-group batch. A member doc needs a usable invite for that group. `allow get` on the caller's own member id lets the join flow check membership before joining; this line came from commit `30ef519`.

`getUserGroups` in `group_repository_firebase.dart` uses `collectionGroup('members').where('userId', isEqualTo: userId)`. Collection group queries need their own rule:

```
match /{path=**}/members/{memberId} {
  allow read: if isSignedIn() && resource.data.userId == uid();
}
```

## posts

Reading posts requires membership. Create checks the fields and the type-specific metadata. Updates are restricted to five actions, each with a helper function:

- `approvesFine()`: adds the caller to `metadata.approvedBy`; the caller is not `issuedTo`.
- `unapprovesFine()`: removes the caller from `metadata.approvedBy`; the caller must be in the old list, and the new list is the old list minus one entry.
- `witnessesChallenge()`: adds the caller to `metadata.witnessedBy`; the caller is not `issuedBy`.
- `reportsPost()`: sets `reported` to true, appends the caller to `reportedBy`, appends one report map with `userId`, `reason` and `createdAt`.
- `unreportsPost()`: removes the caller from `reportedBy`, removes one report entry, and sets `reported` to `(newReportedBy.size() > 0)`.

One example, `reportsPost()`:

```
function reportsPost() {
  let oldReportedBy = resource.data.get('reportedBy', []);
  let oldReports = resource.data.get('reports', []);
  let newReportedBy = request.resource.data.get('reportedBy', []);
  let newReports = request.resource.data.get('reports', []);
  let lastReport = newReports[newReports.size() - 1];
  return changedKeys().hasOnly(['reported', 'reportedBy', 'reports'])
    && request.resource.data.get('reported', false) == true
    && !(uid() in oldReportedBy)
    && newReportedBy == oldReportedBy + [uid()]
    && newReports.size() == oldReports.size() + 1
    && newReports.hasAll(oldReports)
    && lastReport is map
    && lastReport.get('userId', null) == uid()
    && lastReport.get('reason', null) is string
    && lastReport.get('reason', '').size() > 0
    && lastReport.get('reason', '').size() <= 1000
    && lastReport.get('createdAt', null) is timestamp;
}
```

The update rule is:

```
allow update: if isSignedIn()
  && isMember(groupId)
  && (
    approvesFine()
    || unapprovesFine()
    || witnessesChallenge()
    || reportsPost()
    || unreportsPost()
  );
allow delete: if isSignedIn()
  && (resource.data.get('issuedBy', null) == uid() || isOwner(groupId));
```

`metadata.paidBy`, `metadata.paidFineIds` and the other fields cannot be changed by a client. The `payChallengeFines` function sets them.

The reported posts screen uses `collectionGroup('posts').where('reportedBy', arrayContainsAny: [userId])`. It has its own wildcard read rule:

```
match /{path=**}/posts/{postId} {
  allow read: if isSignedIn()
    && resource.data.reportedBy.hasAny([uid]);
}
```

`hasAny([uid])` lets Firestore prove the `array-contains-any` query.

## Storage rules

Storage rules can read Firestore documents. The membership check in `storage.rules`:

```
function isMember(groupId) {
  return isSignedIn()
    && firestore.exists(/databases/(default)/documents/groups/$(groupId)/members/$(uid()));
}

function isOwner(groupId) {
  return isMember(groupId)
    && firestore.get(/databases/(default)/documents/groups/$(groupId)/members/$(uid())).data.role == 'owner';
}
```

The file rules:

```
match /users/{userId}/{fileName} {
  allow read: if isSignedIn();
  allow write: if isSignedIn()
    && uid() == userId
    && fileName.matches('^profile(\\.[A-Za-z0-9]+)?$')
    && request.resource.size <= 5 * 1024 * 1024
    && request.resource.contentType.matches('image/.*');
}

match /groups/{groupId}/{fileName} {
  allow read: if isSignedIn();
  allow write: if isOwner(groupId)
    && fileName.matches('^picture(\\.[A-Za-z0-9]+)?$')
    && request.resource.size <= 5 * 1024 * 1024
    && request.resource.contentType.matches('image/.*');
}

match /groups/{groupId}/posts/{postId}/{fileName} {
  allow read: if isMember(groupId);
  allow write: if isMember(groupId)
    && fileName.matches('^[0-9]{1,2}(\\.[A-Za-z0-9]+)?$')
    && (
      (request.resource.contentType.matches('image/.*')
        && request.resource.size <= 10 * 1024 * 1024)
      || (request.resource.contentType.matches('video/.*')
        && request.resource.size <= 100 * 1024 * 1024)
    );
  allow delete: if isOwner(groupId);
}

match /groups/{groupId}/{allPaths=**} {
  allow delete: if isOwner(groupId);
}
```

The limits are: profile and group pictures 5 MB, post images 10 MB, post videos 100 MB. Post file names are an index and an extension, for example `0.jpg`.

The first Storage deploy needs the cross-service IAM role so the rules can call `firestore.exists`. The Firebase CLI prompts for it.

## A known limit

A download URL contains an access token. Anyone with the URL can read the file. Profile and group picture URLs are saved in Firestore and shown with `Image.network`, so they are readable by URL. Post media calls `getDownloadURL` on demand, so the rules are checked each time. This is written down in `docs/SECURITY_RULES.md`.

## Deploy order

From `docs/SECURITY_RULES.md`:

1. `firebase deploy --only functions`
2. `firebase deploy --only firestore:rules,storage`
3. Migrate old `blockedUsers` data into the `blocked` subcollection and remove the field.
4. Deploy the app.

## Conclusion

The rules live in `firestore.rules` and `storage.rules`, and anything not listed is denied. The rules are covered by 18 emulator tests, which is the next post.

Cheers!
