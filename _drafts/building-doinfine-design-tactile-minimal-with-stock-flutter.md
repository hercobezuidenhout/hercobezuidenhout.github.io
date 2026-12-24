---
layout: post
title: "Building Doinfine: Designing Tactile Minimal with Stock Flutter"
date: 2026-12-31
categories: [doinfine]
tags: [flutter, design]
excerpt: Doinfine had to look native on Android and iOS, but also feel like Doinfine. A written design spec and a central theme kept every screen consistent.
---

There is a rule in the Doinfine repo that I care about a lot: the design must use out-of-the-box Flutter components so the app looks and feels like a native Android or iOS app. I did not want a custom rendering framework or a pile of third-party UI kits. I wanted Material and Cupertino widgets doing their normal job, with a strong theme on top.

At the same time, Doinfine needed to feel like Doinfine. Playful, a bit cheeky, bold. That balance is where `DESIGN.md` came from.

## The design spec

On the 18th of December I wrote down a full design spec called "Tactile Minimal". It has two parts: a YAML front matter with the design tokens, and prose that explains how to use them. It was written to be handed to any coding agent building either the Flutter app or the Angular web app (the website uses the same tokens).

The personality: the chunky tactile feel of Duolingo, with radical minimalism. Big rounded corners, heavy geometric type, chunky 2px outlines, one column, generous space, one primary action per screen. Electric red on a soft periwinkle canvas.

And a hard "never" list:

- **No money.** No currency symbols, amounts, balances, prices or coins. Scores and counts are plain numbers.
- **No decorative clutter.** No extra chips, tags, status pills or badge captions.
- **No blurry shadows**, glows, glass or blur layers. Depth comes only from a hard bottom bevel on buttons and the 2px borders.
- **No italics or cursive.**
- **No landlord, chore, or legal-dispute language.** This is not a housemate expense app.

That last one is a product rule as much as a design rule. Doinfine has fines, but nothing about money. If the design starts to look like Splitwise, something has gone wrong.

## The tokens

Everything lives in one place. Some of the main values:

- `primary`: `#ff4b4b`
- `primary-shadow`: `#d93838` (the bottom bevel of primary buttons, and the red for small red text on white)
- `on-primary`: `#ffffff`
- `secondary`: `#1e293b` (slate text)
- `tertiary`: `#64748b` (subtitles, labels, placeholders)
- `background`: `#f7f9fd` (soft periwinkle canvas)
- `surface`: `#ffffff` (cards, inputs)
- `stroke`: `#e2e8f0` (2px borders)
- `stroke-active`: `#cbd5e1`
- `error`: `#ba1a1a`

One thing the spec calls out: the original Material-generated palette had a different primary, `#b81120`. I ignored it. The brand red is `#ff4b4b`. That is the kind of thing that happens when you generate a theme with a tool and then actually design something.

Contrast was another careful point. White on `#ff4b4b` is about 3.3:1. The spec accepts that for the heavy 15px uppercase button label, but says do not use `on-primary` on `primary` for small or light text. For red text on white at normal size, use `primary-shadow` (about 4.6:1). And never use `primary` for error states; errors use the `error` colour plus icon and text, so they are not confused with the brand red.

## Typography

Plus Jakarta Sans everywhere. Bundled with the app, not fetched at runtime, so the first paint is right and it works offline. Four weights in `assets/fonts`: Medium 500, SemiBold 600, Bold 700, ExtraBold 800. The one exception to Plus Jakarta Sans is `code`, a system monospace used only for URLs and invite links.

The type scale in the spec is specific: `display-lg-mobile` 28/34 weight 800 for screen titles, `body-md` 14/20 for subtitles, `label-lg` 15/20 weight 800 uppercase for buttons, `tally-display` 28/32 weight 800 for scores and steppers. Numbers have no prefix or suffix symbols.

## The tactile buttons

The signature component is the primary button. It looks like a physical key: red fill, white uppercase label, height 56, radius 16, with a 4px bottom bevel in `primary-shadow`. When pressed, the button moves down 2px and the bevel shrinks from 4px to 2px, as if a key were pressed.

