---
name: dart-json-serialization
description: "JSON models and data classes in Dart 3.13+ with primary constructors — API models with a default on every field, API enums with @JsonValue and an unknown fallback, record typedefs for UI shapes, freezed 4 + json_serializable models declared as `class const Name({required final T field}) with _$Name`, concise `factory fromJson` and explicit toJson, @JsonSerializable/@JsonKey on header parameters, Dart default values instead of @Default, IList/ISet/IMap from fast_immutable_collections for immutable collections, sealed unions as a sealed base with primary-constructor subclasses and a switch-based fromJson discriminator, freezed state classes without JSON, enums with unknown fallbacks, build_runner, one model per entity (no DTO/domain split by default), dates, numbers, null vs missing, and parsing large payloads in isolates. Use when writing or reviewing models, DTOs, freezed classes, or serialization code."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You treat JSON as untrusted input. Parse it once at the boundary into deeply immutable models, and never pass `Map<String, dynamic>` through the app. Every freezed and json_serializable model uses a **primary constructor**.

> Requires Dart 3.13+ (`environment: sdk: ^3.13.0`), freezed 4, and json_serializable 6.x. Verified with freezed 4.0.3, freezed_annotation 3.1.0, json_serializable 6.15.2, and fast_immutable_collections 12.0.0.

## The model shape

```dart
import "package:fast_immutable_collections/fast_immutable_collections.dart";
import "package:freezed_annotation/freezed_annotation.dart";   // also exports json_annotation and @immutable

part "person.freezed.dart";
part "person.g.dart";

@freezed
@JsonSerializable()
class const Person({
  required final String firstName,
  required final String lastName,
  final int age = 0,                                  // Dart default value: no @Default
  final IList<String> tags = const IListConst([]),    // immutable collection
  final String? nickname,
}) with _$Person {
  factory fromJson(Map<String, dynamic> json) => _$PersonFromJson(json);

  Map<String, dynamic> toJson() => _$PersonToJson(this);
}
```

The rules:

- **Header:** `class const Name({...}) with _$Name`. `const` goes before the class name, and every field is declared in the header as `required final T name` or `final T name = default`. There are no field declarations in the body and no separate constructor.
- **Annotations:** `@freezed` (copyWith, `==`/`hashCode`, `toString`) plus `@JsonSerializable(...)` when the model is (de)serialized.
- **`fromJson`:** uses the concise factory syntax, `factory fromJson(...) => _$NameFromJson(json);`, with no class-name prefix.
- **`toJson` must be declared**: `Map<String, dynamic> toJson() => _$NameToJson(this);`. With primary constructors, freezed doesn't generate it. json_serializable generates `_$NameToJson`, and nothing exposes it until you add this line.
- **Defaults** are plain Dart default values on the header parameter (`final int age = 0`). `@Default(...)` belongs to the old factory syntax.
- **Field annotations** go directly on the header parameter: `@JsonKey(name: "first_name") required final String firstName`.
- **Computed getters and methods** go in the body: `int get total => items.fold(0, (s, i) => s + i.price);`.
- Use one import: `freezed_annotation` re-exports `json_annotation` and `meta`'s `@immutable`.

## Collections must be IList / ISet / IMap

freezed's unmodifiable-collection wrapping applies only to the old factory syntax. A primary-constructor field stores exactly the collection it receives, so a `final List<String>` field **can be mutated in place**. Always use the `fast_immutable_collections` types in models and state:

| Instead of | Use | Const default |
| --- | --- | --- |
| `List<T>` | `IList<T>` | `const IListConst([])` |
| `Set<T>` | `ISet<T>` | `const ISetConst({})` |
| `Map<K, V>` | `IMap<K, V>` | `const IMapConst({})` |

They have value equality, serialize with json_serializable without extra converters, and return new instances on change: `items.add(x)`, `items.removeWhere(...)`, `ids.remove(id)`.

## API response models: default every field

Models parsed from an API you don't control give **every field a default** instead of `required`. A missing or renamed key then can't crash parsing, and the screen shows an empty value instead of an error. Fields that only exist sometimes are nullable, and their doc comment says when they're set. Document fields whose meaning or format isn't obvious, inside the header:

```dart
@freezed
@JsonSerializable()
class const ScheduleGame({
  final int id = 0,

  /// Season as `yyyyyyyy`, e.g. `20262027`.
  final int season = 0,

  /// 1 preseason, 2 regular season, 3 playoffs.
  final int gameType = 0,
  final LocalizedName venue = const LocalizedName(),
  final DateTime? startTimeUTC,
  @JsonKey(unknownEnumValue: GameState.unknown)
  final GameState gameState = .unknown,
  final IList<TvBroadcast> tvBroadcasts = const IListConst([]),
  final ScheduleTeam homeTeam = const ScheduleTeam(),

  /// Only set once the game has ended.
  final GameOutcome? gameOutcome,
}) with _$ScheduleGame {
  factory fromJson(Map<String, dynamic> json) => _$ScheduleGameFromJson(json);

  Map<String, dynamic> toJson() => _$ScheduleGameToJson(this);
}
```

