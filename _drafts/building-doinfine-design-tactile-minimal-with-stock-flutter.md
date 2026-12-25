---
layout: post
title: "Building Doinfine: The Tactile Minimal Design System and Theme"
date: 2026-12-31
categories: [doinfine]
tags: [flutter, design]
excerpt: The DESIGN.md spec, the DesignTokens and AppTheme Flutter code, the TactileSurface button bevel, the bundled Plus Jakarta Sans font, and the app icon and splash config.
---

The design rule in `AGENTS.md` is: "The design of Doinfine must use out-of-the-box Flutter components so that it looks and feels like a native Android or iOS app."

`DESIGN.md` holds the tokens and the rules. It was added in commit `d5fcf1b` on 18 December: `docs: add design specification`. The style is called "Tactile Minimal": red, slate, white, chunky 2px borders, one column, and a hard bottom bevel on buttons.

## Tokens

In `lib/ui/core/themes/design_tokens.dart`:

```dart
abstract final class DesignTokens {
  static const Color primary = Color(0xFFff4b4b);
  static const Color primaryShadow = Color(0xFFd93838);
  static const Color onPrimary = Color(0xFFffffff);
  static const Color secondary = Color(0xFF1e293b);
  static const Color tertiary = Color(0xFF64748b);
  static const Color background = Color(0xFFf7f9fd);
  static const Color surface = Color(0xFFffffff);
  static const Color stroke = Color(0xFFe2e8f0);
  static const Color strokeActive = Color(0xFFcbd5e1);
  static const Color disabledFill = Color(0xFFe2e8f0);
  static const Color disabledText = Color(0xFF94a3b8);
  static const Color error = Color(0xFFba1a1a);
  static const Color onError = Color(0xFFffffff);
  static const Color transparent = Color(0x00000000);
```

The sizes are in the same class: `spaceXs = 4`, `spaceSm = 8`, `spaceMd = 16`, `spaceLg = 24`, `spaceXl = 32`, `controlHeight = 56`, `backButtonSize = 48`, `minTouchTarget = 48`, `maxContentWidth = 480`, `borderWidth = 2`, `bevelRest = 4`, `bevelPressed = 2`, `iconSize = 24`, and `pressDuration = Duration(milliseconds: 90)`.

`DESIGN.md` also has a hard "never" list: no money, no decorative chips or badges, no blurry shadows or glows, no italics, and no landlord or expense language.

## Theme

`lib/ui/core/themes/app_theme.dart` maps `DesignTokens` to a `ColorScheme` and a `TextTheme`, and adds the bevel and spacing tokens as a theme extension:

```dart
return ThemeData(
  useMaterial3: true,
  brightness: colorScheme.brightness,
  colorScheme: colorScheme,
  fontFamily: DesignTokens.fontFamily,
  textTheme: textTheme,
  scaffoldBackgroundColor: scaffoldBackground,
  ...
  extensions: [tokens],
);
```

Both `AppTheme.light` and `AppTheme.dark` exist, and `main.dart` uses `themeMode: ThemeMode.system`.

The type scale is set in `_style(size, lineHeight, weight, letterSpacing, color)`, for example `displayMedium: _style(28, 34, FontWeight.w800, -0.56, textColor)`, `labelLarge: _style(15, 20, FontWeight.w800, 0.30, textColor)` and `tally` values use `displayMedium`.

## The bevel button

Flutter does not allow a rounded `BorderRadius` together with a border that has different side widths. So the bevel is a box shadow with no blur. `lib/ui/core/widgets/tactile_surface.dart`:

```dart
final faceHeight = widget.height - tokens.bevelRest;
final pressed = _pressed && widget.enabled;
final translate = pressed && !reduceMotion
    ? tokens.bevelRest - tokens.bevelPressed
    : 0.0;
```

```dart
decoration: BoxDecoration(
  color: widget.backgroundColor,
  borderRadius: BorderRadius.circular(widget.borderRadius),
  border: widget.borderColor == null
      ? null
      : Border.all(
          color: widget.borderColor!,
          width: tokens.borderWidth,
        ),
  boxShadow: [
    BoxShadow(
      color: widget.bevelColor,
      offset: Offset(
        0,
        pressed ? tokens.bevelPressed : tokens.bevelRest,
      ),
      blurRadius: 0,
      spreadRadius: 0,
    ),
  ],
),
```

On press the face translates down 2px and the shadow offset drops from 4 to 2. `MediaQuery.disableAnimationsOf(context)` turns the animation off when reduced motion is on. `HapticFeedback.lightImpact()` fires on tap. `PrimaryButton`, `SecondaryButton` and `TextOnlyButton` are in `lib/ui/core/widgets/tactile_button.dart` and wrap `TactileSurface`. Label text is uppercased in `_ButtonContent`.

## Fonts

Plus Jakarta Sans is bundled in `pubspec.yaml`, not fetched at runtime:

```yaml
flutter:
  uses-material-design: true
  fonts:
    - family: Plus Jakarta Sans
      fonts:
        - asset: assets/fonts/PlusJakartaSans-Medium.ttf
          weight: 500
        - asset: assets/fonts/PlusJakartaSans-SemiBold.ttf
          weight: 600
        - asset: assets/fonts/PlusJakartaSans-Bold.ttf
          weight: 700
        - asset: assets/fonts/PlusJakartaSans-ExtraBold.ttf
          weight: 800
```

The `code` style uses `monospace` for invite links.

## Shared widgets

`lib/ui/core/widgets/` contains the widgets built on 18 December: `app_card.dart`, `app_text_field.dart`, `back_button.dart`, `divider_label.dart`, `link_row.dart`, `member_card.dart`, `qr_card.dart`, `tactile_button.dart`, `tactile_surface.dart` and `tally_stepper.dart`. `moderation_reason_sheet.dart` came with the moderation feature.

The commits, in order:

- `80a83dd` feat: add design tokens, app theme, and Plus Jakarta Sans
- `b28650e` feat: add tactile buttons and back button
- `7a6fb82` feat: add app text field component
- `3974076` feat: add card, member card, and tally stepper components
- `aa5ab55` feat: Add theme buttons

## Icons and splash

On 21 December, commit `df69aca` (`feat: Add icons and splashscreen`). `flutter_launcher_icons.yaml`:

```yaml
flutter_launcher_icons:
  android: true
  ios: true
  image_path: "assets/icon/icon.png"
  adaptive_icon_background: "#EF233C"
  adaptive_icon_foreground: "assets/icon/foreground.png"
  adaptive_icon_foreground_inset: 0
  adaptive_icon_monochrome: "assets/icon/monochrome.png"
```

`flutter_native_splash.yaml`:

```yaml
flutter_native_splash:
  color: "#EF233C"
  image: assets/icon/splash_logo.png
  android_12:
    color: "#EF233C"
    image: assets/icon/splash_logo_android12.png
  fullscreen: true
  android: true
  ios: true
  web: false
```

The icon background colour is `#EF233C` (also in `android/res/values/ic_launcher_background.xml`), which is not the design red `#ff4b4b`.

## Conclusion

The design system is `DESIGN.md`, the tokens in `design_tokens.dart`, the theme in `app_theme.dart`, and the shared widgets in `lib/ui/core/widgets`. Screens compose those widgets and read colours from the theme.

Cheers!
