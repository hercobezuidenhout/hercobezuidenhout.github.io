---
layout: post
title: "Building Doinfine: Invite Links That Survive Install"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, deep-links, android, ios]
excerpt: A shared invite link has to work if the app is installed, and still make sense if it is not. Getting that right came down to three files agreeing with each other.
---

The core growth loop of Doinfine is an invite. You make a group, you share a link or a QR code with your friends, and they join. So the invite link has to work in two very different situations:

1. The friend already has Doinfine installed. The link should open the app, join flow and all.
2. The friend does not have the app yet. The link should open a web page that explains what Doinfine is and invites them to the waitlist, and the app should still understand the invite once they install it.

I thought this would be a quick job. It became a lesson in how Android App Links and iOS Universal Links actually decide whether to hand a URL to an app.

## The URL

Hosted on Firebase Hosting at `doinfine-v0.web.app`. The invite link looks like:

`https://doinfine-v0.web.app/join/<inviteId>`

Under the hood that is one of the invite documents I described in the data model post, with `groupId`, `groupName`, `createdBy`, `createdByName`, `expiresAt` and `revokedAt`.

Firebase Hosting is configured with a rewrite:

```json
"rewrites": [
  {
    "source": "/join/**",
    "destination": "/join.html"
  }
]
```

So every invite URL serves `join.html` on the web, no matter what the invite id is. The page is static. It never looks up the invite in Firestore, which means a random visitor cannot use the page to probe whether invite ids exist or which group they point to.

## Three pieces have to agree

A deep link is not one setting. It is an agreement between the app, the website and the store signing key. On Android it is Android App Links. On iOS it is Universal Links.

### Android: the manifest and assetlinks.json

In `AndroidManifest.xml`, the main activity gets an intent filter:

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

`android:autoVerify="true"` is the part that tells Android to check the website. Android asks for `https://doinfine-v0.web.app/.well-known/assetlinks.json` and matches the package name and the signing certificate fingerprint against the app it is about to install.

My `assetlinks.json` is a small file:

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "app.doinfine.mobile",
      "sha256_cert_fingerprints": ["..."]
    }
  }
]
```

The fingerprint is the part that bites.

When you sign a release manually, your upload key signs the bundle. But Google Play can re-sign your app with the Play app signing key before it reaches devices. So the certificate the installed app actually has on Android is the **Play app signing key**, not the upload key. If you put the upload key's fingerprint in `assetlinks.json`, automatic verification fails on devices and the link opens in the browser instead of the app.

I had to make sure `assetlinks.json` contained the SHA-256 of the Play app signing key from the Play Console, and also keep the fingerprint in Firebase. That is written down in `PUBLISH.md` under the invite links section, with the note to redeploy Firebase Hosting after changing it. Commit `171f0a3` was the fix that set the real Android fingerprint.

### iOS: the entitlements and the AASA file

On iOS the app declares its associated domains in `Runner.entitlements`:

```xml
<key>com.apple.developer.associated-domains</key>
<array>
  <string>applinks:doinfine-v0.web.app</string>
</array>
```

And the website serves `/.well-known/apple-app-site-association`. In 2026 it does not need a signed extension anymore, plain JSON is fine, but the content matters:

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": ["8G3Y4PY3K7.app.doinfine.mobile"],
        "components": [
          { "/": "/join/*" }
        ]
      }
    ]
  }
}
```

The app id is the Apple Team ID plus the bundle id. I had left a placeholder in there and fixed it in commit `454a49d` ("fix: set Apple app site association team ID"). That is the kind of thing that is invisible until a real user taps a real link.

### Firebase Hosting headers

Both `.well-known` files need the right content type. `firebase.json` sets `application/json` for both:

```json
"headers": [
  {
    "source": "/.well-known/assetlinks.json",
    "headers": [{ "key": "Content-Type", "value": "application/json" }]
  },
  {
    "source": "/.well-known/apple-app-site-association",
    "headers": [{ "key": "Content-Type", "value": "application/json" }]
  }
]
```

Android especially does not like an association file served as `text/plain` or `application/octet-stream`. It just silently does not verify the link.

## What happens inside the app

When the app is opened by a link, `go_router` matches the path `/join/<inviteId>`. In `router.dart` there is a redirect that runs on navigation:

```dart
if (state.matchedLocation.startsWith('/join/')) {
  pendingInviteRepository.save(state.uri.pathSegments.last);
}
return Routes.login;
```

If the user is not signed in, the invite id is saved to the `PendingInviteRepository` and the user is sent to login or signup. After authentication and onboarding, the pending invite is picked up and used to show the join screen.

That is the "survives install" part for an existing user who is just not logged in yet. For a friend who does not have the app at all, the browser gets `join.html`, which says "You're invited to Doinfine!" and sends them to the waitlist. Once they have the app, they open the link again and it goes through the join flow.

## The join page

`hosting/public/join.html` is a small static page built with the same design tokens as the landing page and the app. It has the brand mark, the invite heading, a short description of Doinfine, a "Join the waitlist" button that jumps to the landing page's waitlist form, and a note: "If you already have the app, open this link again to join."

I also added commit `8046e87` ("fix: correct join page stylesheet path") because the page was loading `../styles.css` instead of `styles.css` from the site root. Small bug. A live invite page with no styling on it.

The privacy and terms links live on the same site: `privacy.html` and `terms.html`. More on those when I get to account deletion and the stores.

## The "Item not found" wait

One thing I wrote in `PUBLISH.md` under troubleshooting: on Android, "Item not found" after tapping an invite link can happen on a first release, and it can take a few hours to clear. The checks are: the tester account is on the list, the app is in their library, and the app is available in their country. It is not always a config mistake. Sometimes it is just Play taking its time.

## What I took away

A deep link is an agreement between three things: the app's intent filter or entitlement, the website's `.well-known` file, and the key the app is actually signed with. If any one of them is wrong, the link goes to the browser and there is no error message to tell you why.

The checks that caught my mistakes were the real ones: putting the real fingerprint in `assetlinks.json` and the real Apple Team ID in the AASA file, setting the JSON content types, and testing the link on a device that installed the app from the store, not from Android Studio.

It is not glamorous work. But every invite link that opens the app instead of a web page is one more friend who actually joins the group.

Cheers!
