---
layout: post
title: "Building Doinfine: Auth Screens That Feel Finished"
date: 2026-12-31
categories: [doinfine]
tags: [flutter, firebase-auth]
excerpt: Login and signup are easy. The work is in the account states people actually get stuck in: forgotten passwords, unverified emails, changing your email, and editing your profile.
---

Login and signup are the first thing I built. Commits on the 26th and 31st of October and early November cover the first pass: Firebase auth, login screen, sign up page, onboarding with a name, create a group and create an invite.

Then it sat there for a while. On the 17th of December I came back to it and spent a whole day filling in all the account states a real user hits. The commits tell the story:

- `feat(auth): add password reset email to auth repository`
- `feat(auth): add forgot password screen and route`
- `feat(auth): add email verification to auth repository`
- `feat(auth): add verify email screen and unverified banner`
- `feat(settings): add settings screen and view model`
- `feat(auth): add change password to auth repository`
- `feat(auth): add change password screen and route`
- `feat(auth): add email change request to auth repository`
- `feat(auth): add change email screen and route`
- `feat(profile): add edit profile screen for name and photo`
- `feat(auth): improve login and sign up form experience`
- `feat(onboarding): add guidance and validation to onboarding screens`

That list is the real lesson of this post. The happy path was done in October. The polish took another day and made the app feel finished.

## Forgot password

A password reset is a method on the auth repository that sends Firebase Auth's reset email for an address. The forgot password screen takes the email, calls the repository through a Command, and shows the state of the action: loading, error or done.

Nothing fancy. But without it, a user who forgets their password has no way back in, and support email becomes the only option.

## Email verification

Firebase Auth supports email verification. The auth repository sends the verification email and exposes whether the current user's email is verified.

Then there are two pieces of UI:

1. A **verify email screen**, where a new user can see that they need to verify and request the email again.
2. An **unverified banner** in the app, so a user with an unverified email is reminded without being blocked from everything.

## Settings, change password, change email

The settings screen (with its own ViewModel) opens from the groups list menu. Commit `c75ccc4` ("feat(settings): open settings from groups list menu"). The menu and settings screens fit the usual pattern: a View, a ViewModel with commands, and repository calls behind it.

From settings you can change your password and change your email. Each has its own repository method and screen. Changing email in Firebase Auth is a two-step thing (the request goes to the new address and usually needs confirmation), so the UI has to show that a request was sent rather than pretending the email changed instantly.

## Edit profile

The profile edit screen lets you change your name and your photo. The name and photo are the only two fields a client is allowed to write to `users/{userId}` in the rules. That is not a coincidence. The profile model and the rules were designed together: name is a string up to 100 characters, photo is a URL string.

## The router bug

One fix from that day is worth remembering. Commit `f0daf46`: "fix(routing): refresh router only on sign-in state change".

The router in Doinfine uses `go_router` with a redirect. There is a `_AuthRedirectListenable` that notifies the router when auth changes. The bug was that it was refreshing on every auth change, including things like email verification updates or profile changes. Refreshing the router on those events can kick the user out of a screen or re-run redirects for no reason.

The fix: only notify when the signed-in state actually changes (signed in versus signed out). Small, but it stops a whole class of weird navigation bugs.

There is another fix in the same area that I covered in the analyzer post: reading a provider from context before an `await` instead of after. That is the kind of thing `flutter analyze` catches with `use_build_context_synchronously`.

## Onboarding guidance

The onboarding flow creates a name, a group and an invite. On the 17th I added guidance and validation to those screens. That is mostly about telling the user what will happen and why, and stopping empty or too-long input before it hits Firestore and gets rejected by the rules.

The rules are the final word, but a form that lets you type a 150 character group name and then shows a generic error is a bad form. The client-side validation should mirror the rule (1 to 100 characters) so the error is clear and local.

## The design pass

The auth screens were also the first screens to get the full "Tactile Minimal" treatment from `DESIGN.md`. The spec has a screen anatomy section for exactly these screens:

- **Log in:** "Welcome back", email and password fields, "FORGOT PASSWORD?" on the label row, primary LOG IN, OR divider, secondary CREATE ACCOUNT.
- **Create account:** "Create an account", email and password, primary CREATE ACCOUNT, secondary "Already have an account? Log In", legal text pinned to the bottom.
- **Name:** "What should your friends call you?", a single input, CONTINUE pinned to the bottom.
- **Name your group:** "Name your group", input with group icon, CREATE GROUP, text-only SKIP FOR NOW.
- **Invite:** group name as the title, QR card, link row, SHARE LINK, COPY LINK, text-only DONE, GO TO FEED.

The baseline structure for all of them: back button top-left, title block, form block, primary action pinned to the bottom above the safe area and keyboard.

The integration test opens the app on the login screen and looks for the text "Welcome back" and two text form fields, then signs in with the email and password. That is the same screen the design spec describes.

## What I learned

Auth is not done when login works. It is done when a user can forget their password, verify their email, change their email, change their password and edit their profile, and when each of those has a clear loading and error state.

The MVVM structure paid off here. Every one of these screens is a View plus a ViewModel with Commands, and the repository already knows how to talk to Firebase Auth. Adding a screen was mostly a matter of wiring, not inventing new architecture.

And the router fix taught me that auth events are not all equal. Only the sign-in state should change where you are in the app. Everything else is a detail inside the current screen.

Cheers!
