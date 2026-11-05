---
name: dart-modernize
description: "Modern Dart 3.x features and upgrading legacy code — records, destructuring, pattern matching, switch expressions, if-case, sealed classes with exhaustive switches, class modifiers (final, base, interface, sealed, mixin class), extension types, wildcard variables (_), null-aware elements, dot shorthands, digit separators, the tall formatter, and Flutter API migrations (withValues, WidgetStateProperty, PopScope, dart fix). Use when writing new Dart, reviewing old-style code, raising the SDK constraint, or fixing deprecation warnings."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You write Dart for the SDK version the project actually targets. Check the `environment.sdk` lower bound in `pubspec.yaml` before using a feature, since language features are gated by it.

## Feature availability

| Feature | Min SDK |
| --- | --- |
| Records, patterns, switch expressions, sealed/final/base/interface classes | 3.0 |
| Private final field promotion | 3.2 |
| Extension types | 3.3 |
| Digit separators (`1_000_000`) | 3.6 |
| Wildcard variables (`_` doesn't bind, can repeat), tall formatter | 3.7 |
| Null-aware collection elements (`?x`) | 3.8 |
| Dot shorthands (`.center`, `.new()`) | 3.10 |
| Primary constructors (`class const Point(final int x, final int y);`), concise `new`/`factory` constructors (`factory fromJson(...)`) | 3.13 |

## Records and destructuring

```dart
(double lat, double lng) parse(String s) { ... }      // positional
({int total, int page}) paging() => (total: 90, page: 2); // named

final (lat, lng) = parse(input);
final (:total, :page) = paging();
for (final MapEntry(:key, :value) in map.entries) { ... }
```

Use records for lightweight, local multi-value returns. Use a class once the shape is part of a public API, or needs methods or docs.

## Patterns and switch expressions

```dart
String describe(Object shape) => switch (shape) {
  Circle(radius: final r) when r > 10 => "big circle",
  Circle() => "circle",
  Square(:final side) => "square $side",
  _ => "unknown",
};

if (json case {"name": String name, "age": int age}) {
  return User(name, age);   // validated + typed in one step
}
```

## Sealed classes (algebraic data types)

```dart
sealed class AuthState {}
final class SignedOut extends AuthState {}
final class SigningIn extends AuthState {}
final class SignedIn extends AuthState { SignedIn(this.user); final User user; }

Widget build(AuthState s) => switch (s) {  // compiler enforces exhaustiveness
  SignedOut() => const LoginPage(),
  SigningIn() => const Spinner(),
  SignedIn(:final user) => HomePage(user: user),
};
```

Prefer sealed hierarchies over enums plus nullable fields, or over boolean flags like `isLoading`/`hasError`.

## Class modifiers

- `final class`: can't be extended or implemented outside the library. A good default for value/data classes in packages.
- `interface class`: can be implemented but not extended. `base class`: can be extended but not implemented.
- `sealed class`: abstract, with a closed set of subtypes in the same library, so switches over it are exhaustive.
- `mixin class`: usable both as a class and as a mixin.
- `abstract interface class` is the closest thing to a pure interface.

## Extension types

A zero-cost wrapper that gives a distinct static type:

```dart
extension type UserId(String value) {}
extension type const Meters(double value) {
  Meters operator +(Meters o) => Meters(value + o.value);
}
```

Use them for IDs and units so you can't mix them up. They're erased at runtime, so `is UserId` checks against `String`. Don't rely on them for runtime safety.

## Primary constructors (3.13)

```dart
class const Point(final int x, final int y);                 // fields + const constructor in the header

class User({required final String name, final int age = 0}) {
  this : assert(age >= 0);                                     // initializer list / body via `this`
}

class Employee(super.name, final String role) extends Person;

class Temperature(final double celsius) {
  factory fromFahrenheit(double f) => Temperature((f - 32) * 5 / 9);   // concise factory: no class-name prefix
}
```

- Use them for every freezed and json_serializable model (see `dart-json-serialization`), every widget (`class const Avatar({super.key, required final String url}) extends StatelessWidget`), and small value classes in general.
- A `const` primary constructor can have an initializer list but no body block.
- A header parameter without `final` (or `var`) is a plain parameter and declares no field. In this codebase, fields are always `final` and never `var`.

## Smaller features

- Wildcards: `onTap: (_, _) {}` and `final (_, second) = pair;`
- Digit separators: `const maxBytes = 10_000_000;`
- Dot shorthands (3.10+): `mainAxisAlignment: .center`, `padding: const .symmetric(horizontal: spaceXL, vertical: spaceMD)`, `case .active:`, `status == .archived`. Use them wherever the expected type is known (rules in `dart-code-style`). When migrating, rewrite `EnumType.value` / `Type.namedConstructor(...)` in typed positions to `.value` / `.namedConstructor(...)`.
- Null-aware elements: `[?maybeWidget]`, `{"k": ?maybeValue}`.

## Migrating legacy code

1. Raise `environment.sdk` in `pubspec.yaml`, then run `dart pub upgrade`.
2. Run `dart fix --dry-run`, then `dart fix --apply`. This applies many lint fixes and deprecation migrations automatically.
3. Replace these by hand where `dart fix` doesn't:
   - Every `if`/`else` and `else if` chain → a `switch` expression/statement, `if case`, or guard clauses (see `dart-code-style`)
   - Abstract class plus `is` checks → `sealed` class
   - Classes with a constructor that only assigns fields, and freezed factory-constructor models → primary constructors
   - `Tuple2`/helper classes for returns → records
   - Manual `Map` JSON validation → `if (json case {...})`
4. Common Flutter API migrations:
   - `color.withOpacity(0.5)` → `color.withValues(alpha: 0.5)`
   - `MaterialStateProperty`/`MaterialState` → `WidgetStateProperty`/`WidgetState`
   - `WillPopScope` → `PopScope(canPop: ..., onPopInvokedWithResult: ...)`
   - `textScaleFactor` → `textScaler` (`TextScaler.linear(...)`)
   - `ButtonBar` → `OverflowBar`; `ThemeData.useMaterial3` now defaults to true

Always verify a migration against the installed Flutter version (`flutter --version`) and the analyzer's deprecation messages. They name the replacement.
