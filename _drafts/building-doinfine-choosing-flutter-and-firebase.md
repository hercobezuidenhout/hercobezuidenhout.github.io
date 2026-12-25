---
layout: post
title: "Building Doinfine: Flutter and Firebase Project Setup"
date: 2026-12-27
categories: [doinfine]
tags: [flutter, firebase]
excerpt: The stack, package versions and Firebase services Doinfine uses, with the files that set them up.
---

Doinfine is a game for close friend circles. You create a group, invite your friends and fine each other for small things. The fined person clears the fine by completing a challenge, like ten push-ups or a parkrun. There is no money in the product.

The first commit, `init: Flutter application`, was on 26 October 2026. By 24 December there were 94 commits, and the app was on Google Play internal testing, TestFlight and Firebase Hosting.

This series follows the build in order. This post covers the stack and the project setup.

## The stack

- **Flutter** for one Android and iOS codebase, in Dart.
- **Firebase Authentication** for accounts.
- **Cloud Firestore** for profiles, groups, invites, posts and challenges.
- **Cloud Storage for Firebase** for profile pictures, group pictures and post media.
- **Cloud Functions** for server-side work.
- **Firebase Hosting** for the landing page, join page and deep-link files.

The versions at the end of the project were Flutter 3.47.1 and Dart 3.13.1 on the stable channel. `pubspec.yaml` sets the Dart SDK constraint to `^3.12.2`.

## Packages

The dependencies in `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  firebase_core: ^5.1.0
  provider: ^6.1.5+1
  go_router: ^18.1.1
  firebase_auth: ^7.0.1
  logging: ^1.3.0
  cloud_firestore: ^7.1.0
  qr_flutter: ^4.1.0
  share_plus: ^13.3.1
  firebase_storage: ^14.0.1
  path: ^1.9.1
  image_picker: ^1.2.4
  mime: ^2.1.0
  video_player: ^2.14.1
  material_symbols_icons: ^4.2960.0
  url_launcher: ^6.3.3
```

Dev dependencies include `flutter_test`, `integration_test`, `image_picker_platform_interface: ^2.11.2` for the fake image picker in the integration test, `flutter_lints: ^6.0.0`, `flutter_launcher_icons: 0.14.4` and `flutter_native_splash: ^2.4.8`.

The app version in `pubspec.yaml` is `1.0.0+1`.

## App entry point

`lib/main.dart` initialises Firebase, then wraps the app in the providers from `lib/config/dependencies.dart`:

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);
  runApp(MultiProvider(providers: providers, child: const MainApp()));
}
```

`MainApp` is a `MaterialApp.router`. It uses `AppTheme.light` and `AppTheme.dark` with `ThemeMode.system`, the `AppLocalizationDelegate`, and `router(context.read())` from `lib/routing/router.dart`.

The Firebase project id is `doinfine-v0`. The Android application id is `app.doinfine.mobile`. Both are in `firebase.json` and `android/app/build.gradle.kts`.

## Firebase configuration

`firebase.json` configures hosting, Firestore, Storage, Functions and the local emulators. The emulator ports are:

- Auth: 9099
- Firestore: 8080
- Storage: 9199
- Functions: 5001

The emulator UI is disabled with `"enabled": false`, and `singleProjectMode` is on.

`firestore.indexes.json` holds the indexes. `firestore.rules` and `storage.rules` hold the security rules. `functions/` holds the TypeScript Cloud Functions.

## Commands

These are the commands the repo uses. They are the same ones in the GitHub Actions workflow, the test README and `PUBLISH.md`:

```sh
flutter pub get
flutter analyze
flutter test
```

Build commands from `PUBLISH.md`:

```sh
flutter build appbundle
flutter build ipa
```

Emulator tests (details in the testing posts):

```sh
npm --prefix functions install
npm --prefix functions run build
firebase emulators:exec --project doinfine-v0 --only auth,firestore,storage,functions \
  "flutter test integration_test/challenge_flow_test.dart -d <device-id>"
```

## Conclusion

The stack is Flutter on top of Firebase, pinned by the versions in `pubspec.yaml`, with one Firebase project for the app, the functions and the hosting site. The rest of the series covers the architecture, data model, rules, functions, tests and releases.

Cheers!
