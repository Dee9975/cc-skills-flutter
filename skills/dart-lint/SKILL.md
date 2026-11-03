---
name: dart-lint
description: "Dart analyzer and linting — analysis_options.yaml structure, choosing a rule set (package:lints core/recommended, flutter_lints, very_good_analysis), enabling extra rules, strict-casts/strict-inference/strict-raw-types, treating warnings as errors in CI, excluding generated code, ignore comments (// ignore:, // ignore_for_file:) and when they're acceptable, dart fix, custom lint plugins (riverpod_lint, analyzer plugins), and formatter page width. Use when configuring analysis_options.yaml, interpreting analyzer output, deciding which lints to enable, or suppressing a warning."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.4.0"
---

**Persona:** You treat a clean `dart analyze` as non-negotiable. Rules are tuned once in `analysis_options.yaml`. Code doesn't get littered with ignores.

## Recommended analysis_options.yaml (Flutter app)

```yaml
include: package:flutter_lints/flutter.yaml   # pure Dart: package:lints/recommended.yaml

analyzer:
  language:
    strict-casts: true        # no implicit casts from dynamic
    strict-inference: true    # no inferred dynamic
    strict-raw-types: true    # no List without <T>
  errors:
    must_be_immutable: error              # @immutable classes (incl. all widgets) with non-final fields
    avoid_equals_and_hash_code_on_mutable_classes: error
    prefer_final_fields: error
    prefer_final_locals: error
    prefer_double_quotes: error
    prefer_final_in_for_each: error
    unawaited_futures: error
    missing_required_param: error
    missing_return: error
  exclude:
    - "**/*.g.dart"
    - "**/*.freezed.dart"
    - "**/*.mocks.dart"
    - "lib/l10n/generated/**"

linter:
  rules:
    omit_local_variable_types: false     # conflicts with typed mutable locals (`int count = 0;`)
    always_declare_return_types: true
    always_use_package_imports: true     # own code only through barrels (see flutter-project-layout)
    avoid_equals_and_hash_code_on_mutable_classes: true
    avoid_dynamic_calls: true
    avoid_print: true
    cancel_subscriptions: true
    close_sinks: true
    discarded_futures: true              # an ignored Future<Result> is an ignored failure
    only_throw_errors: true
    exhaustive_cases: true               # enum-like classes must be switched exhaustively
    no_default_cases: true               # no default/_ on enum switches: new values become compile errors
    prefer_const_constructors: true
    prefer_const_constructors_in_immutables: true
    prefer_const_declarations: true
    prefer_const_literals_to_create_immutables: true
    prefer_final_fields: true
    prefer_if_null_operators: true       # `x ?? y`, not `x == null ? y : x`
    prefer_final_in_for_each: true
    prefer_final_locals: true
    prefer_double_quotes: true           # always "…"; single quotes only when the string contains a double quote
    prefer_single_quotes: false          # conflicts with prefer_double_quotes; very_good_analysis enables it
    sort_child_properties_last: true
    unawaited_futures: true
    unnecessary_await_in_return: true
    use_build_context_synchronously: true
    use_super_parameters: true

formatter:
  page_width: 80
```

### Enforcing "no `var`"

The project rule is: never use `var`. Use `final`/`const`, or an explicit type when a variable really is reassigned (see `dart-code-style`). The analyzer covers most of it:

- `prefer_final_locals`, `prefer_final_in_for_each`, and `prefer_final_fields` as **errors** flag every `var` (or typed variable) that's never reassigned, so those become `final`.
- `omit_local_variable_types: false` keeps typed mutable locals legal. Disable it in any included rule set that turns it on.
- No built-in lint bans `var` on its own. `always_specify_types` bans it, but also forces types on every `final` local and closure parameter, which this style doesn't want. Close the gap with a CI check:

```bash
# fails if any Dart source declares with `var` (generated files excluded)
! grep -rnE --include='*.dart' --exclude='*.g.dart' --exclude='*.freezed.dart' \
    '(^|[^A-Za-z0-9_$.])var[[:space:]]+[A-Za-z_$(]' lib test integration_test
```

Agents writing code in this style must never emit `var`, even in tests, examples, or throwaway snippets.

### Enforcing Result over exceptions

The project rule is: failures travel as `Result<T>`, and `Result.guard` in `lib/core/result/` is the only `try`/`catch` (see `dart-error-handling`). `unawaited_futures` and `discarded_futures` stop a `Future<Result>` from being dropped. Add a CI check that rejects `catch` anywhere else:

```bash
# fails on try/catch outside lib/core/result/ (generated files excluded)
! grep -rnE --include='*.dart' --exclude='*.g.dart' --exclude='*.freezed.dart' \
    '\bcatch\b|\bon [A-Z][A-Za-z]*(Exception|Error)\b' lib | grep -v '^lib/core/result/'
```

### Enforcing async/await over Future callbacks

The project rule is: futures are consumed with `await` only (see `dart-async`). No core lint bans `.then`, so add a CI check:

```bash
# fails on Future callback chaining (generated files excluded)
! grep -rnE --include='*.dart' --exclude='*.g.dart' --exclude='*.freezed.dart' \
    '\.(then|catchError|whenComplete|onError)\(' lib test
```

`StreamSubscription.onError(...)` is caught by this pattern too. Pass `onError:` to `listen(...)` instead.

### Enforcing switch over AsyncValue.when

The project rule is: `AsyncValue` is consumed with `switch` only (see `flutter-riverpod`). No lint covers this, so add a CI check for the callback-style APIs:

