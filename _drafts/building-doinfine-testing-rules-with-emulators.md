---
layout: post
title: "Building Doinfine: Testing Security Rules with the Firebase Emulators"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, testing, security]
excerpt: The test setup in test/rules, the command to run it, and a sample Firestore and Storage rules test from Doinfine.
---

On 18 December I added `test/rules` (commit `db4db78`: `test(rules): add emulator tests for Firestore and Storage rules`). There are 18 tests: 14 in `firestore.rules.test.js` and 4 in `storage.rules.test.js`. They run against the Firebase emulators, not the real project.

## Setup

`test/rules/package.json`:

```json
{
  "name": "rules",
  "version": "1.0.0",
  "private": true,
  "description": "Firestore and Storage rules tests for Doinfine",
  "type": "commonjs",
  "scripts": {
    "test": "cd ../.. && firebase emulators:exec --only firestore,storage \"node --test test/rules/firestore.rules.test.js test/rules/storage.rules.test.js\""
  },
  "devDependencies": {
    "@firebase/rules-unit-testing": "^6.0.0",
    "firebase": "^13.5.1"
  }
}
```

Install and run from `test/rules`:

```sh
npm install
npm test
```

Or run the command directly from the repo root:

```sh
firebase emulators:exec --only firestore,storage \
  "node --test test/rules/firestore.rules.test.js test/rules/storage.rules.test.js"
```

The emulator ports come from `firebase.json`: Firestore 8080, Storage 9199. Node's built-in test runner is used, with `node:test` and `node:assert/strict`.

## The test environment

`initializeTestEnvironment` loads the real rules files from the repo root and points at the emulators. From `firestore.rules.test.js`:

```js
before(async () => {
  testEnv = await initializeTestEnvironment({
    projectId: 'doinfine-rules-test',
    firestore: {
      host: '127.0.0.1',
      port: 8080,
      rules: readFileSync(resolve(__dirname, '../../firestore.rules'), 'utf8'),
    },
  });
});
```

Before each test the data is cleared and a small world is seeded with rules disabled, using `testEnv.withSecurityRulesDisabled`:

```js
beforeEach(async () => {
  await testEnv.clearFirestore();
  await testEnv.withSecurityRulesDisabled(async (context) => {
    const db = context.firestore();
    await setDoc(doc(db, 'users/alice'), { name: 'Alice' });
    await setDoc(doc(db, 'users/bob'), { name: 'Bob' });
    await setDoc(doc(db, 'users/carol'), { name: 'Carol' });
    await setDoc(doc(db, 'users/dave'), { name: 'Dave' });
    await setDoc(doc(db, 'groups/g1'), { name: 'Group One' });
    await setDoc(doc(db, 'groups/g1/members/alice'), {
      userId: 'alice',
      role: 'owner',
      joinedAt: serverTimestamp(),
    });
    await setDoc(doc(db, 'groups/g1/members/bob'), {
      userId: 'bob',
      role: 'member',
      joinedAt: serverTimestamp(),
    });
    await setDoc(doc(db, 'invites/i1'), {
      groupId: 'g1',
      groupName: 'Group One',
      createdBy: 'alice',
      createdByName: 'Alice',
      expiresAt: null,
      revokedAt: null,
    });
    await setDoc(doc(db, 'challenges/c1'), {
      description: 'No coffee for a day',
      value: 2,
    });
  });
});
```

Each test gets a caller with `testEnv.authenticatedContext('alice').firestore()` or `testEnv.unauthenticatedContext().firestore()`, then wraps real reads and writes in `assertSucceeds` and `assertFails`.

## Sample Firestore test

```js
test('joining needs a valid invite for the group', async () => {
  const dave = testEnv.authenticatedContext('dave').firestore();
  await assertFails(
    setDoc(doc(dave, 'groups/g1/members/dave'), {
      userId: 'dave',
      role: 'member',
      joinedAt: serverTimestamp(),
    }),
  );
  await assertFails(
    setDoc(doc(dave, 'groups/g1/members/dave'), {
      userId: 'dave',
      role: 'member',
      inviteId: 'missing',
      joinedAt: serverTimestamp(),
    }),
  );
  await assertSucceeds(
    setDoc(doc(dave, 'groups/g1/members/dave'), {
      userId: 'dave',
      role: 'member',
      inviteId: 'i1',
      joinedAt: serverTimestamp(),
    }),
  );
});
```

And the collection group query test. A collection group query does not match the nested member rule under `groups/{groupId}/members`, so it needs the wildcard rule. The test runs the real queries:

```js
test('collection group queries prove membership and reports', async () => {
  const bob = testEnv.authenticatedContext('bob').firestore();
  const alice = testEnv.authenticatedContext('alice').firestore();
  await assertSucceeds(
    getDocs(query(collectionGroup(bob, 'members'), where('userId', '==', 'bob'))),
  );
  await assertFails(
    getDocs(query(collectionGroup(bob, 'members'), where('userId', '==', 'alice'))),
  );
  ...
});
```

The 14 Firestore test names:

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

## Storage tests

The Storage test file sets up both Firestore and Storage in `initializeTestEnvironment`, then clears both in `beforeEach` and seeds the members. The upload helper:

```js
function upload(context, path, contentType, data = 'test') {
  return context.storage().ref(path).putString(data, 'raw', { contentType });
}
```

Sample test:

```js
test('profile pictures: owner writes, any signed-in user reads', async () => {
  const alice = testEnv.authenticatedContext('alice');
  const bob = testEnv.authenticatedContext('bob');
  const anon = testEnv.unauthenticatedContext();
  await assertSucceeds(upload(alice, 'users/alice/profile.jpg', 'image/jpeg'));
  await assertFails(upload(bob, 'users/alice/profile.jpg', 'image/jpeg'));
  await assertFails(upload(alice, 'users/alice/profile.jpg', 'text/plain'));
  await assertFails(upload(alice, 'users/alice/other.jpg', 'image/jpeg'));
  await assertSucceeds(
    bob.storage().ref('users/alice/profile.jpg').getMetadata(),
  );
  await assertFails(anon.storage().ref('users/alice/profile.jpg').getMetadata());
});
```

The four Storage tests:

- `profile pictures: owner writes, any signed-in user reads`
- `group pictures: only the owner writes`
- `post media: members write images and videos, only the owner deletes`
- `owner can delete all group files`

Because the Storage rules call `firestore.exists()` and `firestore.get()`, these tests also exercise the link between Storage rules and the member docs in Firestore.

## Conclusion

The whole suite is one `package.json`, two test files and one emulator command. Every rule change gets a test, and the test names read as documentation for the security model.

Cheers!
