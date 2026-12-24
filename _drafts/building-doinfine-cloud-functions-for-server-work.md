---
layout: post
title: "Building Doinfine: Cloud Functions for the Work Clients Must Not Do"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, cloud-functions, typescript]
excerpt: Four Cloud Functions do the work the app is not allowed to do: pay challenge fines, clean up user data, clean up invites and notify the waitlist owner.
---

There is a rule I set for myself early in Doinfine: the client is never trusted with anything that changes the meaning of the game or cleans up after other documents. Anything like that goes in a Cloud Function.

By the end of the project, `functions/src/index.ts` had four functions. Each one exists because a security rule said no, or because a job needs to sweep across documents the user cannot see.

The functions run on Node 22 with `firebase-admin` 13 and `firebase-functions` 6, written in TypeScript and built with `tsc`. They use the Admin SDK, which bypasses Firestore and Storage rules completely. That is both their power and their danger. The rules do not protect you inside a function, so the logic has to be careful.

## `payChallengeFines`: the core game rule

This is the function the whole challenge feature hangs on.

The idea of the game: you get fined. To clear a fine, someone has to approve it (a group member taps approve). Then you post a challenge, a piece of proof like a photo after a run, and another group member witnesses it. When that happens, your oldest approved unpaid fines get paid, up to the value of the challenge.

The client cannot be allowed to mark its own fines as paid. So `metadata.paidBy` and `metadata.paidFineIds` are blocked in the rules, and this function sets them.

It is a Firestore `onUpdate` trigger on `groups/{groupId}/posts/{postId}`. It runs on every update of every post, so the first job is to exit quickly for the 99% of updates that are not interesting:

- If `after.type` is not `challenge`, return.
- Compare `metadata.witnessedBy` before and after. If no new witness was added, return.
- If `beforeWitnessed.length > 0`, return. This means only the **first** witness counts. Later witnesses do not pay fines again.
- Read the poster (`issuedBy`) and the challenge value (`challengeValue`). If either is missing or the value is zero, return.

Then it finds the fines to pay. It queries the group's posts where `type == "fine"` and `metadata.issuedTo == poster`. In code it filters to unpaid approved fines:

```ts
function isUnpaidApprovedFine(data) {
  if (!data || data.type !== "fine") return false;
  const metadata = data.metadata;
  if (!metadata) return false;
  if (metadata.paidBy != null) return false;
  return asStringList(metadata.approvedBy).length > 0;
}
```

So a fine counts only if it is unpaid and at least one person approved it. The candidates are sorted by `createdAt` ascending, oldest first, and sliced to the challenge value. So a challenge worth 2 clears your two oldest approved fines and leaves the rest.

The payment happens in a Firestore transaction. Inside it, the function reads the challenge again (it might have changed since the trigger fired) and reads each candidate fine again, checks `isUnpaidApprovedFine` once more, and only then sets `metadata.paidBy` to the poster on each fine. It adds the paid fine ids to `metadata.paidFineIds` on the challenge post so the UI can show "Paid 2 of 2 fines".

Why the transaction? Because two witnesses could tap at nearly the same time, or a fine could be deleted between the query and the write. The transaction makes the payment atomic. And the double-check inside the transaction means a fine cannot be paid twice.

The finer details also matter. A fine that is not approved is skipped even if it is older. The test in the integration suite proves this with four seeded fines: an unapproved oldest fine, two approved fines, and one newer approved fine. After a witness, the two approved ones are paid, the unapproved oldest is skipped and the newer approved one stays unpaid.

## `cleanupGroupInvites`: deleting invites on the server

When a group is deleted, its invites need to go. The rules deny client deletes on invites, so this is a Firestore `onDelete` trigger on `groups/{groupId}`.

It calls a small helper `deleteInvites(db, "groupId", groupId)` which queries all invites with that group id and deletes them in batches. The client still deletes the group document itself, its members, its posts and its Storage files. It just no longer touches invites.

This is the smallest function, but it changed the deploy order: functions must go out before the rules, or a client could delete a group before the cleanup function exists and the invites would be orphaned forever.

## `cleanupUserData`: deleting a user, everywhere

