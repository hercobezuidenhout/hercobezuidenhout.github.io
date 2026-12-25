---
layout: post
title: "Building Doinfine: Invite Deep Links on Android and iOS"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, deep-links, android, ios]
excerpt: The files that make https://doinfine-v0.web.app/join/<inviteId> open the app: manifest intent filter, assetlinks.json, entitlements, the AASA file, Hosting headers and the go_router redirect.
---

An invite link is `https://doinfine-v0.web.app/join/<inviteId>`. On a phone with the app installed it should open the app. On a phone without the app it should open a web page. That is three things agreeing: the app config, the website files and the signing key.

## Hosting rewrite

`firebase.json` serves `join.html` for every `/join/` path:

```json
"rewrites": [
  {
    "source": "/join/**",
    "destination": "/join.html"
  }
]
```

The page is static and does not query Firestore. A visitor cannot use it to check whether an invite id exists.

## Android

`android/app/src/main/AndroidManifest.xml`, inside the main activity:

```xml
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data
        android:scheme="https"
        android:host="doinfine-v0.web.app"
        android:pathPrefix="/join/" />
</intent-filter>
```

`https://doinfine-v0.web.app/.well-known/assetlinks.json`:

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "app.doinfine.mobile",
      "sha256_cert_fingerprints": ["06:B7:2C:A2:F7:F1:77:BD:D4:5C:94:69:BF:00:42:51:7D:6F:77:8A:AB:E5:95:22:73:DF:66:3A:75:16:8B:3E"]
    }
  }
]
```

Use the SHA-256 of the **Play app signing key** from the Play Console, not the upload key. Google Play re-signs the app with the Play app signing key, so that is the certificate on installed devices. `PUBLISH.md` also says to add the fingerprint in Firebase and to redeploy Hosting after a change. Commit `171f0a3` set the fingerprint.

## iOS

`ios/Runner/Runner.entitlements`:

```xml
<key>com.apple.developer.associated-domains</key>
<array>
  <string>applinks:doinfine-v0.web.app</string>
</array>
```

`https://doinfine-v0.web.app/.well-known/apple-app-site-association`:

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": ["8G3Y4PY3K7.app.doinfine.mobile"],
        "components": [
          {
            "/": "/join/*"
          }
        ]
      }
    ]
  }
}
```

The app id is the Apple Team ID plus the bundle id. Commit `454a49d` fixed the team id in this file. The Apple team is also set in the Xcode project in commit `f708e6b`.

## Content types

`firebase.json` sets `application/json` for both files:

```json
"headers": [
  {
    "source": "/.well-known/assetlinks.json",
    "headers": [
      {
        "key": "Content-Type",
        "value": "application/json"
      }
    ]
  },
  {
    "source": "/.well-known/apple-app-site-association",
    "headers": [
      {
        "key": "Content-Type",
        "value": "application/json"
      }
    ]
  }
]
```

Deploy the site with:

```sh
firebase deploy --only hosting
```

## Inside the app

`lib/routing/router.dart` has a `join` route with path parameter `inviteId`, which opens `AcceptInviteScreen`. The redirect saves the invite id when the user is not signed in:

```dart
Future<String?> _redirect(BuildContext context, GoRouterState state) async {
  final pendingInviteRepository = context.read<PendingInviteRepository>();
  final loggedIn = await context.read<AuthRepository>().isAuthenticated;
  final onAuthRoute =
      state.matchedLocation == Routes.login ||
      state.matchedLocation == Routes.signup ||
      state.matchedLocation == Routes.forgotPassword;

  if (loggedIn) {
    if (state.matchedLocation == Routes.forgotPassword) return Routes.groups;
    return null;
  }
  if (onAuthRoute) return null;

  if (state.matchedLocation.startsWith('/join/')) {
    pendingInviteRepository.save(state.uri.pathSegments.last);
  }
  return Routes.login;
}
```

The invite id is kept in `PendingInviteRepository` until the user signs in or signs up, then the join flow can use it. `lib/ui/invite/accept/` holds `AcceptInviteScreen` and `AcceptInviteViewModel`.

## The join page

`hosting/public/join.html` is a static page with the invite heading, a short description, a "Join the waitlist" button linking to `/#waitlist`, and the note "If you already have the app, open this link again to join." Its stylesheet link is `../styles.css`; commit `8046e87` fixed the path to that value.

## Conclusion

A deep link works when the manifest filter or entitlement, the `.well-known` file with the right content type, and the real store signing certificate all match. The link then opens the app; if the user is signed out, the invite id is saved and used after login.

Cheers!
