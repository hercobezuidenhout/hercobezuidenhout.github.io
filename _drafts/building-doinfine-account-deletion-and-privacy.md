---
layout: post
title: "Building Doinfine: Account Deletion and Privacy"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, privacy, popia]
excerpt: Both app stores require in-app account deletion. Doing it properly meant cleaning up Auth, Firestore, Storage, other users' block lists and reports, and writing a real POPIA privacy policy.
---

"Delete account" sounds like one button and one `delete()` call. Then you look at your data model and realise your user is spread across six places, some of them inside other people's documents.

Doinfine needed account deletion for two reasons. Apple requires any app that lets you create an account to let you delete it in the app. Google requires the same, plus a web link. And since Doinfine is aimed at South African users, there is also the Protection of Personal Information Act (POPIA) to think about, including a privacy policy that says what happens to your data and how to contact the responsible person.

The profile delete screen and the `cleanupUserData` Cloud Function came on the 17th of December (`feat(profile): add delete account screen`, `feat(functions): clean up user data on account delete`). The privacy and terms pages came on the 22nd.

## Why a Cloud Function

The delete screen signs the user out and deletes their Auth account. Firebase Auth deleting a user triggers an Auth `onDelete` Cloud Function. Everything else happens there.

Why not the client? Two reasons. First, rules do not let a user delete posts they did not create, or invite documents, or their own user document. Second, deleting a user means touching documents in other people's data, like removing their uid from other users' block lists and from `reportedBy` lists on posts. Only the Admin SDK can do that.

`cleanupUserData` runs with a 540 second timeout and `failurePolicy: true` so it retries if something fails.

## What gets deleted

The list of places a user exists:

- `users/{uid}`: the profile document
- `users/{uid}/blocked`: the user's block list subcollection
- `users/{uid}/` files: the profile picture
- `groups/{groupId}/members/{uid}`: a membership document in every group the user joined
- posts the user created, was fined in, approved or witnessed
- reports the user made on posts
- invites the user created
- other users' `blocked` subcollections that contain the user's uid

That last one is easy to forget. If Alice blocked Bob and Bob deletes his account, Alice's block list still holds a document for Bob's uid. That is personal data about Bob, so it goes too. The Cloud Function loops over every user document and deletes `users/{theirUid}/blocked/{deletedUid}`.

Reports are similar. If a user reported a post, their report entry and their uid in `reportedBy` come off the post, and `reported` is set to true only if someone else still reports it.

## Groups: two cases

The membership loop is where the logic gets interesting. For every group the user belongs to:

**Other members remain.** The function deletes the posts the user created, was fined in (`metadata.issuedTo`) or paid (`metadata.paidBy`), along with their media files in Storage. Then it removes the user's uid from `metadata.approvedBy` and `metadata.witnessedBy` lists on the remaining posts, so no post keeps pointing at a user who no longer exists. The user's membership document is deleted.

**The user is the last member.** The whole group is deleted. That means the Storage prefix `groups/{groupId}/`, the invites for the group, the other member documents, the posts, and the group document. Nothing is left behind.

Deleting documents is done in batches of 450, which stays under Firestore's 500-write batch limit. Storage cleanup uses `getFiles({ prefix })` and deletes each file with `ignoreNotFound: true`, so running the cleanup twice does not fail.

Each group is wrapped in its own try/catch. One problem in one group does not stop the rest. Errors are logged and collected, and at the end, if any errors remain, the function throws one summary error like:

`Cleanup failed for N step(s): ...`

The retry policy then runs the function again. Idempotency matters here: deleting a document that is already gone should not throw.

## Old data

The `cleanupUserData` function also scans the old `blockedUsers` array on user documents so old data gets cleaned. It first deletes the user's own `blocked` subcollection, then the user document, then the Storage prefix, then memberships, then other users' block entries, then reports, then invites.

The logging is decent too. It logs something like "cleanupUserData started" with the uid and the number of groups, and "Group cleaned" or "Group deleted" per group, plus warnings with the error message when something fails.

## The delete account screen

On the app side, there is a delete account screen in profile. It warns that deletion is permanent, then calls the auth repository to delete the account. The user is signed out and sent back to login.

The privacy policy points to both paths: in-app under account settings, or by emailing support@doinfine.app if someone cannot use the app. That is what the stores look for: an in-app path and a web path.

## The privacy policy

The policy lives at `hosting/public/privacy.html` on the Doinfine Hosting site. I wrote it for South Africa and POPIA, not copied from a US template.

Some of the things it says:

- The responsible party is Herco Bezuidenhout, trading as Doinfine, with an email address and a postal address, and an appointed Information Officer.
- What is collected: account info, profile name, group info, content you create (fines, challenges, photos and videos), technical data, usage data, diagnostics, and support emails.
- Who can see what: members of your groups can see your name, membership and the content in that group, including fines about you and media. Anyone with an invite link or QR code can see the group name and who invited them, and may join. That is why it warns to share invites only with people you trust.
- Photos and videos may include other people, so only post what you have the right to share.
- The service uses Google Firebase: Auth, Firestore, Storage, Hosting, plus Analytics, Crashlytics and Performance Monitoring. It also notes international transfers outside South Africa with POPIA safeguards.
- Data breach notification: tell affected users as soon as reasonably possible and report to the Information Regulator of South Africa.
- POPIA rights: access, correction, deletion, objection, withdrawing consent, complaining to the Information Regulator.
- Account deletion within 30 days, with a note that backup copies and diagnostic data can take longer under Google's retention periods (Firebase Authentication backups up to 180 days).
- The service is not for children under 18.
- Users outside South Africa access it on their own initiative.

The terms page is shorter and sits next to it at `terms.html`.

## Signup now requires agreement

On the 22nd of December I added a change: signup requires agreeing to the privacy policy and terms before you can create an account. Commit `0d0b502` ("feat: require policy agreement on signup") touched `signup_screen.dart`, the localization file, `pubspec.yaml` and the Android manifest. Requiring agreement is another thing the stores look for, and it makes the policy part of the product instead of a link in the footer.

## The store questions

Both stores ask about data collection and deletion. Google Play has a Data safety form where you list what data you collect, whether it is encrypted in transit (Firebase does HTTPS by default), and whether users can request deletion. Apple asks about privacy practices and needs the privacy policy URL.

Having a real policy that matches the data model made those forms much easier to fill in. I knew exactly which data existed because I had just written the rules and the cleanup function for it.

## What I took away

Account deletion is a data model audit. It forced me to list every place a user id appears, including inside other users' data. The Cloud Function is not that long, but it is one of the most important pieces in the project, because it is the promise that leaving is possible.

And a privacy policy is not a legal decoration. Mine describes what the app actually does, including the part about invite links letting people join a group. That honesty is better for users, and it makes the store forms answer themselves.

Cheers!
