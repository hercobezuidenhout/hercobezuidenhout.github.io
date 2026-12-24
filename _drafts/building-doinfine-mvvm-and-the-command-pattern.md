---
layout: post
title: "Building Doinfine: MVVM and the Command Pattern"
date: 2026-12-28
categories: [doinfine]
tags: [flutter, architecture]
excerpt: I wrote the architecture down as hard rules before the code got messy. This is how Doinfine's MVVM layers and Command objects work.
---

I have worked in enough codebases to know what happens when nobody writes the rules down. Six months later every screen talks to the database directly and every bug is a mystery. So on the 16th of December, right in the middle of building Doinfine, I stopped and wrote two documents: `AGENTS.md` for the hard rules of the repo, and `ARCHITECTURE.md` for the actual architecture.

The architecture follows the Flutter architecture case study closely, the one based on Flutter's Compass sample app. I did not want to invent something clever. I wanted something boring that an AI coding agent could follow and that I could follow myself after a two week break.

## The layers

There are three layers.

**The UI layer** has one View and one ViewModel per feature.

**The domain** holds the shared app data types in `domain/models`. Both the data layer and the UI layer use them.

**The data layer** has repositories and services, shared across features.

The rule is that dependencies flow one way:

`View -> ViewModel -> Repository -> Service`

A View never touches a repository. A ViewModel never touches a service. The package structure is hybrid: UI is organised by feature, the data layer is organised by type. So under `lib/ui` you have `auth`, `group`, `challenge`, `profile`, and so on. Under `lib/data` you have `repositories`, `services` and `model`. Shared widgets and themes live in `lib/ui/core`. Tests mirror `lib/` under `test/`, and shared fakes live in `testing/`.

Honestly, the folder structure is the easy part. The hard part is keeping it true after a long day.

## ViewModels

A ViewModel is a plain Dart class that extends `ChangeNotifier`. It owns UI logic and UI state.

The repositories it needs are **required constructor arguments** and they are stored as **private fields**. That is deliberate. If the repository is private, a widget holding the ViewModel simply cannot reach the data layer. The compiler enforces the rule for me.

A ViewModel usually depends on several repositories. A many-to-many relationship, as the case study calls it.

State is exposed through public getters. State must be immutable, which is where `freezed` comes in for the data classes. Collections are exposed as `UnmodifiableListView` so a widget cannot sort or clear the list behind the ViewModel's back.

Only repositories change persistent state. A ViewModel calls a repository method, and if it needs to update its own view state it does that itself:

1. A repository provides new data.
2. The ViewModel updates its state.
3. The ViewModel calls `notifyListeners()`.
4. The widget rebuilds.

One small detail from the case study that I liked: call `notifyListeners()` in a `finally` block. Then the UI always updates, even when something failed.

Repository calls return a `Result<T>`, either `Ok` or `Error`. The ViewModel switches on it and logs failures. No exceptions leaking into widgets.

## Views

A View is a widget, or a group of widgets. A screen with a `Scaffold` is a View. A reusable piece like the logout button is also a View. One View has exactly one ViewModel, but a ViewModel maps to a collection of widgets, not necessarily one widget.

The only inputs a View takes are `key` and the ViewModel. So a screen starts like this:

```dart
class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key, required this.viewModel});
  final HomeViewModel viewModel;
}
```

A View has three jobs. Display ViewModel properties. Listen for changes with `ListenableBuilder`. Wire user events to ViewModel commands.

No business logic in the widget. No data access in the widget. A tap calls a command, and that is it.

## The Command pattern

This is the part I had not used before, and it is the part I now use everywhere.

The problem is timing. When a user taps a button, something asynchronous starts. Maybe it finishes before the frame rebuilds. Maybe it fails after the user navigated away. If the loading and error flags live in the widget's state, you spend your life fighting `setState` calls on unmounted widgets.

A **Command** wraps a ViewModel action and tracks its own state. `Command<T>` extends `ChangeNotifier` and exposes `running`, `completed`, `error` and the `Result<T>`. When you call `execute()`, it ignores re-entry while it is already running. It sets `running = true`, notifies, awaits the action, then sets `running = false` and notifies in a `finally`.

There are variants named by argument count: `Command0` for no arguments, `Command1<T, A>` for one argument, and so on. They live in `utils/command.dart`. The `command_it` package is an off-the-shelf alternative, but writing it myself was small and meant one less dependency.

Commands are created in the ViewModel constructor and kept as properties on the ViewModel. The initial load gets kicked off there too:

```dart
class HomeViewModel extends ChangeNotifier {
  HomeViewModel({required BookingRepository bookingRepository, required UserRepository userRepository})
      : _bookingRepository = bookingRepository,
        _userRepository = userRepository {
    load = Command0(_load)..execute();
    deleteBooking = Command1(_deleteBooking);
  }

  late Command0 load;
  late Command1<void, int> deleteBooking;
}
```

And the View listens to the command, not just the ViewModel:

```dart
ListenableBuilder(
  listenable: viewModel.load,
  builder: (context, child) {
    if (viewModel.load.running) return const Center(child: CircularProgressIndicator());
    if (viewModel.load.error) {
      return ErrorIndicator(onPressed: viewModel.load.execute);
    }
    return child!;
  },
  child: const SomeContent(),
)
```

User events just execute the command: `onDismissed: (_) => viewModel.deleteBooking.execute(id)`.

The reason this works so well is that the command lives on the ViewModel, not in the widget. It does not matter whether the action finishes before or after the widget is built. The state is always correct, so a View can render before data exists and never has to guess.

## Why I put it in hard rules

`AGENTS.md` lists four rules that always apply:

- Views take only a `key` and their ViewModel. No business logic or data access in widgets.
- ViewModels hold repositories as private fields. Views never touch the data layer.
- UI state is immutable. Only repositories change persistent state.
- ViewModel actions are exposed as `Command` objects created in the constructor.

The same file also says "NEVER ADD COMMENTS", which I am still deciding whether I regret. It keeps the code clean, at least.

I also updated `AGENTS.md` to say: before creating or modifying any screen, ViewModel, command or repository, read `ARCHITECTURE.md`. That is mostly for the agents I use to write code, but it helps me too. When I come back to the project after a break, I know where to look.

## A note on the Cloud Functions

`ARCHITECTURE.md` ends up documenting the Cloud Functions too, because they are part of the architecture even though the app never calls them directly. Server-side work lives in `functions/src/index.ts` and runs with the Admin SDK, which bypasses security rules. The app triggers them through Firestore and Auth events, not direct calls. I will cover the functions themselves later in this series.

## What I took away

MVVM with Commands is not complicated. It is about a dozen small decisions, written down and enforced by the shape of the code.

The private repository field is my favourite. It is one line of Dart, and it makes the architecture rule impossible to break by accident.

The Command is my second favourite. Loading and error states used to be scattered around my widgets. Now they belong to the action itself, and the widget just renders what the action is doing.

If I start another Flutter app, I will start with these files again.

Cheers!
