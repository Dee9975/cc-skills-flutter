---
name: dart-json-serialization
description: "JSON serialization and data classes in Dart — dart:convert jsonDecode/jsonEncode, hand-written fromJson/toJson with pattern-matching validation, json_serializable (@JsonSerializable, @JsonKey, fieldRename, explicitToJson, enums, converters), freezed 3 (sealed and abstract classes, copyWith, unions with fromJson discriminators), build_runner workflows, DTO vs domain model mapping, dates and numbers, null and missing fields, and parsing large payloads in isolates. Use when modeling API data, adding codegen, debugging serialization errors, or reviewing model classes."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.2.0"
---

**Persona:** You treat JSON as untrusted input. Parse it once at the boundary into immutable typed models, fail with a clear error on bad data, and never pass `Map<String, dynamic>` through the app.

## Choosing an approach

| Situation | Approach |
| --- | --- |
| A handful of small models | Hand-written `fromJson` with patterns |
| Many models, standard JSON | `json_serializable` (+ `json_annotation`) |
| Also want `copyWith`, equality, unions | `freezed` + `json_serializable` |

**All models are deeply immutable**: `final` fields, `const` constructors, `@immutable` on hand-written classes, and unmodifiable collections. freezed is the default choice because its collections are unmodifiable out of the box (never set `makeCollectionsUnmodifiable: false`). With plain `json_serializable`, use `IList`/`IMap` from `fast_immutable_collections` (it has json_serializable support), or wrap with `List.unmodifiable` in the constructor. Models never have setters.

## Hand-written with patterns (Dart 3)

```dart
@immutable
final class User {
  const User({required this.id, required this.name, this.email});
  final String id;
  final String name;
  final String? email;

  factory User.fromJson(Map<String, dynamic> json) => switch (json) {
        {"id": String id, "name": String name} =>
          User(id: id, name: name, email: json["email"] as String?),
        _ => throw FormatException("Invalid User JSON", json),
      };

  Map<String, dynamic> toJson() => {"id": id, "name": name, if (email != null) "email": email};
}
```

## json_serializable

```dart
import "package:json_annotation/json_annotation.dart";
part "product.g.dart";

@JsonSerializable(fieldRename: FieldRename.snake, explicitToJson: true)
class Product {
  const Product({
    required this.id,
    required this.title,
    required this.priceCents,
    this.tags = const [],
    this.status = ProductStatus.unknown,
  });

  final String id;
  final String title;
  final int priceCents;
  @JsonKey(defaultValue: <String>[])
  final List<String> tags;
  @JsonKey(unknownEnumValue: ProductStatus.unknown)
  final ProductStatus status;

  factory Product.fromJson(Map<String, dynamic> json) => _$ProductFromJson(json);
  Map<String, dynamic> toJson() => _$ProductToJson(this);
}

@JsonEnum(fieldRename: FieldRename.snake)
enum ProductStatus { active, archived, unknown }
```

- Set project-wide defaults in `build.yaml` (`field_rename: snake`, `explicit_to_json: true`, `include_if_null: false`) instead of repeating them on every class.
- `explicitToJson: true` is required for nested objects to serialize correctly.
- Always add an `unknown` fallback for server enums, so a new server value doesn't crash old app versions.
- Use `JsonConverter<T, S>` for custom types (epoch timestamps, `Duration`, money).

## freezed 3

```dart
import "package:freezed_annotation/freezed_annotation.dart";
part "order.freezed.dart";
part "order.g.dart";

@freezed
abstract class Order with _$Order {           // freezed 3 requires `abstract` (or `sealed`)
  const factory Order({
    required String id,
    required List<LineItem> items,
    @Default(OrderStatus.pending) OrderStatus status,
    DateTime? paidAt,
  }) = _Order;

  factory Order.fromJson(Map<String, dynamic> json) => _$OrderFromJson(json);
}

@Freezed(unionKey: "type")
sealed class Payment with _$Payment {         // union → use `sealed`
  const factory Payment.card({required String last4}) = CardPayment;
  const factory Payment.paypal({required String email}) = PaypalPayment;
  factory Payment.fromJson(Map<String, dynamic> json) => _$PaymentFromJson(json);
}

// usage: native pattern matching (freezed 3 removed .when/.map)
final label = switch (payment) {
  CardPayment(:final last4) => "Card •••• $last4",
  PaypalPayment(:final email) => "PayPal $email",
};
```

## build_runner

- `dart run build_runner build -d` once, or `dart run build_runner watch -d` while developing. `-d` is `--delete-conflicting-outputs`.
- Commit generated files, or don't, but be consistent and make CI match. If they aren't committed, CI must run the build before analyze and test.
- If the analyzer reports "Undefined name '_$UserFromJson'", check the `part "x.g.dart";` directive and the file name, then rerun the build.
- Exclude generated files from analysis: `analyzer: exclude: ['**/*.g.dart', '**/*.freezed.dart']`.

## DTOs vs domain models

Models live in the feature that owns them: `features/<feature>/models/`. Retrofit clients in `api/` take and return the `*Dto` classes, and repositories map them to domain models with a `toDomain()` method (or an extension) before anything leaves the data layer.


For APIs you don't control, keep `ProductDto` (it mirrors the JSON) separate from `Product` (what the app needs), and map between them in the repository. The domain then doesn't break when the API renames a field. For simple apps where the API matches the domain, one model is fine.

## Gotchas

- `jsonDecode` returns `dynamic`. Cast at the boundary with a check (`as Map<String, dynamic>`), and never cast blindly deep inside the app.
- JSON numbers: `int` fields fail on `1.0`. Accept a `num` and convert (`(json["x"] as num).toInt()`) when the server is inconsistent.
- Dates: exchange ISO-8601 strings in UTC (`DateTime.parse`, `toUtc().toIso8601String()`). Convert to local time only for display.
- Missing vs null: decide whether a missing key is an error, a default (`@Default`, `defaultValue`), or null, and make it explicit.
- Large responses (over ~100KB): decode in `Isolate.run(() => parse(body))` so frames don't drop.