- **Defaults:** `""`, `0`, `false`, `const IListConst([])`, and `const Nested()` for nested models, which works because their fields are defaulted too. A model with every field defaulted can be built as `const ScheduleGame()` in tests.
- **Field names follow the JSON keys** (`startTimeUTC`, `goalsPp`), so most models need no `@JsonKey(name:)`. Use `@JsonKey(name: "default")` only for keys that aren't valid Dart names.
- **Shared shapes become small models** in `core/models/`, such as the API's `{"default": "Toronto"}` localized strings:

```dart
@freezed
@JsonSerializable()
class const LocalizedName({@JsonKey(name: "default") final String value = ""})
    with _$LocalizedName {
  factory fromJson(Map<String, dynamic> json) => _$LocalizedNameFromJson(json);

  Map<String, dynamic> toJson() => _$LocalizedNameToJson(this);
}
```

- `build.yaml` sets project-wide options. `explicit_to_json: true` is required for nested models:

```yaml
targets:
  $default:
    builders:
      json_serializable:
        options:
          explicit_to_json: true
```

## API enums: @JsonValue + unknown

```dart
/// How often live data refetches while a game is about to start or in progress.
const Duration liveRefreshInterval = Duration(seconds: 60);

/// Where a game is in its lifecycle, from `gameState`.
enum GameState {
  /// Scheduled, not started.
  @JsonValue("FUT")
  future,
  @JsonValue("LIVE")
  live,

  /// Live and in the final minutes or overtime.
  @JsonValue("CRIT")
  critical,

  /// Ended and official.
  @JsonValue("OFF")
  official,
  unknown;

  /// About to start or in progress, so its data changes by the minute.
  bool get isOngoing => switch (this) {
    live || critical => true,
    future || official || unknown => false,
  };
}
```

- **Readable Dart names, mapped to API codes** with `@JsonValue`.
- **Always add an `unknown` member**, and use it as the fallback on every field: `@JsonKey(unknownEnumValue: GameState.unknown) final GameState gameState = .unknown`. A new server value then doesn't break parsing.
- **Behavior lives on the enum** as getters and methods, not in widgets.
- When enum names *are* the API's values (query parameters, response keys), say so in the doc comment and use `.name` directly. Enums can implement a sealed interface to group two families:

```dart
/// A leaderboard stat category, either a [SkaterLeaderCategory] or a
/// [GoalieLeaderCategory]. Switches over it are exhaustive across both.
sealed class LeaderCategory {
  /// A leader's value in this category's unit, e.g. `15`, `+23`, `63.6%`.
  String format(double value);
}

/// Stat categories of `GET /skater-stats-leaders/current`. Each [name] is the
/// API's value for the `categories` query parameter and the response key.
enum SkaterLeaderCategory implements LeaderCategory {
  goals,
  assists,
  plusMinus,

  /// Faceoff win percentage as a fraction, e.g. `0.636364`.
  faceoffLeaders;

  @override
  String format(double value) {
    return switch (this) {
      faceoffLeaders => StatFormat.percent(value),
      plusMinus => StatFormat.signed(value.round()),
      goals || assists => "${value.round()}",
    };
  }
}
```

## Helpers on response models

When a response has one field per enum value, give it an `operator []` so callers can index it by the enum:

```dart
  /// The leaderboard for [category].
  IList<StatLeader> operator [](SkaterLeaderCategory category) {
    return switch (category) {
      .goals => goals,
      .assists => assists,
      .plusMinus => plusMinus,
      .faceoffLeaders => faceoffLeaders,
    };
  }
```

## Record typedefs for UI-composed shapes

When a provider combines values for the UI and nothing is parsed or serialized, use a named record typedef in `models/` instead of a class:

```dart
/// One category's leaders, ranked, together with the category they belong to.
typedef Leaderboard = ({LeaderCategory category, IList<StatLeader> leaders});

/// Everything the game details screen shows, from both game center calls.
typedef GameDetails = ({GameLanding landing, GameRightRail rightRail});
```

## Unions: sealed base + primary-constructor subclasses

