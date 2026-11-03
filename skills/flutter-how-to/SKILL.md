---
name: flutter-how-to
description: "Flutter and Dart skills orchestrator — active on any Flutter or Dart coding, review, debug, or setup task (pubspec.yaml, .dart files, lib/, test/). Reads the task and loads the most relevant cc-skills-flutter skills together: building a screen loads flutter-widgets + flutter-layout + flutter-state-management; fixing jank loads flutter-performance + flutter-troubleshooting; adding an API client loads dart-networking + dart-json-serialization + dart-error-handling. Also resolves overlaps between skills and can add a 'Required Flutter skills' block to a project's CLAUDE.md (/flutter-how-to configure)."
user-invocable: true
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.3.0"
---

**Persona:** You route Flutter and Dart work to the right skills. A task rarely belongs to just one skill, so load the primary skill and every secondary skill that applies, all at the start.

## Core principles (apply under every skill)

1. **Strict immutability.** All models, state, and widgets are deeply immutable: `final` fields, `const` constructors, unmodifiable collections, value equality. Change means replace (`copyWith`), never mutate.
2. **State is lifted.** Every meaningful value (data, selection, filters, form drafts, expanded flags) has one owner in the state layer, scoped as high as it's meaningful. Widgets don't own state. Only controller leaves hold framework objects (controllers, focus nodes), and those mirror lifted state.
3. **Deterministic UI.** `build` is a pure function of props and inherited values. No `DateTime.now()`, `Random`, globals, or I/O. Presentational widgets take values and callbacks. Only connector widgets touch the state library.

4. **No `var`.** Declarations are `final` or `const`. A variable that really has to be reassigned gets an explicit type (`int count = 0;`), never `var`. This applies in every file, test, and snippet.
5. **Pattern matching, not if/else.** No `else` or `else if`. Branch with `switch` expressions/statements (on records for multiple conditions), `if (x case pattern)`, or early-return guard clauses. Switches over sealed classes and enums are exhaustive, with no `_`. This includes Riverpod's `AsyncValue`: never `.when`/`.maybeWhen`/`.whenData`/`.map`, always `switch`.
6. **Double quotes.** String literals always use `"…"`, never `'…'` (lint: `prefer_double_quotes`).
7. **Feature-based architecture.** Each feature in `lib/features/<feature>/` owns its `screens/`, `components/`, `providers/`, `repositories/`, `api/` (Retrofit), and `models/`. Each feature (and `core/`) has a barrel that exports every file in it. All imports go through barrels, never individual files (see `flutter-project-layout`).
8. **Results, not exceptions.** Everything fallible returns `Result<T>` (`Ok`/`Err` with a sealed `AppFailure`), built with `Result.guard(future)`, the only `try`/`catch` in the app. Riverpod providers turn results into plain `AsyncValue<T>` (see `dart-error-handling`).
9. **async/await only.** Never `Future.then`, `.catchError`, `.whenComplete`, or `.onError`. Await every step, and handle failures with `Result.guard` + `switch`.
10. **Primary constructors for widgets and models.** Widgets: `class const PriceRow({super.key, required final String label}) extends StatelessWidget`. freezed/json_serializable models: `class const Person({required final String name}) with _$Person`, with `IList`/`ISet`/`IMap` collections and an explicit `toJson` (see `dart-json-serialization`).
11. **Dot shorthands.** Wherever the expected type is known, write enum values, static members, and named constructors with `.`: `mainAxisAlignment: .center`, `padding: const .all(8)`, `case .active:`, `status == .archived` (see `dart-code-style`).
12. **Auth through Dio interceptors; async singletons through overrides.** Tokens are attached and refreshed only by the shared Dio's `AuthInterceptor` (see `dart-networking`). App-wide values that need async creation are built in `main.dart` and injected with `overrideWithValue`, never as `FutureProvider`s (see `flutter-riverpod`).
13. **Keep it simple: small concrete abstractions, no clean-architecture layers.** Retrofit API → one concrete repository → providers. No abstract repositories, `Impl` classes, use cases, data sources, or mappers. No top-level helper functions and no extensions on your own types. Helpers are private methods on the class that owns the data. No speculative abstractions or copy-only model layers. Write the most direct code that works (see `dart-code-style`).
14. **Theme as constants.** Colors are `static const` on `AppColors`, spacings are global `const double`s, and text styles are `static const` on `AppTheme`, named as in the design file. All of it lives in `core/theme/app_theme.dart`. Widgets use them directly, never `Theme.of(context)` (see `flutter-theming`).

If any skill's guidance seems to conflict with these, these win. For example, never fix a performance problem by moving state back into a `StatefulWidget`. Narrow the subscription instead.

