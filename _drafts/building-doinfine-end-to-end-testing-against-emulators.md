---
layout: post
title: "Building Doinfine: End-to-End Testing Against the Firebase Emulators"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, testing, flutter]
excerpt: One integration test runs the real Doinfine app, the real rules and a real Cloud Function against the Firebase emulators. It taps through the challenge flow and checks the database afterwards.
---

Rules tests prove the database is safe. They do not prove the app works. For that I wrote a single integration test that runs the real Flutter app against the Firebase emulators: Auth, Firestore, Storage and Functions, all local, no real project, no real data.

It tests the most complicated flow in Doinfine, the challenge flow. A user posts a challenge with a photo, another user witnesses it, and the Cloud Function pays the poster's oldest approved fines.

`integration_test/challenge_flow_test.dart` is that test. It is one long `testWidgets` block and it earned every line.

## The command

The README in `integration_test` spells it out. Build the functions first, then run the test inside the emulator suite:

```sh
npm --prefix functions install
npm --prefix functions run build
firebase emulators:exec --project doinfine-v0 --only auth,firestore,storage,functions \
  "flutter test integration_test/challenge_flow_test.dart -d <device-id>"
```

`<device-id>` is from `flutter devices`, for example a booted iPhone simulator or an Android emulator.

Prerequisites, all written down in the README so future me does not forget:

- Flutter SDK and a connected device or simulator
- Firebase CLI
- Java 11 or newer on `PATH`, or `JAVA_HOME` set. The Firestore and Storage emulators need it. On my machine I point `JAVA_HOME` at `/Applications/Android Studio.app/Contents/jbr/Contents/Home`
- Node.js and the functions dependencies installed

The emulator ports come from `firebase.json`: Auth 9099, Firestore 8080, Storage 9199, Functions 5001. The UI emulator is disabled.

## Pointing the app at the emulators

Inside the test, `Firebase.initializeApp` uses the same `DefaultFirebaseOptions` as the app, then connects each service to its emulator.

There is one Android detail: on an Android emulator the host machine is `10.0.2.2`, not `127.0.0.1`. On iOS the simulator shares the host network, so it is `127.0.0.1`. The test picks the host based on `Platform.isAndroid`.

```dart
final host = Platform.isAndroid ? '10.0.2.2' : '127.0.0.1';
await auth.useAuthEmulator(host, 9099);
db.useFirestoreEmulator(host, 8080);
await storage.useStorageEmulator(host, 9199);
```

The Functions emulator is not called directly by the app (there are no callable functions), but Firestore and Auth triggers fire from the emulator suite, so `payChallengeFines` runs locally when the witness updates the post.

## Faking the image picker

The challenge flow requires at least one media item. `image_picker` opens a native sheet, which no test can drive. So the test replaces `ImagePickerPlatform.instance` with a fake that returns one file.

```dart
class _FakeImagePicker extends ImagePickerPlatform {
  _FakeImagePicker(this.path);
  final String path;

  @override
  Future<List<XFile>> getMedia({required MediaOptions options}) async {
    return [XFile(path)];
  }
}
```

The file is a real 1x1 PNG, decoded from a base64 constant and written to a temporary directory. The directory is cleaned up with `addTearDown`. Because the upload goes all the way to the Storage emulator, a real file is needed and not just a path.

## Setting the scene

The test needs a known world. It creates two users through the Auth emulator: `poster@test.local` and `witness@test.local`, same password. Then it signs out and seeds Firestore with elevated-ish direct writes. (No rules are involved for the seeding because the emulator suite is not running the app's rules for the test's own SDK writes? Actually the test uses the normal client SDK with the current unauthenticated state.)