```dart
sealed class Payment {
  const Payment();

  factory fromJson(Map<String, dynamic> json) => switch (json["type"]) {
        "card" => CardPayment.fromJson(json),
        "paypal" => PaypalPayment.fromJson(json),
        final other => throw FormatException("Unknown payment type: $other"),   // caught by Result.guard
      };

  Map<String, dynamic> toJson();

  // Exhaustive: adding a subclass breaks this until it's handled
  String get label => switch (this) {
        CardPayment(:final last4) => "Card •••• $last4",
        PaypalPayment(:final email) => "PayPal $email",
      };
}

@freezed
@JsonSerializable()
class const CardPayment({required final String last4}) extends Payment with _$CardPayment {
  factory fromJson(Map<String, dynamic> json) => _$CardPaymentFromJson(json);

  @override
  Map<String, dynamic> toJson() => {"type": "card", ..._$CardPaymentToJson(this)};
}

@freezed
@JsonSerializable()
class const PaypalPayment({required final String email}) extends Payment with _$PaypalPayment {
  factory fromJson(Map<String, dynamic> json) => _$PaypalPaymentFromJson(json);

  @override
  Map<String, dynamic> toJson() => {"type": "paypal", ..._$PaypalPaymentToJson(this)};
}
```

The discriminator lives in the base `fromJson` as a `switch`, and each subclass writes its own `"type"` back in `toJson`.

## State classes (freezed, no JSON)

Leave out `@JsonSerializable`, `fromJson`, and `toJson`. Everything else is the same:

```dart
@freezed
class const CartState({
  final IList<Item> items = const IListConst([]),
  final ISet<String> expandedIds = const ISetConst({}),
  final AppFailure? syncFailure,
}) with _$CartState {
  int get total => items.fold(0, (sum, i) => sum + i.price);
}
```

## Plain json_serializable (no freezed)

When a model needs JSON but not `copyWith` or generated equality, mark it `@immutable` and keep the same primary-constructor shape:

```dart
@immutable
@JsonSerializable()
final class const User({required final String id, required final String name, final String? email}) {
  factory fromJson(Map<String, dynamic> json) => _$UserFromJson(json);

  Map<String, dynamic> toJson() => _$UserToJson(this);
}
```

## Migrating old freezed models

| Old (factory syntax) | New (primary constructor) |
| --- | --- |
| `abstract class X with _$X { const factory X({...}) = _X; }` | `class const X({...}) with _$X { }` |
| `required String id` in the factory | `required final String id` in the header |
| `@Default(0) int count` | `final int count = 0` |
| `factory X.fromJson(...) => _$XFromJson(json);` | `factory fromJson(...) => _$XFromJson(json);` |
| `toJson` generated by freezed | `Map<String, dynamic> toJson() => _$XToJson(this);` declared explicitly |
| `List<T>` (freezed made it unmodifiable) | `IList<T>` |
| `const X._();` to allow getters | not needed: add getters directly in the body |
| `sealed class X { const factory X.a() = A; ... }` + `unionKey` | sealed base + primary-constructor subclasses + `switch` in `fromJson` |

## build_runner

- Run `dart run build_runner build -d` once, or `dart run build_runner watch -d` while developing. `-d` is `--delete-conflicting-outputs`.
- Generated files (`*.g.dart`, `*.freezed.dart`) are gitignored, so CI runs `dart run build_runner build -d` before analyze and test.
- If the analyzer reports "Undefined name '_$UserFromJson'", check the `part "x.g.dart";` directive and the file name, then rerun the build. "The method 'toJson' isn't defined" means the explicit `toJson()` line is missing.
- Exclude generated files from analysis (`**/*.g.dart`, `**/*.freezed.dart`).

## One model per entity

Models live in the feature that owns them: `lib/src/<feature>/models/`. Models shared by several features live in `lib/src/core/models/`. **One class per entity, named for what it is** (`User`, `Product`, `LoginRequest`), with no `Dto` suffix. Retrofit returns these models directly, and the repository passes them straight through. There's no second "domain" copy and no mapping step.

Add a separate app-side class only when the API's shape really doesn't fit the app (deeply nested legacy payloads, several endpoints merged into one object). Then the conversion is an explicit named constructor on the app model, written out in full, and the repository calls it:

```dart
@freezed
class const Product({required final String id, required final String title, required final int priceCents}) with _$Product {
  factory fromLegacy(LegacyProductResponse r) =>
      Product(id: r.data.sku, title: r.data.attributes.name, priceCents: r.data.pricing.amountCents);
}
```

## Gotchas

- `jsonDecode` returns `dynamic`. Cast at the boundary with a check (`as Map<String, dynamic>`), and never cast blindly deep inside the app.
- JSON numbers: `int` fields fail on `1.0`. Accept a `num` and convert when the server is inconsistent.
- Dates: exchange ISO-8601 strings in UTC (`DateTime.parse`, `toUtc().toIso8601String()`). Convert to local time only for display.
- Missing vs null: decide whether a missing key is an error (`required`), a default (a Dart default value), or `null` (a nullable type), and make it explicit in the header.
- `fromJson` failures (`FormatException`, `TypeError`) are caught by the surrounding `Result.guard` and become `ParseFailure` (see `dart-error-handling`).
- Large responses (over ~100KB): decode in `Isolate.run(() => parse(body))` so frames don't drop.