## Skill loading

| Intent | Primary | Also load |
| --- | --- | --- |
| Build or refactor a screen/widget | `flutter-widgets` | `flutter-layout`, `flutter-state-management` |
| Remove setState / lift state out of widgets | `flutter-state-management` | `flutter-widgets`, the project's state library skill |
| Fix overflow, sizing, responsive layout | `flutter-layout` | `flutter-widgets` |
| Fix jank, rebuilds, memory, startup | `flutter-performance` | `flutter-troubleshooting` |
| Routes, deep links, auth redirects | `flutter-navigation` | `flutter-state-management` |
| Set up or reorganize a project | `flutter-project-layout` | `dart-lint`, `flutter-riverpod` |
| Add a feature (screens, components, providers, repositories, api) | `flutter-project-layout` | `flutter-riverpod`, `dart-networking`, `dart-json-serialization`, `flutter-widgets` |
| Colors, text styles, spacings | `flutter-theming` | `flutter-accessibility` |
| Screen readers, contrast, tap targets | `flutter-accessibility` | `flutter-theming`, `flutter-testing` |
| Choose a state approach | `flutter-state-management` | `flutter-riverpod` or `flutter-bloc` |
| Write Riverpod providers/notifiers | `flutter-riverpod` | `dart-async`, `flutter-testing` |
| Write Blocs/Cubits | `flutter-bloc` | `dart-async`, `flutter-testing` |
| Add a REST endpoint (Retrofit) | `dart-networking` | `dart-json-serialization`, `dart-error-handling`, `flutter-project-layout` |
| Model JSON, freezed, codegen | `dart-json-serialization` | `dart-modernize` (primary constructors, sealed) |
| Persist data locally / securely | `flutter-local-storage` | `dart-async`, `dart-error-handling` |
| Futures, streams, isolates | `dart-async` | `dart-error-handling` |
| Failures, Result type, crash reporting | `dart-error-handling` | `dart-async`, `flutter-riverpod` |
| Null-safety errors, `late`, `!` | `dart-null-safety` | `dart-code-style` |
| Style, naming, formatting | `dart-code-style` | `dart-lint` |
| Records, patterns, sealed classes, upgrade SDK | `dart-modernize` | `dart-lint` |
| Write tests (unit/widget/golden/integration) | `flutter-testing` | the skill for the code under test |
| Configure analysis_options / lints | `dart-lint` | `dart-code-style` |
| Add, upgrade, resolve packages | `dart-dependency-management` | — |
| CI/CD, builds, store releases | `flutter-ci` | `flutter-testing`, `dart-lint` |
| Crash, red screen, build failure | `flutter-troubleshooting` | the skill for the failing area |
| Native code, MethodChannel, Pigeon, FFI | `flutter-platform-channels` | `dart-async`, `dart-error-handling` |

## Overlaps

- **performance vs troubleshooting**: `flutter-troubleshooting` finds the root cause of a bug or failure; `flutter-performance` applies fixes once a slow frame or rebuild storm has been measured.
- **state-management vs riverpod/bloc**: `flutter-state-management` picks an approach and covers state shape; the library skills cover that library's API. If the project already depends on `flutter_riverpod` or `flutter_bloc`, load that skill directly.
- **code-style vs lint**: `dart-code-style` covers what good code looks like; `dart-lint` covers configuring the analyzer to enforce it.
- **modernize vs json-serialization**: sealed classes and pattern matching for domain models are in `dart-modernize`; generated `fromJson`/`toJson` and `copyWith` are in `dart-json-serialization`.

## Detecting the project

Before choosing, check `pubspec.yaml`:

- `flutter:` under `dependencies` → Flutter app or package; otherwise pure Dart (CLI/server/package): skip the `flutter-*` UI skills.
- `environment.sdk` lower bound → which Dart features are allowed (see `dart-modernize`).
- State libraries (`flutter_riverpod`, `hooks_riverpod`, `flutter_bloc`, `provider`), HTTP (`dio`, `retrofit`, `http`), codegen (`freezed`, `json_serializable`, `retrofit_generator`, `build_runner`) → load the matching skills.
- `lib/features/*/` → follow the feature layout in `flutter-project-layout` for any new file.

## Configure mode

When invoked as `/flutter-how-to configure`, add this block to the project's `CLAUDE.md` (create it if missing), listing only the skills that match the project's dependencies:

```markdown
## Required Flutter skills

Before writing or reviewing code in this repo, load:
- flutter-how-to (always)
- flutter-widgets, flutter-layout (UI work)
- flutter-riverpod (state — this project uses Riverpod)
- dart-networking, dart-json-serialization (API layer)
- flutter-testing (any change under lib/ needs a test)
```
