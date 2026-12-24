---
layout: post
title: "Building Doinfine: Testing Security Rules with the Firebase Emulators"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, testing, security]
excerpt: I wrote 18 rules tests against the Firestore and Storage emulators. They run in seconds and they caught the kind of mistakes that only show up when a rule says no.
---

Rules are code. That sentence sounds obvious when you write it down, but for the first weeks of Doinfine my Firestore rules were the one part of the project with no tests at all. The Dart tests covered what they could, the integration test covered a real flow, but the rules themselves? Nothing.

If a rule is wrong, the app breaks, or worse, the app leaks. Both are the kind of thing you want to find before your friends install the app, not after.

So on the 18th of December I added `test/rules`, and it turned into one of the highest value things I did all project.

## The tooling

Firebase gives you `@firebase/rules-unit-testing`. It loads your rules files into the emulators, and lets you make calls as different users or as nobody at all, then assert whether each call succeeded or failed.

The setup in `test/rules` is small:

- A `package.json` with `@firebase/rules-unit-testing` 6 and `firebase` 13.
- A `test` script that starts the emulators and runs Node's built-in test runner.
- `storage.rules.test.js` for Storage.
- `firestore.rules.test.js` for Firestore.

The run command is:

```sh
firebase emulators:exec --only firestore,storage \
  "node --test test/rules/firestore.rules.test.js test/rules/storage.rules.test.js"
```

The emulator ports come from `firebase.json`: Firestore on 8080, Storage on 9199. That is it. No credentials, no real project, no data to clean up afterwards.

## How a test is put together

Before any test runs, `initializeTestEnvironment` loads the real `firestore.rules` and `storage.rules` from the repo root. It points at the local emulators and uses a fake project id, `doinfine-rules-test`.

Before every test, the Firestore and Storage data is cleared, then a small world is seeded **with rules disabled**:

- `groups/g1/members/alice` with role `owner`
- `groups/g1/members/bob` with role `member`

Seeding with rules disabled is the trick that makes rule tests manageable. You can create the state you want to test without fighting the very rules under test.

Then each test creates the callers it needs with `authenticatedContext('alice')` or `unauthenticatedContext()`, and asserts with `assertSucceeds` and `assertFails` around real reads and writes.

## The Firestore tests

There are 14 tests in the Firestore file. The names read like a list of everything I was worried about:

- `unauthenticated users cannot read or write`
- `users can read names but only write their own allowed fields`
- `blocked users are private to their owner`
- `groups are only readable by members and only editable by the owner`
- `creating a group with its owner member works in one batch`
- `a non-member cannot add themselves as owner of an existing group`
- `joining needs a valid invite for the group`
- `a non-member can check their own missing membership`
- `collection group queries prove membership and reports`
- `members can create valid posts and outsiders cannot`
- `approve, witness, report and unreport only change allowed fields`
- `owner can transfer ownership and remove members`
- `invites can be read by id and created by members only`
- `challenges are read-only for signed-in users`

Some of my favourite cases:

**Creating a group and its owner in one batch.** The rule says the owner member document may only be created when the group document does not exist yet. So the test writes both in one batch and asserts it works. Without a test like that, you would not notice until a real user taps "Create group" and gets a permission error.

**A non-member trying to promote themselves.** The rule that stops this is the `!exists(group)` check on the owner member create. The test proves it.

**Joining by invite.** The test creates an invite, tries a non-member join with and without a valid invite, and checks that a valid invite for the right group works. This is the flow where the rules check three things in one go: the invite exists, it belongs to this group, and it is neither revoked nor expired.

**Collection group queries.** This one is easy to get wrong in Firestore rules. A collection group query like "all members where userId is me" does not match the nested rule under `groups/{groupId}/members`. It needs its own wildcard rule. The test runs the real query as a user and confirms they only see their own memberships. Same for the reported posts query.

**Approve, witness, report and unreport.** One long test goes through each allowed action and, importantly, tries the disallowed edits around it. Can the person being fined approve their own fine? No. Can the challenge poster witness their own challenge? No. Can a client set `paidBy` directly? No. Can you report the same post twice? No. Can you unreport a post that still has another report and set `reported` to false? No.

Those are the rules I would have broken in a refactor without a test to catch it.

## The Storage tests

There are 4 tests in the Storage file:

- `profile pictures: owner writes, any signed-in user reads`
- `group pictures: only the owner writes`
- `post media: members write images and videos, only the owner deletes`
- `owner can delete all group files`

A helper function uploads a string with a given content type:

```js
function upload(context, path, contentType, data = 'test') {
  return context.storage().ref(path).putString(data, 'raw', { contentType });
}
```

The tests check the rules I care about. A user can upload `users/alice/profile.jpg` but not a `text/plain` file, and not to someone else's folder. A non-member cannot upload a post image. A member can upload `groups/g1/posts/p1/0.jpg` and `1.mp4` but not `bad.jpg` or a `.txt` file. A non-owner member cannot delete a post image, but the owner can. And the owner can delete group files.

Because Storage rules call `firestore.exists()` and `firestore.get()`, these tests also exercise the cross-service link between Storage rules and Firestore member documents. If the member document is missing, the owner check fails. That is exactly the behaviour the app relies on when it deletes Storage files before Firestore documents.

## What the tests gave me

Speed is the first thing. The suite runs in seconds against the emulators, with no network and no cleanup.

Confidence is the second. The rules changed a lot in those last two weeks, like the fix that let a user get their own missing membership. Every change came with a new test or an extended one. The suite grew with the rules.

The third thing is documentation. Reading test names tells you the security model of the app faster than reading the rules file does. "blocked users are private to their owner". "joining needs a valid invite for the group". That is the product's security story in one screen.

## The catch

Tests only test what you write. I wrote tests for the things I thought of. The rules are the contract, but the contract is only as good as my imagination on the day.

Still, 18 tests is infinitely more than zero. And the next time I touch `firestore.rules` or `storage.rules`, I will know within seconds if I broke something.

That is worth the hour it took to set up.

Cheers!
