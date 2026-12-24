---
layout: post
title: "Building Doinfine: Getting Through Google Play in 2026"
date: 2026-12-31
categories: [doinfine]
tags: [android, google-play, release]
excerpt: The app was done. Then came the store checklist: a closed test with 12 testers for 14 days, target API 36, release signing, Data safety, a privacy policy and TestFlight.
---

I thought the hard part of shipping Doinfine was the code. Then I opened the Play Console and the App Store Connect forms.

This post is about the store requirements I hit in December 2026. Some of them are technical. Some are paperwork. One of them is a 14 day waiting period that you cannot code your way out of.

## The rule that decides your launch date: 12 testers for 14 days

This is the one I wrote down in bold in `PUBLISH.md`:

**New personal Play developer accounts need a closed test with at least 12 testers opted in for 14 days in a row. Internal testing does not count.**

Read that again. Not 12 people added to a list. 12 people who have opted in and stayed opted in, for 14 days in a row, in a **closed** test track. Internal testing does not meet the requirement, no matter how many testers you have there.

That changes the schedule completely. The app was on internal testing quickly, and that is great for me and a few friends. But production on Google Play starts a clock that takes two weeks before it can even start. If you are planning a launch date, plan backwards from that.

## Target API 36

In 2026, new apps and updates have to target API level 36 on Android. The good news is that with Flutter 3.47.1 the app already does. `android/app/build.gradle.kts` sets:

```kotlin
compileSdk = flutter.compileSdkVersion
targetSdk = flutter.targetSdkVersion
```

And in Flutter 3.47.1, `FlutterExtension.kt` in the Flutter tool defines both as 36. So the app met the target without me hardcoding a number. I checked the Flutter SDK source to confirm, because the Gradle file just says `flutter.targetSdkVersion` and I wanted to know what that actually was.

The namespace and application id are `app.doinfine.mobile`. The Java and Kotlin targets are both 17, because newer Flutter versions and plugins expect that.

## Release signing

For a long time the app was signed with the debug key. That is fine for local builds. It is not fine for uploading.

The release setup:

- A keystore file, `upload-keystore.jks`, kept in a password manager, never in git.
- A local `android/key.properties` file with `storePassword`, `keyPassword`, `keyAlias=upload` and the full `storeFile` path. It is in `android/.gitignore`, so it stays out of the repo.
- `build.gradle.kts` reads `key.properties` if it exists, creates a `release` signing config, and uses it for release builds. If the file is missing, it falls back to debug signing so a fresh clone still builds.

The keystore and the passwords are the two things you cannot recover easily. `PUBLISH.md` says the fix for a lost keystore or password is to request an upload key reset in the Play Console. Better to just keep backups.

There is one Android signing detail that comes back later, in the deep links post. When Play ships your app, it signs it with the Play app signing key, not your upload key. Any fingerprint that needs to match the installed app must be the Play one.

## The build number never repeats

`pubspec.yaml` holds the version in the form `version: 1.0.0+1`. The part after `+` is the build number.

The rule in `PUBLISH.md`: the build number must be higher than any already uploaded to **either** store, and you must never reuse one. So a build uploaded to TestFlight as `+10` means the next Android build cannot be `+10`. One shared counter.

On the 22nd I bumped the version to `0.1.0+1`, and on the 24th set it back to `1.0.0+1` with commit `916483e`. The CI pipeline later overrides the build number at build time with `GITHUB_RUN_NUMBER + 100`, so run numbers and store build numbers do not collide.

The troubleshooting table in `PUBLISH.md` has an entry for "Build number already used": increase the number after the `+` and rebuild.

## Data safety and the privacy policy

Google Play wants a Data safety form. You declare what data you collect, whether it is shared, whether it is encrypted in transit, and how users can delete it. Apple asks similar privacy questions.

For Doinfine the answers come straight from the privacy policy on the hosting site (`hosting/public/privacy.html`):

- Data collected: email, name, group info, content (fines, challenges, photos, videos), technical/usage/diagnostic data
- Processors: Google Firebase (Auth, Firestore, Storage, Hosting, Analytics, Crashlytics, Performance Monitoring)
- Encryption in transit: yes, Firebase uses HTTPS
- Account deletion: in the app, plus email support@doinfine.app

Having the policy written and hosted at a public URL was needed for both stores. The privacy and terms pages went live on Firebase Hosting with the landing page, and I updated them on the 22nd (commit `dd404ee`).

Signup also now requires agreeing to the policy (commit `0d0b502`), which is one more thing both stores look at.

## iOS side of the paperwork

The iPhone build needs a few declarations that feel unrelated to the app:

- **`ITSAppUsesNonExemptEncryption`** set to `false` in `Info.plist` (commit `c89701f`). Without it, App Store Connect may hold the build for an export compliance question.
- **Permission strings** in `Info.plist`: `NSCameraUsageDescription` ("Take photos and videos for fines."), `NSMicrophoneUsageDescription` ("Record sound with videos for fines.") and `NSPhotoLibraryUsageDescription` ("Choose photos and videos for fines."). The app would crash or get rejected without them.
- **The Apple team** set in the Xcode project (commit `f708e6b`), and the associated domains entitlement for referral links.

On TestFlight, the first builds go to internal testers. External testers (people outside your App Store Connect team) need an external group, and the build may need Beta App Review first. `PUBLISH.md` has a note about that. Another entry in the table: if an old version keeps getting offered to testers, expire that build in TestFlight.

## Internal testing in practice

Internal testing on Google Play needs two things for each tester: their Google account added to the tester list, and the opt-in link sent to them. Google does not email the link, so I had to send it myself.

The troubleshooting table also notes "Item not found" on Android. On a first release, it can take a few hours to clear. Check that the tester account is on the list, the app is in their library, and the app is available in their country.

For iOS, building on the Mac mini and uploading through Transporter worked for the first manual releases. Later I moved to a CI pipeline with Fastlane, which is the next post.

## A checklist that actually helped

Putting the release steps in `PUBLISH.md` was one of the best things I did. Before every release:

1. Commit changes and run `flutter test`.
2. Bump the version in `pubspec.yaml`.

Then the Android steps (restore keystore, create `key.properties`, build app bundle, upload the `.aab`, add release notes), the iOS steps (build ipa on the Mac mini, deliver with Transporter, wait for processing, answer export compliance, add to tester group) and the troubleshooting table.

A markdown file in the repo sounds boring. But at 11pm before a release, it is the difference between calm and panic.

## What I learned

Store requirements are a project of their own. The code gets you 90% of the way, and the last 10% is forms, declarations, signing keys, build numbers and waiting periods.

Start the 12 tester closed test as early as you can. That is the one thing you cannot speed up with code.

Cheers!
