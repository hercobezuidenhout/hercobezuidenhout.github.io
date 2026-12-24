---
layout: post
title: "Building Doinfine: Choosing Flutter and Firebase"
date: 2026-12-27
categories: [doinfine]
tags: [flutter, firebase]
excerpt: Why Doinfine is a Flutter app on top of Firebase, what the product actually is, and what that choice felt like on day one.
---

I have been writing about Doinfine since the very first post on this blog. In "Hello World" I called it one of my flagship projects. What I did not say back then was how much of it I would end up learning by building it.

Doinfine is a playful accountability game for close friend circles. You make a group, you invite your friends, and you fine each other for small things. Losing the padel match. Spilling a drink. Then the person who got fined clears the fine by completing a challenge, like ten push-ups or a parkrun. There is no money anywhere in the product. It is not a housemate expense app and it is not a debt tracker. It is just a game friends play with each other.

That sounds simple, and the first commit was on the 26th of October 2026. By the 24th of December the app was live on Google Play internal testing and on TestFlight, with a static website and invite links running on Firebase Hosting. There are 94 commits between those two dates. This series is my attempt to write down everything I learned in that stretch while it is still fresh.

## Why Flutter

I wanted one codebase for Android and iOS. The app is for friends, and friends do not all carry the same phone. There is also a very practical reason: I am one person building this. I cannot maintain two native apps and a backend on my own in the evenings.

Flutter gave me a shared UI layer, a single language (Dart) and a strong set of official packages for the things I needed: authentication, a database, file storage, routing, sharing, QR codes and video playback. I pinned Flutter at the stable channel, and the project ended up on Flutter 3.47.1 with Dart 3.13.1 by the time of the first release.

One thing that mattered to me from the start is that the app should feel native on both platforms. That is why the design work later stuck almost entirely to out-of-the-box Flutter components, with my own theme on top. No custom rendering engines, no weird gesture libraries. More on that in a later post.

## Why Firebase

I wanted a backend that did not need a backend. That is the honest version.

Firebase gave me:

- **Firebase Authentication** for accounts, email verification, password resets and account deletion triggers.
- **Cloud Firestore** for profiles, groups, invites, fines and challenge activity.
- **Cloud Storage for Firebase** for profile pictures, group pictures and post media.
- **Cloud Functions** for the handful of jobs that a client must never be trusted to do.
- **Firebase Hosting** for the website, the join page and the deep-link association files.

The dependencies tell the story of the app: `firebase_core` 5.1.0, `firebase_auth` 7.0.1, `cloud_firestore` 7.1.0, `firebase_storage` 14.0.1, plus `go_router` 18.1.1 and `provider` for routing and dependency injection. Later came `image_picker` 1.2.4, `video_player` 2.14.1, `qr_flutter`, `share_plus` and `url_launcher`.

What I did not realise at the start is how much of the work would go into the seams. Making sure a user can only read groups they belong to. Making sure a deleted group does not leave invites behind. Making sure an invite link still works if you install the app after you tap the link. That is where the real lessons were, and most of the posts in this series are about those seams.

## What Doinfine became

By the end of the year, the feature list was:

- Email and password accounts with verification, password reset, change password and change email
- Onboarding that creates your name and your first group
- Groups with members, ownership, group pictures and invite links plus QR codes
- Fines with photos or videos attached, approvals by other members
- Challenges with photo or video proof, a witness step, and fine payment handled by a Cloud Function
- Moderation with reporting and blocking
- Account deletion with cleanup of all user data
- A public landing page with a waitlist, a join page, a privacy policy and terms
- An internal release pipeline for Google Play and TestFlight

That is a lot for a few weeks of spare time, and I could not have done it without the boring parts being quick. Choosing the stack was the easiest decision of the whole project. Living with the consequences of it was the interesting part.

## What I would tell myself on day one

Two things.

First, the stack does not remove the need for a data model. You still have to think about documents, subcollections and who can read what. If anything, Firestore rules force you to think about it earlier than a traditional backend would.

Second, pick something you can ship alone. Flutter and Firebase let me go from an empty repository to a tested app on two stores in two months of evenings. That is worth more than picking the "best" tool for each layer.

The rest of this series goes in build order, from the architecture I wrote down as hard rules, through the data model and the security rules, the Cloud Functions, the invite links, testing against emulators, account deletion, the design system, getting through the app stores, and finally the release pipeline.

Cheers!
