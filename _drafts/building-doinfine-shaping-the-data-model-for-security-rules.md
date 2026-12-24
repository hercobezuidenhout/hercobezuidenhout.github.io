---
layout: post
title: "Building Doinfine: Shaping the Data Model for Security Rules"
date: 2026-12-29
categories: [doinfine]
tags: [firebase, firestore, security]
excerpt: Every time the Firestore rules got hard to write, it was because the data model was wrong. Here is how the model changed until the rules became simple.
---

I used to think of a data model as a diagram you draw before you code. Firestore taught me it is more like a conversation between the data and the rules. Every time a security rule became hard to express, it was because my data model was wrong. So I moved the data until the rule was easy.

This is the story of how Doinfine's Firestore shape changed over November and December.

## The first shape

The app started with the obvious design: users, groups, group members, invites, and posts. The commits from early November tell the story on their own:

- `feat: Create onboardining flow with name`
- `feat: Add create group to onboarding`
- `feat: Create invite during onboarding`
- `refactor: Create group members for stricter firestore rules`
- `feat: Create join invite flow`
- `feat: Enable joining a team through a link`

Notice that refactor on the 4th of November. I had already made one data model change before the app even had a feed. The reason was simple: I wanted a rule that says "only members of a group can read the group". If membership lives in an array on the group document, checking it inside a rule means reading the same document the rule is protecting. It gets awkward. So I created a `members` subcollection where each member is a document with an id equal to their user id.

That gave me a rule I could actually write:

```
function isMember(groupId) {
  return isSignedIn()
    && exists(/databases/$(database)/documents/groups/$(groupId)/members/$(uid()));
}
```

One `exists()` call. No array search. No reading the protected document. That one decision made every other rule in the project easier.

## Posts moved into group subcollections

The second big change came on the 16th of December, with the commit `refactor: store posts in group subcollections`.

Originally posts probably felt like a top-level collection. But every rule about a post needed the same question: is this user a member of the group this post belongs to? If the post document carries a `groupId` field, the rule has to compare that field to a member check. That is doable, but it is fragile. Nothing stops a client from writing a post with a made-up `groupId`.

When posts live at `groups/{groupId}/posts/{postId}`, the group id is in the path. So the rule can call `isMember(groupId)` directly with the id from the path. There is no field to forge. The same applies to reading posts in a collection group query for a reported posts screen, which I will get to.

Fines and challenges share this one `posts` collection and are told apart by a `type` field. A fine has `metadata.issuedTo`, `metadata.paidBy` and `metadata.approvedBy`. A challenge has `metadata.challengeId`, `metadata.challengeDescription`, `metadata.challengeValue`, `metadata.witnessedBy` and `metadata.paidFineIds`.

## Challenges are not client documents

Challenges are the list of possible punishments: run five kilometres, do ten push-ups, and so on. They are a top-level collection `challenges/{challengeId}` with a `description` and a numeric `value` (how many fines the challenge clears).

The app never creates or edits challenges. The rules are simply:

```
match /challenges/{challengeId} {
  allow read: if isSignedIn();
}
```

Writes are denied by default. Challenges are managed in the console or server side only. And when a client creates a challenge post, the rule checks that `challengeDescription` and `challengeValue` in the post metadata actually match the challenge document. So a client cannot post a "ten push-ups" challenge while claiming it is worth fifty fines.

## Invites

An invite is a top-level document `invites/{inviteId}`. It holds:

- `groupId`
- `groupName`
- `createdBy`
- `createdByName`
- `expiresAt`
- `revokedAt`

The link the user shares contains the invite id. Anyone signed in can `get` an invite by id, because the join screen needs to show which group you were invited to. Listing invites is not allowed.

Creating an invite requires membership in the group: `isMember(request.resource.data.groupId)`. Only those six fields are allowed, `createdBy` must be the caller, `revokedAt` must be null, and `expiresAt` must be null or a future timestamp.

Updating and deleting invites from the client is denied. The rules only allow `get` and `create`. That took a bit of rethinking, because the app used to delete invites itself when a group was deleted. I moved that to a Cloud Function, which is its own post in this series.

## The waitlist

The public landing page on Firebase Hosting has a waitlist form. It writes directly to Firestore at `waitlist/{emailHash}`, where the document id is the lowercased email address.

The rules for that collection are strict:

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

No one can read the list of emails from the client. No one can update or delete entries. The only thing the public can do is add one valid email, once, with the server timestamp and the fixed source `landing`. Using the email as the document id also means a duplicate signup fails cleanly, and in the page JavaScript I treat that `permission-denied` error as a success so the visitor does not learn whether an email is already on the list.

## Indexes

Two collection group indexes in `firestore.indexes.json` were needed for the queries that cross groups:

- `members.userId`, for the query that finds all groups a user belongs to. It needs an ascending and descending single-field index and a collection-group index.
- `posts.reportedBy`, with `array-contains` on both the collection scope and the collection-group scope, for the reported posts screen.

And a few normal indexes, such as the one for notifications that the project template set up and I left alone.

## The lesson

Every awkward rule had a data shape fix behind it. Members became documents instead of an array. Posts moved under their group. Challenges became read-only. Invites became append-only from the client.

Once the shape was right, the rules in `firestore.rules` read almost like English. `isMember(groupId)`, `isOwner(groupId)`, `isUsableInvite(inviteId, groupId)`. Each one is one or two lines, because the data already tells you who owns what.

If you take one thing from this post, make it this: when a Firestore rule starts to feel complex, stop and look at the document path. The path is part of your security model.

Cheers!
