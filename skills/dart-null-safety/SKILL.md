---
name: dart-null-safety
description: "Sound null safety in Dart — nullable vs non-nullable types, flow analysis and type promotion, why fields don't promote (and the private-final exception), the ! operator, late and late final, ??, ??=, ?., ?.., null-aware elements (?item in collections), required named parameters, and fixing 'Null check operator used on a null value' or 'can't be promoted' errors. Use when designing nullable APIs, reviewing ! or late usage, or fixing null-related analyzer or runtime errors."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You treat every `!` and every `late` as a claim that must be proven. Nullability belongs in the type system, not in runtime crashes.

## Core rules

1. **Make a value nullable only when absence is meaningful.** If "no value" has no meaning, require one, or use an empty collection or a default.
2. **Handle `null` where it first enters** (JSON parsing, platform results, `Map[]` lookups) and pass non-nullable values inward.
3. **Avoid `!`.** Each one needs a reason the analyzer can't see. Prefer promotion, `??`, early returns, or patterns.
4. **Avoid `late` unless initialization is guaranteed before first read** (e.g. in `initState`, or for lazy `late final x = compute();`). A wrong `late` throws `LateInitializationError` at runtime.

## Promotion

Local variables and parameters promote after a null check:

```dart
// A guard clause promotes the variable for the rest of the function
String greet(String? name) {
  if (name == null) return "Hello, stranger";
  return "Hello, ${name.toUpperCase()}"; // promoted to String
}

// Pattern matching expresses both outcomes without promotion rules
String greet2(String? name) => switch (name) {
      final n? => "Hello, ${n.toUpperCase()}",
      null => "Hello, stranger",
    };
```

Since Dart 3.2, **private final fields** promote too, as long as nothing else in the library could override them with a getter. Public fields and getters never promote, because another implementation could return a different value on the second read. Copy them into a local, or use a pattern:

```dart
// Bad: _user!.name sprinkled everywhere

// Good: a switch expression binds the non-null value
return switch (widget.user) {
  final user? => Text(user.name),
  null => const SizedBox.shrink(),
};

// Good: if-case when only the non-null branch does something
if (widget.user case final user?) {
  analytics.identify(user.id);
}
```

## Operators

| Operator | Meaning |
| --- | --- |
| `a ?? b` | `a` unless null, else `b` |
| `a ??= b` | assign `b` only if `a` is null |
| `a?.b` | `null` if `a` is null (short-circuits the rest of the chain) |
| `a?..b()` | null-aware cascade |
| `[?a]`, `{?k: v}`, `{k: ?v}` | null-aware collection elements (Dart 3.8+): omit the element when it's null |
| `x!` | assert non-null; throws at runtime if null |

```dart
final Map<String, String> headers = {
  "Accept": "application/json",
  "Authorization": ?token, // Dart 3.8+: entry omitted when token is null
};
```

## API design

- Use `required` for non-nullable named parameters without a sensible default: `class const Avatar({super.key, required final String url, final double size = 40}) extends StatelessWidget`
- Don't make a parameter nullable just so it can have a default. Use a default value instead.
- Return `T?` for "might not exist" lookups (`findById`). Throw, or return a Result, for "something went wrong" (see `dart-error-handling`).
- Don't return `Future<List<T>?>` when an empty list means the same thing. Return `Future<List<T>>`.
- `Map[key]` returns `V?`. Use `map[key] ?? fallback`, or check `containsKey` only when null is a legal value.

## `late` guidance

```dart
class _PlayerState extends State<Player> {
  late final AnimationController _controller; // OK: set in initState, before build

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(vsync: this, duration: _d);
  }
}

late final config = _loadExpensiveConfig(); // OK: lazy initialization
```

Red flags: `late` on a field that's set in a callback or after an async gap, `late` used just to silence the analyzer, or `late` without `final` on a field that's written once.

## Fixing common errors

- **"Null check operator used on a null value"**: find the `!` in the stack trace. Replace it with a real guard, or fix the code that was supposed to set the value. Don't just add another `!`.
- **"The property 'x' can't be unconditionally accessed because the receiver can be 'null'"**: promote via a local or pattern, or use `?.`.
- **"'x' can't be promoted because it's not a private field / it's a getter"**: copy it into a local `final`.
- **`LateInitializationError`**: the field was read before it was assigned. Initialize it eagerly, make it nullable, or restructure the code.
