---
layout: post
title: "Building Doinfine: Four Cloud Functions for Server-Side Work"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, cloud-functions, typescript]
excerpt: The code and triggers of the four Cloud Functions in functions/src/index.ts: payChallengeFines, cleanupGroupInvites, cleanupUserData and notifyWaitlistSignup.
---

All server-side work in Doinfine is in `functions/src/index.ts`. There are four functions and no callable functions. Every function is started by an Auth or Firestore trigger.

`functions/package.json`:

```json
{
  "name": "functions",
  "private": true,
  "main": "lib/index.js",
  "scripts": {
    "build": "tsc",
    "deploy": "firebase deploy --only functions"
  },
  "engines": {
    "node": "22"
  },
  "dependencies": {
    "firebase-admin": "^13.0.0",
    "firebase-functions": "^6.0.0"
  },
  "devDependencies": {
    "@types/node": "^22.0.0",
    "typescript": "^5.6.0"
  }
}
```

Build and deploy:

```sh
npm --prefix functions install
npm --prefix functions run build
firebase deploy --only functions
```

The functions use the Admin SDK, which bypasses Firestore and Storage rules.

## payChallengeFines

Trigger: `onUpdate` on `groups/{groupId}/posts/{postId}`. When a challenge post gets its first witness, this function marks the poster's oldest approved unpaid fines as paid, up to the challenge value.

It exits early for most updates:

```ts
const before = change.before.data();
const after = change.after.data();
if (!before || !after) return;
if (after.type !== "challenge") return;

const beforeWitnessed = asStringList(beforeMeta.witnessedBy);
const afterWitnessed = asStringList(afterMeta.witnessedBy);
const hasNewWitness = afterWitnessed.some(
  (id) => !beforeWitnessed.includes(id),
);
if (!hasNewWitness) return;
if (beforeWitnessed.length > 0) return;
```

`beforeWitnessed.length > 0` means only the first witness pays fines. Then it reads the poster (`after.issuedBy`) and the challenge value. The query:

```ts
const finesSnapshot = await posts
  .where("type", "==", "fine")
  .where("metadata.issuedTo", "==", poster)
  .get();
const candidates = finesSnapshot.docs
  .filter((doc) => isUnpaidApprovedFine(doc.data()))
  .sort(
    (a, b) => createdAtMillis(a.data()) - createdAtMillis(b.data()),
  )
  .slice(0, value);
```

The filter:

```ts
function isUnpaidApprovedFine(data: Record<string, unknown> | undefined) {
  if (!data || data.type !== "fine") return false;
  const metadata = data.metadata as Record<string, unknown> | undefined;
  if (!metadata) return false;
  if (metadata.paidBy != null) return false;
  return asStringList(metadata.approvedBy).length > 0;
}
```

The payment runs in a transaction. Inside it the function reads the challenge and each candidate fine again, checks `isUnpaidApprovedFine` again, sets `metadata.paidBy` to the poster on each fine, and appends the paid ids to `metadata.paidFineIds` on the challenge post:

```ts
await db.runTransaction(async (transaction) => {
  const latestChallenge = await transaction.get(change.after.ref);
  const fineSnaps = [];
  for (const fine of candidates) {
    fineSnaps.push(await transaction.get(fine.ref));
  }
  ...
  for (const fine of fineSnaps) {
    if (!isUnpaidApprovedFine(fine.data())) continue;
    transaction.update(fine.ref, { "metadata.paidBy": poster });
    paidNow.push(fine.id);
  }
  if (paidNow.length > 0) {
    transaction.update(change.after.ref, {
      "metadata.paidFineIds": [...paidFineIds, ...paidNow],
    });
  }
});
```

`metadata.paidBy` and `metadata.paidFineIds` are blocked in the rules, so this function is the only writer.

## cleanupGroupInvites

Trigger: `onDelete` on `groups/{groupId}`. It queries `invites` where `groupId` equals the deleted group id and deletes them:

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

The client still deletes the group doc, its member docs and post docs.

## cleanupUserData

Trigger: `auth.user().onDelete`, with a 540 second timeout and `failurePolicy: true`:

```ts
export const cleanupUserData = functions
  .runWith({ failurePolicy: true, timeoutSeconds: 540 })
  .auth.user()
  .onDelete(async (user) => {
```

What it deletes, in order:

1. The user's own `users/{uid}/blocked` docs, the `users/{uid}` doc, and the Storage prefix `users/{uid}/`.
2. For each membership from `collectionGroup("members").where("userId", "==", uid)`:
   - If other members remain: delete posts where `issuedBy`, `metadata.issuedTo` or `metadata.paidBy` is this uid (and their media files), remove the uid from `metadata.approvedBy` and `metadata.witnessedBy` on the remaining posts with `FieldValue.arrayRemove`, and delete the membership doc.
   - If no other members remain: `deleteGroup` deletes the Storage prefix `groups/{groupId}/`, the invites, the other member docs, the posts and the group doc.
3. Delete `users/{otherUid}/blocked/{uid}` for every user doc.
4. For posts where `reportedBy` contains the uid, remove the user's report entry, remove the uid from `reportedBy`, and set `reported` to `reportedBy.length > 0`.
5. Delete invites where `createdBy` equals the uid.

Batches are 450 deletes per commit:

```ts
async function deleteDocs(db: Firestore, refs: DocumentReference[]) {
  for (let i = 0; i < refs.length; i += 450) {
    const batch = db.batch();
    for (const ref of refs.slice(i, i + 450)) {
      batch.delete(ref);
    }
    await batch.commit();
  }
}
```

Storage deletes use `bucket.getFiles({ prefix })` and `file.delete({ ignoreNotFound: true })`, so a retry does not fail on a missing file. Each group is wrapped in try/catch, errors are collected, and at the end the function throws:

```ts
throw new Error(`Cleanup failed for ${errors.length} step(s): ${details}`);
```

The retry policy then runs the function again.

## notifyWaitlistSignup

Trigger: `onCreate` on `waitlist/{emailHash}`, with two secrets:

```ts
export const notifyWaitlistSignup = functions
  .runWith({
    secrets: ["RESEND_API_KEY", "WAITLIST_NOTIFY_EMAIL"],
    failurePolicy: true,
  })
  .firestore.document("waitlist/{emailHash}")
  .onCreate(async (snapshot) => {
```

It reads `RESEND_API_KEY` and `WAITLIST_NOTIFY_EMAIL` from `process.env`, throws `Waitlist notification email is not configured` if either is missing, then posts to `https://api.resend.com/emails` with the email, join time and source. A non-OK response throws `Waitlist notification failed (<status>): <body>`.

## Conclusion

Four triggers cover the game logic, invite cleanup, account cleanup and the waitlist email. Keep the cheap checks first, use a transaction when data can change between read and write, and make cleanup safe to run twice.

Cheers!
