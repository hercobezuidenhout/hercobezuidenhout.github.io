---
layout: post
title: "Building Doinfine: Account Deletion and Privacy Policy"
date: 2026-12-31
categories: [doinfine]
tags: [firebase, privacy, popia]
excerpt: The delete account screen, the cleanupUserData Cloud Function that removes a user from every collection and other users' data, and the POPIA privacy policy on Firebase Hosting.
---

Account deletion needs two things: a way to delete the Auth account in the app, and a way to remove the user's data everywhere else. Commit `3f46bf6` added the delete account screen and `f082b1e` added the `cleanupUserData` function, both on 17 December.

## The app side

`lib/ui/profile/delete/` holds `DeleteAccountScreen` and `DeleteAccountViewModel`. The screen asks the user to type their email and current password. The email must match `viewModel.currentEmail`. On submit it calls `deleteAccount.execute(_password.text)`.

`lib/data/repositories/auth/auth_repository.dart`:

```dart
Future<Result<void>> deleteAccount({required String password}) async {
  final user = _firebaseAuth.currentUser;
  if (user == null) {
    return Result.error(Exception('No signed in user'));
  }
  final email = user.email;
  if (email == null) {
    return Result.error(Exception('No email for signed in user'));
  }
  try {
    await _reauthenticate(
      user: user,
      email: email,
      password: password,
    );
    await user.delete();
    _log.info('Account deleted for $email');
    return Result.ok(null);
  } on firebase.FirebaseAuthException catch (e) {
    _log.warning('Account deletion failed: ${e.code}');
    return Result.error(e);
  } catch (e) {
    _log.severe(e.toString());
    return Result.error(e as Exception);
  } finally {
    notifyListeners();
  }
}
```

`_reauthenticate` uses `EmailAuthProvider.credential(email: email, password: password)` and `reauthenticateWithCredential`. Deleting the Auth user triggers the `cleanupUserData` Auth `onDelete` function.

## The Cloud Function

`cleanupUserData` runs with a 540 second timeout and `failurePolicy: true`. It deletes:

- `users/{uid}/blocked` docs and `users/{uid}`
- Storage prefix `users/{uid}/`
- every membership from `collectionGroup("members").where("userId", "==", uid)`
- `users/{otherUid}/blocked/{uid}` for every user doc
- the uid from `reportedBy` and the matching entry from `reports` on posts the user reported
- invites where `createdBy` is the uid

For each group membership:

- If other members remain: delete posts where `issuedBy`, `metadata.issuedTo` or `metadata.paidBy` is the uid, delete their media files, and remove the uid from `metadata.approvedBy` and `metadata.witnessedBy` on the remaining posts. Then delete the membership doc.
- If the user is the last member: `deleteGroup` deletes the Storage prefix `groups/{groupId}/`, the invites, the other member docs, the posts and the group doc.

The full code and the batch size of 450 are in the Cloud Functions post. If any step fails, the function collects the errors and throws `Cleanup failed for <n> step(s): <details>` so the retry policy runs it again.

The client cannot do any of this. Rules deny deleting the user doc and invites, and only the server can write to another user's `blocked` subcollection.

## Privacy policy and terms

The pages are `hosting/public/privacy.html` and `hosting/public/terms.html`, deployed with the site. Commit `dd404ee` updated both; the privacy page says "Last updated: December 22, 2026".

The policy covers:

- Responsible party: Herco Bezuidenhout, trading as Doinfine, with an email address, a postal address and an appointed Information Officer.
- Data collected: account info, profile name, group info, content (fines, challenges, photos, videos), technical data, usage data, diagnostic data and support emails.
- What others can see: members of your groups see your name, membership and group content; anyone with an invite link or QR code can see the group name and who invited them, and may join.
- Processors: Firebase Authentication, Cloud Firestore, Cloud Storage, Firebase Hosting, Google Analytics for Firebase, Firebase Crashlytics and Firebase Performance Monitoring.
- International transfers outside South Africa, data breach notification to the Information Regulator of South Africa, and POPIA rights.
- Account deletion: in the app under account settings, or by emailing support@doinfine.app. Data is deleted within 30 days; backups and diagnostics can take longer under Google's retention periods, up to 180 days for Firebase Authentication backups.
- The service is not for children under 18.

## Signup agreement

Commit `0d0b502` (`feat: require policy agreement on signup`) added a checkbox to `lib/ui/auth/signup/widgets/signup_screen.dart`. The submit button is disabled until `_acceptedTerms` is true:

```dart
bool _acceptedTerms = false;
```

```dart
void _submit() {
  if (!_acceptedTerms) return;
  if (!_formKey.currentState!.validate()) return;
  widget.viewModel.createAccount.execute((
    _email.text.trim(),
    _password.text,
  ));
}
```

The terms and privacy links open `https://<inviteHost>/terms.html` and `/privacy.html` with `url_launcher` in `LaunchMode.externalApplication`. `AppConfig.inviteHost` is in `lib/config/app_config.dart`.

## Conclusion

Deleting an account is deleting the Auth user, which triggers `cleanupUserData` to clean every collection and other users' documents. The rules and the policy both point to the same paths, and the policy lives on the Hosting site at a public URL.

Cheers!