That is an important detail: after creating the two users, the test signs out. Writing the group, members, user docs, challenge and fines happens while signed out, which suggests the emulator in this test setup allowed it. I kept it that way because it made setup simple, and the rules are tested separately in `test/rules`. (Worth knowing: this is a test that exercises the app's logic and trigger behaviour, not the database rules.)

The seeded data:

- A group `challenge-test-group` named "Challenge test" with the poster as `owner` and the witness as `member`
- User documents with names "Poster" and "Witness"
- A challenge document `challenge-run-5k` with description "Run 5 km" and value `2`
- Four fines for the poster from the witness, all unpaid:
  - `fine-unapproved-oldest`: oldest, not approved
  - `fine-approved-oldest`: one minute later, approved by the witness
  - `fine-approved-second`: another minute later, approved
  - `fine-approved-newer`: another minute later, approved

The timestamps are built from a fixed base time, `2026-01-01 12:00 UTC`, with minute offsets, so ordering is deterministic.

That four-fine setup is designed to test three rules at once: the oldest fine is skipped because it is unapproved, the two oldest approved fines are paid, and the newer approved fine stays unpaid because the challenge value is 2.

## The walkthrough

Now the app itself starts:

```dart
await tester.pumpWidget(
  MultiProvider(providers: providers, child: const MainApp()),
);
```

`providers` is the app's real dependency injection from `config/dependencies.dart`. So the test runs the real screens, the real ViewModels and the real repositories.

From there it is a UI journey:

1. Sign in as the poster on the "Welcome back" screen.
2. Tap the group name in the list.
3. Tap the challenge icon (`Icons.emoji_events`).
4. Tap the challenge "Run 5 km".
5. Type "Ran 5 km today" into the description field.
6. Tap "LIBRARY" to add the fake image. The screen shows "1 of 5 attachments".
7. Scroll to and tap "POST".

Two helpers make this reliable. `pumpUntilFound` pumps frames until a finder matches or a 30 second timeout expires, because the app waits on network and streams. And `waitForDoc` polls a Firestore document until a condition is true, with a 60 second timeout. Both read from the server with `GetOptions(source: Source.server)` so they do not see stale local cache.

After posting, the test checks both the UI and the database:

- The post text appears and the card says "Paid 0 of 2 fines"
- A query for challenge posts returns exactly one document
- `issuedBy` is the poster, `description` is the typed text
- The media list has one item, type `image`, path starts with `groups/challenge-test-group/posts/<postId>/`
- `getDownloadURL` on that path returns a URL containing `$host:9199`, which proves it is served by the Storage emulator
- `witnessedBy` and `paidFineIds` are empty

Then it checks the post photo on the card. `expectPostPhoto` finds the `PostCard` widget containing the description, finds the `Image` inside it, asserts it is a `NetworkImage` with a URL containing `127.0.0.1:9199`, and resolves the image stream to prove it decodes with a width greater than zero. That last bit catches broken image URLs that a widget test would happily ignore.

## The witness and the Cloud Function

The poster signs out, the witness signs in, opens the group, and sees the post with "Paid 0 of 2 fines" and the "👍 Witness" button. The test taps witness.

The tap updates the post's `metadata.witnessedBy`. That triggers `payChallengeFines` in the Functions emulator. The test waits with `waitForDoc` until the challenge post has `paidFineIds` of length 2. Then it verifies the exact result:

- `witnessedBy` is `[witnessId]`
- `paidFineIds` is the two approved oldest fines **in order**
- Both of those fines have `paidBy` set to the poster's uid
- The unapproved oldest fine still has `paidBy` null
- The newer approved fine still has `paidBy` null

Finally it checks the UI updated: "Paid 2 of 2 fines", "👍 1", the Witness button gone, and the photo still there.

## What I learned from writing this test

Timeouts are real. The Functions emulator, Firestore triggers and Storage upload all take time. Polling helpers with clear timeouts beat fixed `Future.delayed` sleeps.

Read from the server when you assert database state. The local Firestore cache lies in tests.

Check the image actually loads. The test resolves the image provider and checks its width. That is the difference between "the widget has a NetworkImage" and "the photo is on screen".

Keep the scene small but meaningful. Four fines and one challenge is enough to test ordering, approval, value limiting and the trigger, all in one run.

This single test is not a full test suite. It is a smoke test for the hardest flow in the product, and it runs against a fully local stack. When it passes, the core of Doinfine works.

Cheers!
