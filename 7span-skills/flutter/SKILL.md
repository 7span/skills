---
name: flutter
description: "Flutter and Dart rules for 7Span app projects: one-off values stay inline, unused futures are called directly, UI components live in app_ui, and navigation uses auto_route. Use when writing or reviewing Flutter or Dart."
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

## UI components in app_ui

Every new UI component goes into `packages/app_ui`, not into a screen file or `apps/app_core`.

- Before writing a widget, search `app_ui` for one that already does the job and reuse or extend it.
- Place it at the right atomic level (`atoms/`, `molecules/`, `organisms/`) and export it from that level's barrel file.
- Name it `App<Name>` and pass every string, image and callback in as a parameter. `app_ui` has no access to `context.t`, blocs, repositories or models.
- Screens in `apps/app_core` only compose `app_ui` components with state, translations and data. Keeping a widget private to a screen file is fine only when it holds screen state or logic.

## Navigation

Routing uses `auto_route`. Push and pop screens through it, not `Navigator`.

| Instead of                          | Use                                 |
| ----------------------------------- | ----------------------------------- |
| `Navigator.of(context).pop(result)` | `context.maybePop(result)`          |
| `Navigator.of(context).maybePop()`  | `context.maybePop()`                |
| `Navigator.of(context).push(...)`   | `context.pushRoute(const XRoute())` |

Inside a `PopScope(canPop: false)` handler, use `context.router.pop(result)`. `maybePop` asks the `PopScope` again, which calls the handler again and loops.
