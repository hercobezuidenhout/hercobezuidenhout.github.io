---
layout: post
title: "Building Doinfine: Google Play and TestFlight Release Requirements"
date: 2026-12-31
categories: [doinfine]
tags: [android, google-play, release]
excerpt: The Play and TestFlight requirements Doinfine had to meet: target API 36, release signing with key.properties, a unique build number, the 12-tester closed test, Data safety, and the Info.plist keys.
---

The release notes are in `PUBLISH.md` in the repo. These are the requirements and config values around them.

## Target API 36

`android/app/build.gradle.kts` uses the Flutter defaults:

```kotlin
namespace = "app.doinfine.mobile"
compileSdk = flutter.compileSdkVersion
...
applicationId = "app.doinfine.mobile"
minSdk = flutter.minSdkVersion
targetSdk = flutter.targetSdkVersion
```

In Flutter 3.47.1, `packages/flutter_tools/gradle/src/main/kotlin/FlutterExtension.kt` defines:

```kotlin
val compileSdkVersion: Int = 36
```

and `val targetSdkVersion: Int = 36`. So the app targets API 36 without a hardcoded number. Java and Kotlin targets are both 17:

```kotlin
compileOptions {
    sourceCompatibility = JavaVersion.VERSION_17
    targetCompatibility = JavaVersion.VERSION_17
}
```

## Release signing

`PUBLISH.md` lists the one-time setup per machine:

- Restore `upload-keystore.jks` from the password manager.
- Create `android/key.properties`:

  ```properties
  storePassword=<password>
  keyPassword=<password>
  keyAlias=upload
  storeFile=/full/path/to/upload-keystore.jks
  ```

- Check that `android/app/build.gradle.kts` signs release builds with this key.
- Never commit the keystore or `key.properties`.

`android/.gitignore` has `key.properties` and `**/*.keystore`. `build.gradle.kts` loads `key.properties` if it exists and picks the release signing config, otherwise it falls back to debug signing:

```kotlin
signingConfigs {
    create("release") {
        if (keystorePropertiesFile.exists()) {
            keyAlias = keystoreProperties["keyAlias"] as String
            keyPassword = keystoreProperties["keyPassword"] as String
            storeFile = file(keystoreProperties["storeFile"] as String)
            storePassword = keystoreProperties["storePassword"] as String
        }
    }
}

buildTypes {
    release {
        signingConfig = if (keystorePropertiesFile.exists()) {
            signingConfigs.getByName("release")
        } else {
            signingConfigs.getByName("debug")
        }
    }
}
```

The Play app signing key fingerprint is what goes into `assetlinks.json` (see the deep links post). `PUBLISH.md` also says to request an upload key reset in Play Console if the keystore or password is lost.

## Build number

`pubspec.yaml` has `version: 1.0.0+1`. The part after `+` is the build number. From `PUBLISH.md`: the build number must be higher than any already uploaded to either store, and never reused. On 22 December it was changed in commit `ebfe1da`, and on 24 December commit `916483e` set it back to `1.0.0+1`. The CI workflow overrides it with `GITHUB_RUN_NUMBER + 100`.

## The 12 tester rule

From `PUBLISH.md`:

> New personal Play developer accounts need a **closed** test with at least 12 testers opted in for 14 days in a row. Internal testing does not count.

For internal testing, each tester's Google account is added under Testing, and you send them the opt-in link yourself. Google does not email it.

The troubleshooting table in `PUBLISH.md`:

| Problem | Fix |
|---|---|
| "Item not found" on Android | Wait a few hours on a first release. Check the tester account, saved list and countries. |
| Build number already used | Increase the number after `+` and rebuild. |
| Lost keystore or password | Request an upload key reset in Play Console. |
| Old iOS version still offered | Expire that build in TestFlight. |

## Manual upload steps

Android, from `PUBLISH.md`:

1. `flutter build appbundle`
2. In Play Console: Testing, Internal testing, Create new release.
3. Upload `build/app/outputs/bundle/release/app-release.aab`.
4. Add release notes, save and roll out.

iOS:

1. `flutter build ipa` on the Mac mini.
2. Drag the `.ipa` from `build/ios/ipa/` into Transporter and click Deliver.
3. Wait for processing in App Store Connect, TestFlight.
4. Answer the export compliance question if asked.
5. Add the build to a tester group.

External testers need an external group and the build may need Beta App Review.

## iOS Info.plist

`ios/Runner/Info.plist` contains:

```xml
<key>ITSAppUsesNonExemptEncryption</key>
<false/>
<key>NSCameraUsageDescription</key>
<string>Take photos and videos for fines.</string>
<key>NSMicrophoneUsageDescription</key>
<string>Record sound with videos for fines.</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>Choose photos and videos for fines.</string>
```

`ITSAppUsesNonExemptEncryption` was added in commit `c89701f`. The Apple team was set in commit `f708e6b`. The bundle display name is `Doinfine`.

## Data safety and the policy

The Data safety answers come from `hosting/public/privacy.html`, which is on the public Hosting site. It lists the data collected, Google Firebase as the processor, account deletion in the app or by email to support@doinfine.app, and the 30 day deletion window. The policy URL is the one given to both stores.

## Conclusion

The store work is config: API 36 from Flutter, a release signing config reading `key.properties`, one shared build number, the `Info.plist` keys and permissions, a public privacy policy, and the 12-tester closed test on Play.

Cheers!