The implementation tip from the spec is important, because Flutter does not allow a rounded `BorderRadius` together with a border whose sides have different widths. So the bevel is rendered as a hard, un-blurred offset shadow (offset 0 x 4, blur 0, in the bevel colour), or as a stacked layer behind the button. On press, the offset becomes 2 and the button translates down 2. The default Material ripple is kept off these buttons, because the press animation is the feedback.

Secondary buttons do the same with a white fill, 2px `stroke` frame, and a bevel in `stroke-active`. Text-only buttons have no fill and no border, `label-md` uppercase in `tertiary`, with a minimum 48px touch target even though they look small.

Every tappable target is at least 48 by 48. Primary buttons and inputs are 56 tall. Back button is a 48 square.

## Shared components

The commits on the 18th of December show the order I built the design system:

- `feat: add design tokens, app theme, and Plus Jakarta Sans`
- `feat: add tactile buttons and back button`
- `feat: add app text field component`
- `feat: add card, member card, and tally stepper components`
- `feat: add theme buttons` (21 Dec)
- `feat: Add icons and splashscreen` (21 Dec)

All shared components live in `lib/ui/core`: the primary button, secondary button, text-only button, back button, text field, card, link row, QR card, tally stepper. Feature screens compose them and never restyle platform defaults locally.

The tokens map to Flutter's `ColorScheme` and `TextTheme`, and anything Material has no slot for (bevel colours and sizes, stroke widths, spacing scale, radii, `code` style) goes in a `ThemeExtension`. Feature widgets read from `Theme.of(context)` and never contain hex values.

On web the same tokens become CSS custom properties on `:root`, with the same utility mapping (button border-bottom 4px, active translateY 2px, border-bottom-width 2px).

## Layout

Single column. Screen margin 20px on mobile, 32px tablet, 48px desktop. Max content width 480px, centred on wide screens. Rhythm on 4/8px multiples: 16px between cards, inputs and stacked buttons, 32px between sections, 8px between a field label and its input.

Safe areas respected. The bottom action area sits above the home indicator and the keyboard.

## Icons and splash

On the 21st of December I added the app icons and splash screen with two Flutter packages that generate the native assets:

- `flutter_launcher_icons` 0.14.4, with `assets/icon/icon.png`, an adaptive icon with background `#EF233C`, foreground `assets/icon/foreground.png`, inset 0, and a monochrome icon
- `flutter_native_splash` 2.4.8, with colour `#EF233C`, `assets/icon/splash_logo.png`, an Android 12 variant using `splash_logo_android12.png`, fullscreen, Android and iOS on, web off

The splash background is the red `#EF233C`, which is slightly different from the design red `#ff4b4b`. That was the icon palette choice, and it is fine, but I notice it every time I open the app.

## Known deviations in the mockups

The spec has a whole section for this. The reference mockups were produced with slight inconsistencies, and the spec wins when they disagree:

- Button labels were title case in some mockups. Standardise on UPPERCASE.
- Title sizes varied. Standardise.
- Soft red glow under the LOG IN button: remove it. No glows.
- Soft shadows on inputs and cards: flat, 2px border only.
- The "SCAN TO JOIN INSTANTLY" pill: render as plain caption text, not a chip.
- Monospace for invite link is the one allowed non-Plus-Jakarta text.

There is also a pre-merge checklist in the spec: no hardcoded colours outside the theme, shared components used, no currency or chips or blurry shadows, every button 56 tall and uppercase, every input labelled with focus and error states, all tap targets 48, layout single column, small red text uses the deep red, and test with a large system font size and the keyboard open.

## What I learned

A design system is not just a theme file. It is a written agreement about what the app will never do, plus a small set of components everyone uses. The "never" list was more useful than the "do" list, because it kills bad ideas quickly.

And the native feel rule was a good constraint. Instead of fighting the platform, I themed the platform's own widgets and added tactile feedback with a bevel. It still feels like Material on Android and Cupertino-ish on iOS, but it feels like Doinfine on both.

Cheers!
