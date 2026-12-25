---
layout: post
title: "Building Doinfine: Password Reset, Email Verification and Profile Settings"
date: 2026-12-31
categories: [doinfine]
tags: [flutter, firebase-auth]
excerpt: The auth repository methods, screens and routes for password reset, email verification, change password, change email, profile edit and account settings.
---

The first login and signup commits were on 26 October 2026. On 17 December I added the rest of the account flows. The commits that day:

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

Each screen is a View and a ViewModel under `lib/ui/auth/` or `lib/ui/profile/`. Each repository method returns `Result<void>`.

## Password reset

`sendPasswordResetEmail` in `lib/data/repositories/auth/auth_repository.dart` calls `_firebaseAuth.sendPasswordResetEmail(email: email)`. If Firebase returns `user-not-found`, it still returns `Result.ok(null)`:

```dart
Future<Result<void>> sendPasswordResetEmail({required String email}) async {
  try {
    await _firebaseAuth.sendPasswordResetEmail(email: email);
    _log.info('Password reset email sent to $email');
    return Result.ok(null);
  } on firebase.FirebaseAuthException catch (e) {
    if (e.code == 'user-not-found') {
      _log.info('Password reset requested for unknown email $email');
      return Result.ok(null);
    }
    _log.warning('Password reset failed: ${e.code}');
    return Result.error(e);
  } catch (e) {
    _log.severe(e.toString());
    return Result.error(e as Exception);
  } finally {
    notifyListeners();
  }
}
```

The screen is `lib/ui/auth/forgot_password/widgets/forgot_password_screen.dart`. `ForgotPasswordViewModel` has `Command1<void, String> sendResetEmail`.

## Email verification

`sendEmailVerification` calls `user.sendEmailVerification()`. `AuthRepository` exposes:

```dart
bool get isEmailVerified => _user?.emailVerified ?? false;
```

`verify_email` has `VerifyEmailViewModel` with three commands: `resendEmail`, `checkVerified` and `logout`. `checkVerified` calls `_firebaseAuth.currentUser?.reload()`. The screen shows either the verified message, or the instructions with "resend email" and "I have verified" buttons, plus a sign out button. The route is `Routes.verifyEmail`. An unverified banner in the app comes from the same commit.

## Change password

`auth_repository.dart` reauthenticates with the current password before calling `user.updatePassword(newPassword)`:

```dart
await _reauthenticate(
  user: user,
  email: email,
  password: currentPassword,
);
await user.updatePassword(newPassword);
```

`ChangePasswordViewModel` has `Command1<void, (String, String)> changePassword`. The screen and route are in `lib/ui/auth/change_password/` and `Routes.changePassword`.

## Change email

Firebase Auth's `verifyBeforeUpdateEmail` sends a verification link to the new address. It also needs reauthentication:

```dart
await _reauthenticate(
  user: user,
  email: email,
  password: currentPassword,
);
await user.verifyBeforeUpdateEmail(newEmail);
```

`ChangeEmailViewModel` keeps the requested address in `_pendingEmail` after a successful request and exposes `hasPendingEmail`. It also has a `logout` command and a `useDifferentEmail()` method that clears the pending address. The screen is in `lib/ui/auth/change_email/`.

## Edit profile and settings

`EditProfileViewModel` takes both `AuthRepository` and `UserRepository`. The profile form writes `name` and `photoUrl`, which are the only fields the user rule allows on `users/{userId}`.

The settings screen is in `lib/ui/settings/`, opened from the groups list menu (commit `c75ccc4`). From settings you reach change password, change email, blocked users, reported posts and delete account. Routes are in `lib/routing/router.dart`.

## The router fix

Commit `f0daf46`: `fix(routing): refresh router only on sign-in state change`. `go_router` uses `refreshListenable` to re-run redirects. Before the fix, every auth change refreshed the router, including email verification and profile updates. Now a small listenable checks `isSignedIn`:

```dart
class _AuthRedirectListenable extends ChangeNotifier {
  _AuthRedirectListenable(this._authRepository)
    : _wasSignedIn = _authRepository.isSignedIn {
    _authRepository.addListener(_onAuthChanged);
  }

  final AuthRepository _authRepository;
  bool _wasSignedIn;

  void _onAuthChanged() {
    final signedIn = _authRepository.isSignedIn;
    if (signedIn == _wasSignedIn) return;
    _wasSignedIn = signedIn;
    notifyListeners();
  }
}
```

## Signup form

`lib/ui/auth/signup/widgets/signup_screen.dart` validates email and requires a password of at least 6 characters:

```dart
String? _validatePassword(String? value) {
  if ((value ?? '').length < 6) {
    return AppLocalization.of(context).passwordTooShort;
  }
  return null;
}
```

The create account button is a `PrimaryButton` inside a `ListenableBuilder` on `createAccount`. It is disabled while `command.running` or while the terms checkbox is not ticked. On success, `_onCreateAccountResult` calls `context.go(Routes.onboardingName)`.

Onboarding has three screens under `lib/ui/onboarding/`: `name`, `group` and `invite`. The name and group screens each have a form validator that stops empty input before it reaches Firestore.

## Conclusion

The account flows live in `lib/ui/auth/`, `lib/ui/profile/` and `lib/ui/settings/`, with `AuthRepository` methods for reset, verification, password change, email change and deletion. Each command shows its own loading and error state, and the router only refreshes when the signed-in state changes.

Cheers!
