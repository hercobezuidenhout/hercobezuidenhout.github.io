---
layout: post
title: "Building Doinfine: End-to-End Testing Against the Firebase Emulators"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, testing, flutter]
excerpt: The command and setup for integration_test/challenge_flow_test.dart, which runs the app against the Auth, Firestore, Storage and Functions emulators and checks the witness and fine payment flow.
---

`integration_test/challenge_flow_test.dart` is one `testWidgets` test. It runs the real app with the emulators, posts a challenge with a photo, signs in as a second user, taps Witness, and checks the database after `payChallengeFines` runs. Commit `f5a8bfc` added it on 17 December.

## Prerequisites and command

From `integration_test/README.md`:

- Flutter SDK and a connected device or simulator (`flutter devices`)
- Firebase CLI
- Java 11 or newer on `PATH`, or `JAVA_HOME` set
- Node.js and the functions dependencies

Run it:

```sh
npm --prefix functions install
npm --prefix functions run build
firebase emulators:exec --project doinfine-v0 --only auth,firestore,storage,functions "flutter test integration_test/challenge_flow_test.dart -d <device-id>"
```

Replace `<device-id>` with an id from `flutter devices`. If Java is not on `PATH`, the README has:

```sh
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
export PATH="$JAVA_HOME/bin:$PATH"
```

The emulator ports are in `firebase.json`: Auth 9099, Firestore 8080, Storage 9199, Functions 5001.

## Connecting to the emulators

```dart
await Firebase.initializeApp(
  options: DefaultFirebaseOptions.currentPlatform,
);

final host = Platform.isAndroid ? '10.0.2.2' : '127.0.0.1';
final auth = FirebaseAuth.instance;
final db = FirebaseFirestore.instance;
final storage = FirebaseStorage.instance;

await auth.useAuthEmulator(host, 9099);
db.useFirestoreEmulator(host, 8080);
await storage.useStorageEmulator(host, 9199);
```

On an Android emulator the host is `10.0.2.2`. The iOS simulator uses `127.0.0.1`. The app has no callable functions; the Functions emulator runs the Firestore triggers.

## The fake image picker

The challenge needs at least one media item. The test replaces `ImagePickerPlatform.instance`:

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

The file is written to a temp directory from a base64 1x1 PNG:

```dart
const _pngBase64 =
    'iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mNkYAAAAAYAAjCB0C8AAAAASUVORK5CYII=';
```

```dart
final tempDir = await Directory.systemTemp.createTemp(
  'challenge-flow-test',
);
addTearDown(() async {
  if (await tempDir.exists()) {
    await tempDir.delete(recursive: true);
  }
});
final imageFile = File('${tempDir.path}/challenge.png');
await imageFile.writeAsBytes(base64Decode(_pngBase64));
ImagePickerPlatform.instance = _FakeImagePicker(imageFile.path);
```

## Seeding data

The test creates two Auth users (`poster@test.local` and `witness@test.local`, password `testpass123`), signs out, then writes the group, members, user docs, challenge and fines directly with the Firestore SDK.

The group is `challenge-test-group` named "Challenge test", with the poster as `owner` and the witness as `member`. The challenge is `challenge-run-5k`, description "Run 5 km", value `2`. Four fines are seeded with `Timestamp.fromDate(baseTime.add(offset))` from `DateTime.utc(2026, 1, 1, 12)`:

```dart
await seedFine(_unapprovedOldestFine, Duration.zero, approved: false);
await seedFine(_approvedOldestFine, const Duration(minutes: 1), approved: true);
await seedFine(_approvedSecondFine, const Duration(minutes: 2), approved: true);
await seedFine(_approvedNewerFine, const Duration(minutes: 3), approved: true);
```

The unapproved fine is the oldest, so the test checks that it is skipped. The newer approved fine checks the value limit of 2.

## The UI steps

```dart
await tester.pumpWidget(
  MultiProvider(providers: providers, child: const MainApp()),
);
await pumpUntilFound(tester, find.text('Welcome back'));

await signIn(tester, _posterEmail);
await tester.tap(find.text(_groupName));
await pumpUntilFound(tester, find.byIcon(Icons.emoji_events));
await tester.tap(find.byIcon(Icons.emoji_events));
await pumpUntilFound(tester, find.text(_challengeDescription));
await tester.tap(find.text(_challengeDescription));
await pumpUntilFound(tester, find.text('What did you do?'));

await tester.enterText(find.byType(TextField), _postDescription);
await tester.pump();
await tester.tap(find.text('LIBRARY'));
await pumpUntilFound(tester, find.text('1 of 5 attachments'));
```

It scrolls to `POST`, taps it, then waits for "Ran 5 km today" and "Paid 0 of 2 fines". The sign-in helper expects the login screen text "Welcome back", two `TextFormField`s, and taps "SIGN IN".

`pumpUntilFound` polls for up to 30 seconds:

```dart
Future<void> pumpUntilFound(
  WidgetTester tester,
  Finder finder, {
  Duration timeout = const Duration(seconds: 30),
}) async {
  final deadline = DateTime.now().add(timeout);
  while (DateTime.now().isBefore(deadline)) {
    await tester.pump();
    if (finder.evaluate().isNotEmpty) return;
    await Future<void>.delayed(const Duration(milliseconds: 100));
  }
  expect(finder, findsWidgets);
}
```

`waitForDoc` polls a Firestore ref with `GetOptions(source: Source.server)` and a 60 second timeout. Reading from the server avoids the local cache.

## Database checks after posting

The test queries challenge posts with `Source.server` and checks one document exists, `issuedBy` is the poster, the description matches, `media` has one item with type `image` and a path starting with `groups/challenge-test-group/posts/<postId>/`. It also calls `getDownloadURL` on that path and expects the URL to contain `$host:9199`. `witnessedBy` and `paidFineIds` must be empty.

The photo on the card is checked with `expectPostPhoto`: it finds the `PostCard` widget, finds its `Image`, asserts the provider is a `NetworkImage` with a URL containing `127.0.0.1:9199`, resolves the stream and checks the decoded width is greater than zero.

## Witness and payment

The poster signs out, the witness signs in, opens the group and taps `👍 Witness`. The test waits with `waitForDoc` until `paidFineIds` has length 2. Then it checks:

- `witnessedBy` is `[witnessId]`
- `paidFineIds` is `[fine-approved-oldest, fine-approved-second]`
- both of those fines have `paidBy` set to the poster's uid
- `fine-unapproved-oldest` and `fine-approved-newer` still have `paidBy` null

Then it checks the UI shows "Paid 2 of 2 fines", "👍 1", no "👍 Witness" button, and the photo.

## Conclusion

One test covers the hardest flow: real screens, real repositories, real rules and the real `payChallengeFines` function, all on local emulators. The helpers (`pumpUntilFound`, `waitForDoc`, `expectPostPhoto`) are in the same file.

Cheers!