Apple and Google both require account deletion, and "delete account" is never a single delete. In Doinfine, a user's data lives in a lot of places:

- the `users/{uid}` document
- the `users/{uid}/blocked` subcollection (the user's own block list)
- profile files at `users/{uid}/`
- the user's membership documents in every group
- posts the user created, was fined in, approved, or witnessed
- reports the user made on posts
- invites the user created
- other users' `blocked` subcollections that contain this user

This function is an Auth `onDelete` trigger. It runs with a long timeout (540 seconds) and `failurePolicy: true` so it retries if something fails.

The order of work:

1. Delete the user's own `blocked` documents and the `users/{uid}` document, then delete the Storage prefix `users/{uid}/`.
2. Find all memberships with a collection group query where `userId == uid`.
3. For each membership:
   - If the group has other members, delete the user's posts in that group and remove the user from `approvedBy` and `witnessedBy` lists on other posts. The function queries posts by `issuedBy`, `metadata.issuedTo`, `metadata.paidBy`, deletes those (and their media files first), and then removes the uid from `metadata.approvedBy` and `metadata.witnessedBy` on the rest.
   - If the user is the last member, delete the whole group: Storage prefix `groups/{groupId}/`, the invites, the other member documents, the posts and the group document itself.
4. Remove the user's uid from every other user's `blocked` subcollection.
5. Remove the user from the `reportedBy` and `reports` lists on posts they reported, and set `reported` to true only if someone else still reports the post.
6. Delete invites the user created.

Each step is wrapped so a failure in one group does not stop the rest. The errors are collected, logged with context, and if any errors remain at the end the function throws one summary error so the retry policy sees it.

Two things I liked about writing this. First, the cleanup removes the user from other people's block lists, which the app can never do, because the rules only allow you to edit your own `blocked` subcollection. Only the server can reach into someone else's subcollection. Second, the function still checks the old `blockedUsers` array on user documents so old data gets cleaned up too.

Deleting documents happens in chunks of 450 per batch. Firestore has a write limit per batch, and user data can include many posts. 450 is safely under the 500 limit.

## `notifyWaitlistSignup`: an email when someone joins the waitlist

The public landing page has a waitlist form. When someone submits their email, the browser writes a document to `waitlist/{emailHash}`, and that triggers this function.

It needs two secrets: `RESEND_API_KEY` and `WAITLIST_NOTIFY_EMAIL`, configured through Firebase Functions secrets. The function reads the new document, builds a short email with the signup time and source, and calls Resend's API to send it to my inbox.

If the secrets are missing it throws, and with `failurePolicy: true` it will retry. If the API call fails it reads the response body and throws with the status so the logs show why.

This is the only function that talks to the outside world. It runs with `onCreate` on `waitlist/{emailHash}`.

## Shared helpers

A few small helpers carry a lot of weight:

- `deleteDocs(db, refs)` batches deletes in groups of 450.
- `deleteStoragePrefix(prefix)` lists all files under a prefix and deletes them, ignoring not-found errors.
- `deleteInvites(db, field, value)` queries invites by `groupId` or `createdBy` and deletes them.
- `deleteGroup(db, groupRef, membershipRef)` handles the last-member case.
- `cleanupGroupPosts(db, groupRef, uid)` handles the remaining-members case.

Nothing in the app calls these functions directly. There are no callable functions. Every function is triggered by Firestore, Auth or nothing at all. That means the app does not need to know the function URLs, and a malicious client cannot invoke them with bad arguments. The only way to trigger them is to do the thing that is already allowed by the rules.

## What I learned about Cloud Functions

The Admin SDK does not care about your rules. That is what makes it useful and what makes it dangerous. Write the function as if the trigger data could be anything.

Do the cheap checks first. `payChallengeFines` fires on every post update in every group, and almost all of those return on line two.

Use transactions when the decision depends on data that can change between the query and the write. The witness payment is the obvious case.

And keep cleanup idempotent. The retry policy may run a function twice after a partial failure. Deleting a document that is already gone should not throw.

That is the whole server side of Doinfine. Four functions, a few helpers, and a lot of trust placed in Firestore triggers.

Cheers!
