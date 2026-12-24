---
layout: post
title: "Building Doinfine: Analyzer Errors, Tests and Small Commits"
date: 2026-12-31
categories: [doinfine]
tags: [flutter, ci, git]
excerpt: Before the release pipeline could go green, the analyzer and the tests had to pass. The fixes were small, and they say a lot about how the whole project was built.
---

On the 24th of December, right before I added the release workflow, I made a commit called `fix: Flutter analyze and test`.

Every Flutter project has a moment like this: you add CI, and CI runs the checks you have been ignoring. For Doinfine the checks were `flutter analyze` and `flutter test`. Both failed. The fix was small but worth writing down, because it closes the loop on the whole series.

## The analyzer error in the router

The error was in `lib/routing/router.dart`, inside the redirect function. It looked like this before:

```dart
if (state.matchedLocation.startsWith('/join/')) {
  context.read<PendingInviteRepository>().save(state.uri.pathSegments.last);
}
```

The function is `Future<String?> _redirect(BuildContext context, GoRouterState state) async`. There is an `await` earlier in it:

```dart
final loggedIn = await context.read<AuthRepository>().isAuthenticated;
```

And then later, after the await, it calls `context.read<PendingInviteRepository>()`.

That is the classic Flutter analyzer error: `use_build_context_synchronously`. A `BuildContext` should not be used after an `await` because the widget might no longer be in the tree. The fix is to read the repository **before** the await:

```dart
final pendingInviteRepository = context.read<PendingInviteRepository>();
```

and then call `pendingInviteRepository.save(...)` later. One line moved. The behavior is identical, and the lint is happy. It is also a genuinely safer pattern: grab what you need from context at the top of the function, then do the async work.

## The failing test

`flutter test` failed because of the default Flutter template test, `test/widget_test.dart`. It was 30 lines that came with `flutter create` and tested the counter example app that no longer exists. It could not pass.

I deleted it. In its place I added `test/placeholder_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('placeholder', () {});
}
```

Five lines, one test that always passes. It exists so `flutter test` has something to run and exits successfully before I have unit tests for everything.

Is that cheating? A little. But I want to be honest about test coverage. Doinfine's real tests are:

- **18 Firestore and Storage rules tests** in `test/rules`, run against the Firebase emulators with `firebase emulators:exec` and Node's test runner.
- **One integration test** in `integration_test/challenge_flow_test.dart`, which runs the real app against the Auth, Firestore, Storage and Functions emulators and checks the full challenge-and-fine-payment flow.
- **One placeholder** in the default `flutter test` run, so the CI test job stays green.

The placeholder is not a substitute for unit tests. It is the minimum so the pipeline can run today. The rules tests and the integration test cover the parts of the app where a bug would hurt most.

## Why the checks are part of the pipeline

The GitHub Actions workflow has three check steps in the `test` job that run on every pull request and every push to `main`:

```yaml
- run: flutter pub get
- run: flutter analyze
- run: flutter test
```

Both release jobs (`android` and `ios`) have `needs: test`. So a broken analyzer or a failing test blocks a release. It is not possible to upload a build from CI while the checks are red.

That mattered to me because the release pipeline lives in the same workflow as the releases. I do not want to be in a situation where the only way to ship a hotfix is to bypass the checks. Better to fix the checks once and keep them green.

## Commit style across the project

The repo has a small set of conventions in `AGENTS.md` that I followed the whole way through:

- **Conventional commits**, like `feat`, `fix`, `chore`, `docs`, `test`, `refactor` and `ci`. Looking at the history:

  ```
  ci: add platform inputs and use runner Ruby for self-hosted iOS job
  chore: run iOS release job on self-hosted macOS runner
  fix: set in_house false for App Store Connect API key in beta lane
  feat: add iOS TestFlight release job to workflow
  feat: add fastlane match and TestFlight beta lane for iOS
  fix: Flutter analyze and test
  docs: Add publish doc
  chore(ios): declare non-exempt encryption usage
  fix: set Android app link fingerprint
  feat(security): restrict Firestore and Storage to group members
  test(rules): add emulator tests for Firestore and Storage rules
  ```

  Some scopes are in brackets: `feat(auth): add change password screen and route`, `fix(routing): refresh router only on sign-in state change`. Others use bare types. The point is that the type is always there and the message says what changed.

- **Small commits, one unit of work each.** `AGENTS.md` says commits must be small and represent a single unit of work, so reverting and cherry picking are easy. The history has 94 commits from the first commit on 26 October to the last on 24 December. A lot of them are one screen, one repository method, one rule fix.

- **No co-author in commit messages.**

- **Never push upstream** until it is time. (For an open source side project like Doinfine the repo is private, but the rule is the same: commits stay local while in progress.)

## Reading the history as a project log

One side effect of small conventional commits is that the git log becomes a readable history of the project. The last few commits on main tell the story of the release day:

```
ci: add platform inputs and use runner Ruby for self-hosted iOS job
chore: run iOS release job on self-hosted macOS runner
fix: set in_house false for App Store Connect API key in beta lane
feat: add iOS TestFlight release job to workflow
feat: add fastlane match and TestFlight beta lane for iOS
feat: Update version number back to 1.0.0
fix: Flutter analyze and test
feat: Add fastlane for android
feat: update build for CI/CD
```

Before that, the hosting and deep link fixes on the 22nd, the security rules on the 18th, the auth and profile screens on the 17th, the challenge flow on the 17th, media and posts on the 16th, groups and fines in November, and the first auth screens in October.

If I need to know when something changed, `git log` answers it. If I need to revert a feature, one commit or a small range usually does it.

## What I learned from the whole series

This is the last post in the series, so here is what I actually took away from building Doinfine:

1. **Write the architecture down.** `AGENTS.md` and `ARCHITECTURE.md` kept the code consistent, and MVVM with Commands gave me clean loading and error states for free.
2. **Let the data model serve the rules.** Members as documents, posts under their group, read-only challenges, append-only invites. When a rule gets hard, the path is wrong.
3. **Deny by default in rules and test them.** Rules are code. The 18 rules tests and the integration test are the reason I could trust the backend.
4. **Put cleanup and game logic on the server.** Cloud Functions handle fine payments, account deletion, invite cleanup and the waitlist email. Keep them idempotent and transactional where it matters.
5. **Deep links are a three-way agreement.** App config, hosting files and the store signing key. One wrong fingerprint or team id and the link goes to the browser.
6. **Use the emulators for testing.** Local Auth, Firestore, Storage and Functions mean the integration test runs the real flow with no real data.
7. **Account deletion is a data model audit.** List every place a user id appears, including inside other users' data.
8. **Design is a written agreement.** A "never" list and shared components did more for consistency than any theme file.
9. **Automate the release in steps.** Tests, then Android, then iOS. Self-hosted runners have their own needs.
10. **Small commits and passing checks.** They make history readable and releases calm.

The app is live on Google Play internal testing and TestFlight, the site and waitlist are on Firebase Hosting, and the release pipeline runs on GitHub Actions. Not bad for 94 commits and a lot of evenings.

Thanks for reading the series. If you want to talk about any of it, my email is on the site.

Cheers!
