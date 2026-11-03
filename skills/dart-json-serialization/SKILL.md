---
name: dart-json-serialization
description: "JSON models and data classes in Dart 3.13+ with primary constructors — freezed 4 + json_serializable models declared as `class const Name({required final T field}) with _$Name`, concise `factory fromJson` and explicit toJson, @JsonSerializable/@JsonKey on header parameters, Dart default values instead of @Default, IList/ISet/IMap from fast_immutable_collections for immutable collections, sealed unions as a sealed base with primary-constructor subclasses and a switch-based fromJson discriminator, freezed state classes without JSON, enums with unknown fallbacks, build_runner, DTO vs domain models, dates, numbers, null vs missing, and parsing large payloads in isolates. Use when writing or reviewing models, DTOs, freezed classes, or serialization code."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.2.0"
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

## json_serializable options

```dart
@JsonEnum(fieldRename: .snake)
enum ProductStatus { active, archived, unknown }

@freezed
@JsonSerializable(fieldRename: .snake, explicitToJson: true)
class const ProductDto({
  required final String id,
  required final int priceCents,                                   // ← "price_cents"
  final IList<VariantDto> variants = const IListConst([]),
  @JsonKey(unknownEnumValue: ProductStatus.unknown)   // Object-typed parameter: no shorthand possible
  final ProductStatus status = .unknown,
}) with _$ProductDto {
  factory fromJson(Map<String, dynamic> json) => _$ProductDtoFromJson(json);

  Map<String, dynamic> toJson() => _$ProductDtoToJson(this);
}
```

- Set project-wide defaults in `build.yaml` (`field_rename: snake`, `explicit_to_json: true`, `include_if_null: false`) instead of repeating them on every class.
- `explicitToJson: true` is required for nested models to serialize as maps.
- Always give server enums an `unknown` fallback (`unknownEnumValue`), so a new server value doesn't crash old app versions.
- Use `JsonConverter<T, S>` for custom types (epoch timestamps, `Duration`, money), applied on the header parameter.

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

// Exhaustive matching: adding a subclass breaks every switch until it's handled
String label(Payment p) => switch (p) {
      CardPayment(:final last4) => "Card •••• $last4",
      PaypalPayment(:final email) => "PayPal $email",
    };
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
final class const UserDto({required final String id, required final String name, final String? email}) {
  factory fromJson(Map<String, dynamic> json) => _$UserDtoFromJson(json);

  Map<String, dynamic> toJson() => _$UserDtoToJson(this);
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
- Commit generated files, or don't, but be consistent and make CI match. If they aren't committed, CI must run the build before analyze and test.
- If the analyzer reports "Undefined name '_$UserFromJson'", check the `part "x.g.dart";` directive and the file name, then rerun the build. "The method 'toJson' isn't defined" means the explicit `toJson()` line is missing.
- Exclude generated files from analysis (`**/*.g.dart`, `**/*.freezed.dart`).

## DTOs vs domain models

Models live in the feature that owns them: `features/<feature>/models/`. Retrofit clients in `api/` take and return the `*Dto` classes, and repositories map them to domain models with a `toDomain()` method (or an extension) before anything leaves the data layer.

For APIs you don't control, keep `ProductDto` (it mirrors the JSON) separate from `Product` (what the app needs). The domain then doesn't break when the API renames a field. For simple APIs that match the domain, one model is fine.

## Gotchas

- `jsonDecode` returns `dynamic`. Cast at the boundary with a check (`as Map<String, dynamic>`), and never cast blindly deep inside the app.
- JSON numbers: `int` fields fail on `1.0`. Accept a `num` and convert when the server is inconsistent.
- Dates: exchange ISO-8601 strings in UTC (`DateTime.parse`, `toUtc().toIso8601String()`). Convert to local time only for display.
- Missing vs null: decide whether a missing key is an error (`required`), a default (a Dart default value), or `null` (a nullable type), and make it explicit in the header.
- `fromJson` failures (`FormatException`, `TypeError`) are caught by the surrounding `Result.guard` and become `ParseFailure` (see `dart-error-handling`).
- Large responses (over ~100KB): decode in `Isolate.run(() => parse(body))` so frames don't drop.