```bash
# fails on AsyncValue.when-style callbacks (generated files excluded)
! grep -rnE --include='*.dart' --exclude='*.g.dart' --exclude='*.freezed.dart' \
    '\.(when|maybeWhen|whenOrNull|whenData|maybeMap|mapOrNull)\(' lib test
```

`AsyncValue.map(...)` can't be told apart from `Iterable.map(...)` by grep. Catch it in review.

### Enforcing dot shorthands

The project rule is: use `.` shorthands for enum values, static members, and named constructors wherever the type is known (see `dart-code-style`). No analyzer lint exists for this (checked against Dart 3.13), so add a CI check for the most common Flutter longhands in argument, case, and `==` positions:

```bash
# fails on longhand Flutter enums/constructors where a dot shorthand works
! grep -rnE --include='*.dart' --exclude='*.g.dart' --exclude='*.freezed.dart' \
    '(:|==|!=|case|=>)[[:space:]]*(const[[:space:]]+)?(MainAxisAlignment|CrossAxisAlignment|MainAxisSize|TextAlign|TextOverflow|FontWeight|BoxFit|Clip|Axis|Brightness|ThemeMode|EdgeInsets|BorderRadius|Alignment)\.' lib test
```

Your own enums can't be listed generically. Catch those in review. The check can't see types, so a rare map literal with a `dynamic` value (`{"align": Alignment.center}`) needs to be restructured.

### Enforcing barrel imports

The project rule is: your own code is imported only through `core/core.dart` and the feature barrels, with package imports (see `flutter-project-layout`). Enable `always_use_package_imports` to ban relative imports, and add a CI check for imports that reach past a barrel:

```bash
# fails on imports of individual files inside core/ or a feature (barrels only)
! grep -rnE --include='*.dart' --exclude='*.g.dart' --exclude='*.freezed.dart' \
    '^import "package:[a-z_]+/(core|features/[a-z_]+)/[a-z_]+/' lib test
```

### Enforcing double quotes

The project rule is: string literals always use double quotes (`"hello"`, `import "package:x/x.dart";`, `part "user.g.dart";`), never single quotes. `prefer_double_quotes` as an **error** enforces it, and `dart fix --apply` converts existing code in one pass.

- The lint's one exception is a string that itself contains a double quote: `'say "hi"'` is allowed, so you don't have to escape. That's the only place a single quote may appear.
- Interpolated expressions use double quotes too: `"${json["email"]}"`.
- Include files that set `prefer_single_quotes: true` (such as `very_good_analysis`) must be overridden with `prefer_single_quotes: false`, as above.

### Enforcing pattern matching over if/else

The project rule is: no `else`/`else if`. Use `switch`, `if case`, or guard clauses instead (see `dart-code-style`). Exhaustiveness is checked by the compiler for sealed classes, enums, and `bool`. `exhaustive_cases`, `no_default_cases`, and `prefer_if_null_operators` cover the related lints. No lint bans `else`, so add a CI check:

```bash
# fails on any else / else if in Dart sources (generated files excluded)
! grep -rnE --include='*.dart' --exclude='*.g.dart' --exclude='*.freezed.dart' \
    '\belse\b' lib test integration_test
```

### Rule sets

- **Rule sets**: `lints/core` (minimal) < `lints/recommended` < `flutter_lints` (recommended + Flutter rules) < `very_good_analysis` (strict and opinionated). For a new app, `flutter_lints` plus the extras above is a good balance. Use `very_good_analysis` if the team wants maximum strictness.
- The `strict-*` language modes catch a lot of real bugs. Enable them on new projects. On existing projects, enable them one at a time and fix what turns up.
- Disable a rule from an included set with `rule_name: false` under `linter: rules:`. That needs the map form (`rule: true/false`) used above, rather than a list.
- Check the [linter rules index](https://dart.dev/tools/linter-rules) before adding rules, since some conflict (e.g. `prefer_double_quotes` vs `prefer_single_quotes`: this project uses double quotes) or are deprecated.

## Running

```bash
dart analyze --fatal-infos          # CI: fail on infos, warnings, errors
flutter analyze                     # same analyzer, Flutter wrapper
dart fix --dry-run && dart fix --apply   # auto-fix many lints and deprecations
dart format --set-exit-if-changed . # CI formatting gate
```

## Suppressing

```dart
// ignore: avoid_dynamic_calls — JSON from untyped legacy plugin, validated below
final v = payload["value"];

// ignore_for_file: public_member_api_docs
```

- Suppress the **specific** rule, on the **specific** line, with a **reason** after the rule name.
- Use `ignore_for_file` only for generated code or for files where a rule genuinely doesn't apply.
- Never ignore `use_build_context_synchronously`, `unawaited_futures`, `must_be_immutable`, or type errors to silence the analyzer. Fix the code.
- The analyzer can't detect in-place mutation of collections (`list.add` on a `final` field). That's caught in review, and prevented structurally with unmodifiable collections (see `dart-code-style`).
- When an ignore keeps recurring in a project, have the team decide whether to disable the rule globally.

## Plugins

- `riverpod_lint` adds Riverpod-specific checks. `bloc_lint` / `bloc_tools` cover Bloc conventions.
- Dart 3.10+ supports analyzer plugins configured under a top-level `plugins:` section in `analysis_options.yaml`. Older setups used `custom_lint` via `analyzer: plugins: - custom_lint`. Follow the plugin's README for the version installed.
- `dart_code_linter` / DCM provide metrics (cyclomatic complexity, unused code/files) for larger codebases.

## Monorepos

Put a shared `analysis_options.yaml` at the root, or in an internal `lints` package, and have each package `include:` it, so every package uses the same rules.
