---
layout: post
title: "Building Doinfine: Analyzer Fixes, Tests and Commit Style"
date: 2026-12-31
categories: [doinfine]
tags: [flutter, ci, git]
excerpt: The router change from commit 00e7df7, the placeholder test that replaced widget_test.dart, the checks in the CI test job, and the commit conventions in AGENTS.md.
---

Commit `00e7df7` on 24 December: `fix: Flutter analyze and test`. It touched three files: `lib/routing/router.dart`, deleted `test/widget_test.dart`, and added `test/placeholder_test.dart`.

## The analyzer fix in the router

In `_redirect` in `lib/routing/router.dart`, the invite save used `context.read<PendingInviteRepository>()` after an `await`:

```dart
if (state.matchedLocation.startsWith('/join/')) {
  context.read<PendingInviteRepository>().save(state.uri.pathSegments.last);
}
```

The function is async. After an `await`, the Flutter lints flag `context` use with `use_build_context_synchronously`. The fix reads the repository before the await:

```dart
Future<String?> _redirect(BuildContext context, GoRouterState state) async {
  final pendingInviteRepository = context.read<PendingInviteRepository>();
  final loggedIn = await context.read<AuthRepository>().isAuthenticated;
  ...
  if (state.matchedLocation.startsWith('/join/')) {
    pendingInviteRepository.save(state.uri.pathSegments.last);
  }
  return Routes.login;
}
```

## The test fix

`test/widget_test.dart` was the 30-line counter test from the Flutter template. It tested a counter that is not in the app. It was deleted and replaced by `test/placeholder_test.dart`:

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('placeholder', () {});
}
```

That is what `flutter test` runs. The real test coverage is elsewhere:

- 18 rules tests in `test/rules`, run with `firebase emulators:exec` and Node's test runner.
- One integration test, `integration_test/challenge_flow_test.dart`, run with `flutter test integration_test/challenge_flow_test.dart -d <device-id>` inside the emulator suite.

## The CI checks

In `.github/workflows/release.yml`, the `test` job runs on every pull request and on pushes to `main`:

```yaml
- run: flutter pub get
- run: flutter analyze
- run: flutter test
```

The `android` and `ios` jobs both have `needs: test`, so a failing analyzer or test stops a release.

To run the same checks locally:

```sh
flutter pub get
flutter analyze
flutter test
```

## Commit conventions

`AGENTS.md` sets the git rules:

- Use conventional commits, e.g. feat, fix, chore, docs, test.
- Do not add co-author to commit messages.
- Commits must be small and represent a single unit of work.
- Never push upstream.

Examples from the history:

```
ci: add platform inputs and use runner Ruby for self-hosted iOS job
chore: run iOS release job on self-hosted macOS runner
fix: set in_house false for App Store Connect API key in beta lane
feat: add iOS TestFlight release job to workflow
fix: Flutter analyze and test
feat(security): restrict Firestore and Storage to group members
test(rules): add emulator tests for Firestore and Storage rules
fix(routing): refresh router only on sign-in state change
```

Some commits have a scope in brackets, such as `feat(auth):` or `fix(routing):`. The history has 94 commits from 26 October to 24 December. The last ten on `main` at the time of writing:

```
0a1aeb3 ci: add platform inputs and use runner Ruby for self-hosted iOS job
8df86e5 chore: run iOS release job on self-hosted macOS runner
9325938 fix: set in_house false for App Store Connect API key in beta lane
2f3ef86 feat: add iOS TestFlight release job to workflow
99a2020 feat: add fastlane match and TestFlight beta lane for iOS
916483e feat: Update version number back to 1.0.0
00e7df7 fix: Flutter analyze and test
2318147 feat: Add fastlane for android
39e09a7 feat: update build for CI/CD
eec72cc docs: Add publish doc
```

`git log --oneline` is how I check when something changed, and one small commit is usually easy to revert or cherry-pick on its own.

## Conclusion

The analyzer fix moved one context read above an await, the template test was replaced with a placeholder so `flutter test` passes, and CI runs `flutter analyze` and `flutter test` before either release job. Small conventional commits keep the history readable.

Cheers!
