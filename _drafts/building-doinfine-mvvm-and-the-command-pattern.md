---
layout: post
title: "Building Doinfine: MVVM and the Command Pattern"
date: 2026-12-28
categories: [doinfine]
tags: [flutter, architecture]
excerpt: How Doinfine organises the app into View, ViewModel and repository layers, and how the Command class in lib/utils/command.dart tracks loading and error state.
---

On 16 December 2026 I added two files to the repo: `AGENTS.md` with the hard rules, and `ARCHITECTURE.md` with the architecture. The architecture follows the Flutter architecture case study based on the Compass sample app.

The point was to have one written rule set for me and for any coding agent working on the repo.

## The layers

There are three layers:

- **UI layer**: one View and one ViewModel per feature, under `lib/ui/<feature>/`.
- **Domain**: shared data types in `lib/domain/models/`.
- **Data layer**: repositories and services in `lib/data/`.

Dependencies flow one way:

```
View -> ViewModel -> Repository -> Service
```

A View never touches a repository. A ViewModel never touches a service.

The folder structure is hybrid. UI is by feature and data is by type:

```
lib/
  ui/
    core/            # shared widgets and themes
    <feature>/
      view_models/<feature>_viewmodel.dart
      widgets/<feature>_screen.dart
  domain/models/
  data/
    repositories/
    services/
  config/
  utils/             # command.dart, result.dart
  routing/
test/
testing/
```

The hard rules from `AGENTS.md`:

- Views take only a `key` and their ViewModel. No business logic or data access in widgets.
- ViewModels hold repositories as private fields. Views never touch the data layer.
- UI state is immutable. Only repositories change persistent state.
- ViewModel actions are exposed as `Command` objects created in the constructor.

## ViewModels

A ViewModel extends `ChangeNotifier`. Repositories are required constructor arguments and are stored in private fields. Here is the real `lib/ui/auth/login/view_models/login_viewmodel.dart`:

```dart
class LoginViewModel {
  LoginViewModel({required AuthRepository authRepository})
    : _authRepository = authRepository {
    login = Command1<void, (String email, String password)>(_login);
  }

  final AuthRepository _authRepository;
  final _log = Logger('LoginViewModel');

  late Command1 login;

  String? get errorMessage {
    final result = login.result;
    if (result is Error<void>) {
      return loginErrorMessage(result.error);
    }
    return null;
  }

  Future<Result<void>> _login((String, String) credentials) async {
    final (email, password) = credentials;
    final result = await _authRepository.login(
      email: email,
      password: password,
    );
    if (result is Error<void>) {
      _log.warning('Login failed! ${result.error}');
    }
    return result;
  }
}
```

Repository calls return `Result<T>`, either `Ok` or `Error`. The ViewModel switches on the result and logs failures. `notifyListeners()` is called in a `finally` block inside the command, so the UI updates even when a call fails.

## Views

A View is a widget with `key` and its ViewModel as the only constructor inputs. For example `lib/ui/auth/login/widgets/login_screen.dart`:

```dart
class LoginScreen extends StatefulWidget {
  const LoginScreen({super.key, required this.viewModel});

  final LoginViewModel viewModel;
}
```

A View displays ViewModel properties, listens with `ListenableBuilder` and calls commands on user events. From `lib/ui/profile/delete/widgets/delete_account_screen.dart`:

```dart
ListenableBuilder(
  listenable: widget.viewModel,
  builder: (context, _) {
    final command = widget.viewModel.deleteAccount;
    final errorMessage = widget.viewModel.errorMessage;
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: [
        PrimaryButton(
          label: localization.deleteAccount,
          isLoading: command.running,
          onPressed: command.running ? null : _submit,
        ),
        if (errorMessage != null) ...[
          const SizedBox(height: Dimens.paddingVertical),
          Text(
            errorMessage,
            textAlign: TextAlign.center,
            style: TextStyle(color: colorScheme.error),
          ),
        ],
      ],
    );
  },
)
```

## Commands

`lib/utils/command.dart` has an abstract `Command<T>` extending `ChangeNotifier`, plus `Command0` and `Command1<T, A>`. The state is `running`, `error`, `completed` and `result`. `_execute` ignores re-entry while running and notifies in a `finally`:

```dart
Future<void> _execute(CommandAction0<T> action) async {
  if (_running) return;

  _running = true;
  _result = null;
  notifyListeners();

  try {
    _result = await action();
  } finally {
    _running = false;
    notifyListeners();
  }
}
```

The action must return a `Result`. `Command0` takes no arguments, `Command1` takes one. Because the command lives on the ViewModel, the widget can rebuild or leave the tree without losing the action state.

## Wiring in dependencies

`lib/config/dependencies.dart` registers the Firebase instances, `AuthRepository` as a `ChangeNotifierProvider`, and the repository implementations as `Provider`s:

```dart
Provider(create: (context) => FirebaseAuth.instance),
Provider(create: (context) => FirebaseFirestore.instance),
Provider(create: (context) => FirebaseStorage.instance),
ChangeNotifierProvider(
  create: (context) => AuthRepository(firebaseAuth: context.read()),
),
Provider(
  create: (context) =>
      PostRepositoryFirebase(
            firestore: context.read(),
            storage: context.read(),
          )
          as PostRepository,
),
```

## Conclusion

MVVM here is four rules in `AGENTS.md`, a one-way dependency chain, and `Command` objects that own loading, error and completed state. New screens follow the same pattern: a View, a ViewModel with commands, and a repository behind it.

Cheers!
