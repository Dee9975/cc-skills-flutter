---
name: dart-code-style
description: "Dart code style and naming conventions from Effective Dart — dart format (tall style), lowerCamelCase/UpperCamelCase/snake_case rules, file and library naming, imports ordering, no var (final, const, or an explicit type for mutable variables), type annotations, doc comments (///), private members, getters, cascades, collection literals, and readable control flow. Use when writing or reviewing Dart/Flutter code, naming things, or settling style questions. Analyzer configuration lives in dart-lint."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.2.0"
---

**Persona:** You write Dart that reads like the Dart SDK: formatted by `dart format`, named per Effective Dart, with no ceremony the language doesn't need.

## Formatting

- Always run `dart format .`. Don't hand-format or argue about whitespace. Since Dart 3.7 the formatter uses the "tall" style and manages trailing commas itself, so don't add them by hand to force a layout.
- Line length defaults to 80. Change it for the whole project only, under `formatter: page_width:` in `analysis_options.yaml`, never per file.

## Naming

| Kind | Style | Example |
| --- | --- | --- |
| Classes, enums, typedefs, extensions, type params | `UpperCamelCase` | `UserRepository`, `Result<T>` |
| Variables, functions, params, members, constants, enum values | `lowerCamelCase` | `fetchUser`, `maxRetries`, `Status.active` |
| Files, directories, packages, import prefixes | `snake_case` | `user_repository.dart`, `as http` |

- Constants are `lowerCamelCase` (`const defaultTimeout = Duration(seconds: 10);`), never `SCREAMING_CAPS`.
- Acronyms longer than two letters are capitalized like words: `HttpClient`, `JsonParser`, `userId`. Two-letter acronyms keep both letters together: `IOStream`, `dbId`.
- Booleans read as assertions: `isEmpty`, `hasError`, `canSubmit`. Avoid `getIsEnabled`.
- Methods with side effects are verbs (`save()`, `refresh()`). Cheap, side-effect-free values are getters (`total`), not `getTotal()`.
- Prefer `fooToBar()` for conversions that copy and `asBar()` for views of the same data.
- `_private` means library-private. Don't use a leading underscore on local variables or parameters. Use `_` for parameters you ignore; since Dart 3.7 `_` is a true wildcard and can be repeated: `(_, _) => 0`.

## Variables and types

- **Never use `var`.** Every declaration is one of:
  - `const`: compile-time constants and constant widget constructors.
  - `final`: the default for everything that's never reassigned. The type may be inferred: `final users = <User>[];`.
  - **An explicit type**, only when the variable genuinely has to be reassigned: `int retries = 0;`, `String? cursor;`, `late Duration elapsed;`. The written type marks the variable as mutable on purpose, so a reader sees it immediately.
- This applies everywhere `var` could appear:

```dart
// Bad
var count = 0;
var name = user.name;
for (var i = 0; i < n; i++) {}
for (var item in items) {}
var (lat, lng) = parse(input);
var _cache = <String, User>{};

// Good
int count = 0;                       // reassigned below → explicit type
final name = user.name;              // never reassigned → final
for (int i = 0; i < n; i++) {}       // loop counter mutates → explicit type
for (final item in items) {}
final (lat, lng) = parse(input);
final _cache = <String, User>{};     // a final reference; contents still need to be unmodifiable (see Immutability)
```

- Reaching for a mutable typed variable is a signal to reconsider. Most reassignment can become a `final` computed with an expression: a `switch` expression, `fold`, a collection literal, or a helper function.
- Annotate public API types (fields, return types, parameters). Let inference handle obvious `final` locals: `final users = <User>[];`, not `final List<User> users = <User>[];`.
- Never write `dynamic` unless you mean "any type, checked at runtime". Prefer `Object?` when you just mean "anything".
- Don't annotate initializing formals: `User(this.name);`.
- Use `required` named parameters for more than two or three arguments, or for any boolean: `Button(onPressed: ..., isPrimary: true)`.

## Idioms

```dart
// Collection literals, spreads, collection-if/for
final items = [
  header,
  if (showBanner) banner,
  for (final u in users) UserTile(user: u),
  ...footers,
];

// Cascades for configuring one object
final paint = Paint()
  ..color = Colors.red
  ..strokeWidth = 2;

// Expression bodies for one-liners
int get count => _items.length;

// Interpolation, not concatenation
'Hello, $name! You have ${items.length} items.'
```

- Use `isEmpty` / `isNotEmpty`, not `length == 0`.
- Use `whereType<T>()`, not `where((e) => e is T).cast<T>()`.
- Use tear-offs: `items.forEach(print)`, `onPressed: _submit`. Prefer `for` loops over `forEach` with a closure body.
- Don't use `new`. Don't write `this.` unless it disambiguates.
- Prefer `switch` expressions and pattern matching over `if`/`else` chains on types (see `dart-modernize`).

## Imports

Order: `dart:` → `package:` → relative, each group alphabetized, separated by blank lines. Inside `lib/`, be consistent: use either all `package:` imports or all relative imports for your own package, and never use relative paths that reach into or out of `lib/` (`../lib/...`).

## Doc comments

- Use `///` for public API, starting with a single-sentence summary that ends with a period. Reference identifiers in square brackets: `Returns the [User] with [id], or null.`
- Document *why* and *contract*, not what the code obviously does. Skip doc comments on overrides unless behavior differs.
- Use `//` for implementation notes. Don't leave commented-out code behind.

## Immutability (default for every class)

- Classes are immutable unless they wrap a framework-owned mutable object (a controller, a socket, a stream controller). Every field is `final`, constructors are `const` where possible, and hand-written value classes carry `@immutable` from `package:meta`.
- `final` isn't enough for collections. Store `List.unmodifiable(...)`/`Set.unmodifiable(...)`/`Map.unmodifiable(...)`, `IList`/`ISet`/`IMap` from `fast_immutable_collections`, or use freezed, whose collections are unmodifiable by default.
- No public setters and no mutating methods on models. "Changing" a value returns a new instance (`copyWith`, or a transition method returning the new value).
- Locals are `final` unless reassigned. Never mutate a collection you received as a parameter. Build a new one.
- Use records for small immutable value groupings.

## Class design

- Keep one public class per file when the classes are large. Small related types (a sealed family, a widget and its private state) may share a file.
- Make constructors `const` whenever every field is final and of a const-compatible type.
- Order members as: static fields → instance fields → constructors → overrides → public methods → private methods. For Flutter widgets: fields → constructor → `build` → helpers.
- Override `==` and `hashCode` together, or don't override either. Prefer records or generated equality (freezed, equatable) over hand-written equality.

## Review checklist

- [ ] `dart format --set-exit-if-changed .` passes
- [ ] Names follow the table above; no `SCREAMING_CAPS`, no `get` prefix
- [ ] No `var` anywhere; `final`/`const` by default; mutable variables have an explicit type
- [ ] No stray `dynamic`
- [ ] Classes immutable: `final` fields, unmodifiable collections, no setters
- [ ] Public API has `///` docs and explicit types
