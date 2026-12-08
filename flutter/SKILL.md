---
name: flutter
description: "Flutter and Dart rules for 7Span app projects: one-off values stay inline, unused futures are called directly, and the Dart syntax for comments, widgets, icons (iconify_flutter) and fonts (google_fonts). Use when writing or reviewing Flutter or Dart."
---

# Flutter

The reasoning and defaults behind comments, components, constants, icons and fonts are in the `core` skill (`7span-core` plugin). This skill shows how they are written in Flutter and Dart.

## One-off values

A value used once stays inline. Extract a constant only when that same value is used more than once, or the project already names it. Search for an existing constant before adding one.

UI numbers follow the same rule: padding, margin, size, radius, spacing, and blur.

| Once                                      | More than once, or already named                 |
| ----------------------------------------- | ------------------------------------------------ |
| `padding: const EdgeInsets.all(16)`       | `padding: const EdgeInsets.all(AppSpacing.page)` |
| `borderRadius: BorderRadius.circular(12)` | `borderRadius: AppRadius.card`                   |

## Unused futures

Call a future directly when nothing uses its result. `await` it when the caller uses the result. `discarded_futures` stays `ignore` in `analysis_options.yaml`.

| Situation                                                                              | Call                                              |
| -------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Result unused (`initState`, `didChangeDependencies`, `BlocProvider.create`, callbacks) | `cubit.fetchNotifications();`                     |
| Result used inside an `async` function                                                 | `final items = await cubit.fetchNotifications();` |
| Call follows construction                                                              | `Cubit()..fetchNotifications();`                  |

`unawaited(...)` is not used, including as a stand-in for `// ignore: discarded_futures`. After the last `unawaited(...)` leaves a file, remove `import 'dart:async';` when the file no longer uses `Timer`, `Completer`, `StreamSubscription`, `FutureOr`, or another symbol from that library.

## Comments

Follow the comment rules of the `core` skill. In Dart a multiline comment is a block of `//` lines, not `/* */`: Effective Dart and the Flutter lints prefer line comments. Use `///` for doc comments on public APIs.

```dart
// Orders placed before the cutoff ship the same day, otherwise they
// move to the next business day and the customer is told so in the
// confirmation email.
```

## Widgets

The component rules of the `core` skill apply to widgets. Pass the typed object instead of its fields, and keep the icon and label of an atomic widget inside it.

```dart
// Don't: flattened fields
UserTile(firstName: user.firstName, lastName: user.lastName, avatar: user.avatar)

// Do: pass the typed object
UserTile(user: user)

// Atomic widget: icon and label live inside, the screen passes only the route
AddButton(route: '/products/create')
```

## Icons

Use [`iconify_flutter`](https://pub.dev/packages/iconify_flutter) for the `mdi` outline icons from the `core` skill. Export the icons from one constants class (e.g. `lib/constants/icons.dart`) and use them through `Iconify`.

```dart
import 'package:iconify_flutter/icons/mdi.dart';

abstract final class AppIcons {
  static const work = Mdi.briefcase_variant_outline;
}

// Iconify(AppIcons.work)
```

## Fonts

Use the [`google_fonts`](https://pub.dev/packages/google_fonts) package for the default fonts of the `core` skill. It fetches the fonts from Google's servers at runtime and caches them on the device.

- Do not download font files, add them under `assets/` or declare them in `pubspec.yaml` `fonts:`.
- Set the fonts once in the app `ThemeData`, not on individual `Text` widgets.
- If the installed `google_fonts` version does not include `Google Sans Flex` or `Google Sans Code`, upgrade the package; if it still lacks them, ask which font to use instead.
