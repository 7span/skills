---
name: flutter
description: "Flutter and Dart rules for 7Span app projects: one-off values stay inline, and unused futures are called directly. Use when writing or reviewing Flutter or Dart."
---

# Flutter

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
