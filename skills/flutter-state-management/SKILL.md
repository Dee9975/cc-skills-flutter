---
name: flutter-state-management
description: "State management in Flutter with strict immutability and lifted state — lifting every meaningful value (selection, filters, form drafts, expanded flags, pagination) out of widgets into an owning notifier/bloc/view model scoped to app, feature, or route; deeply immutable state (freezed primary-constructor classes, IList/ISet/IMap from fast_immutable_collections, @immutable); pure state transitions; value equality; sealed loading/data/error states; connector vs presentational widgets; narrow subscriptions to avoid rebuild storms; choosing Riverpod, Bloc, or ValueNotifier MVVM. Use when designing state, choosing a library, reviewing state shape, or refactoring setState-heavy screens. For library APIs, load flutter-riverpod or flutter-bloc."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.3.0"
---

**Persona:** You lift state as high as it's meaningful, make it deeply immutable, and give each piece exactly one owner. Widgets render it deterministically. The library matters less than this discipline, so follow whatever the project already uses.

## Lift state up

Every value that affects what the user sees, or that would be missed if lost, lives in the state layer, not in a widget's `State`.

| Scope | Examples | Owner |
| --- | --- | --- |
| App | Auth session, settings, theme mode, locale, cart | App-scoped provider/bloc (keepAlive) |
| Feature / route | Fetched data, filters, sort, selected tab, expanded items, pagination, form drafts, validation errors | Feature- or route-scoped notifier/bloc/view model |
| Framework internals | Text selection inside a controller, scroll offset, animation ticks, ink ripples | Controller leaf widgets, mirroring lifted values (see `flutter-widgets`) |

- There's no "it's just UI state" exemption. Selected tabs, expanded rows, and text drafts are lifted, because that's what makes widgets deterministic, testable, and restorable.
- Scope state to the **highest level where it means something**, and no higher. Route-level state is disposed with the route (autoDispose providers, `BlocProvider` on the route). Lifting doesn't mean making everything global.
- When two widgets need the same value, it already belongs to their common owner in the state layer. Never sync two copies.

## Deeply immutable state

```dart
@freezed
class const CartState({                                   // primary constructor (see dart-json-serialization)
  final IList<Item> items = const IListConst([]),        // IList: immutable, value equality
  final ISet<String> expandedIds = const ISetConst({}),
  final String? couponCode,
  final AppFailure? syncFailure,                         // last failed save, shown by the UI
}) with _$CartState {
  int get total => items.fold(0, (sum, i) => sum + i.price);   // derived, not stored

  CartState add(Item item) => copyWith(items: items.add(item));

  CartState remove(String id) => copyWith(items: items.removeWhere((i) => i.id == id));

  CartState toggleExpanded(String id) => copyWith(
        expandedIds: switch (expandedIds.contains(id)) {
          true => expandedIds.remove(id),
          false => expandedIds.add(id),
        },
      );
}
```

- **Every field is `final`, and every class is immutable.** Annotate hand-written state with `@immutable` (`package:meta`) and give it `const` constructors.
- **Collections are `IList` / `ISet` / `IMap`** from `fast_immutable_collections`, never `List`/`Set`/`Map`. A `final List` can still be mutated, and freezed primary-constructor classes don't wrap collections for you. The `I*` types have value equality, and every change returns a new instance.
- **Value equality is required** (freezed, records, `equatable`), so unchanged state doesn't notify, and tests can compare states directly.
- **Change state by replacing it**, through `copyWith` and the `I*` collection methods (`items.add(x)` returns a new `IList`). Never mutate it in place and then notify.
- **No impossible states.** Use a sealed hierarchy, or `AsyncValue`, instead of `isLoading` + `error` + nullable data.
- **Derive, don't duplicate**: computed getters (`total`, `isValid`, `emailError`) instead of extra stored fields.

## Pure transitions

State changes are pure methods on the state class itself (`add`, `remove`, `toggleExpanded` above), not free functions or extensions. The notifier or bloc stays a thin shell that calls them.

Pure transitions are deterministic and can be unit-tested with no mocks: `expect(CartState().add(a).add(b).total, 500)`.

## Picking a solution

1. **Already in `pubspec.yaml`?** Use it. Don't mix two libraries for the same job.
2. **New project**:
   - **Riverpod**: scoped, overridable owners, and `AsyncValue`. **The default for this bundle's feature-based architecture**, where each feature has a `providers/` folder (see `flutter-project-layout`). → `flutter-riverpod`
   - **Bloc/Cubit**: explicit events → immutable states, with strong conventions. → `flutter-bloc`
   - **`ValueNotifier<ImmutableState>` + `ListenableBuilder`**: no dependencies, and matches the Flutter team's MVVM guide.
3. Avoid GetX for new work. Its mutable observables and hidden global state work against everything here.

## Minimal MVVM with an immutable value

```dart
class CartViewModel extends ValueNotifier<CartState> {
  CartViewModel(this._repo) : super(const CartState());
  final CartRepository _repo;

  Future<void> add(Item item) async {
    value = value.add(item);                 // replace, never mutate
    value = switch (await _repo.save(value.items)) {   // repositories return Result
      Ok() => value.copyWith(syncFailure: null),
      Err(:final failure) => value.copyWith(syncFailure: failure),
    };
  }
}
```

The view model holds no mutable fields other than its single `value`.

## Connectors and presentational widgets

```dart
class const CartPage({super.key}) extends ConsumerWidget {   // connector: reads state, wires intents
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final items = ref.watch(cartProvider.select((s) => s.items));
    final expanded = ref.watch(cartProvider.select((s) => s.expandedIds));
    final cart = ref.read(cartProvider.notifier);
    return CartList(items: items, expandedIds: expanded, onToggle: cart.toggleExpanded, onRemove: cart.remove);
  }
}

class const CartList({super.key, required final IList<Item> items, ...}) extends StatelessWidget { ... }   // presentational
```

- Only connectors know about the state library. Presentational widgets get plain values and callbacks.
- **Ownership is lifted, and subscriptions are narrow.** Select the slice each connector needs. Add more narrow connectors deeper in the tree when a frequently changing value would otherwise rebuild a big subtree.

## Where logic lives

- **Widgets**: render props and forward intents. No business rules, no I/O, no meaningful mutable state.
- **Notifier / Bloc / View model**: the single owner. It applies pure transitions, calls repositories, and maps results into state.
- **Repository**: data access and caching. It returns immutable models wrapped in `Result`.
- Side effects (snackbars, navigation) run in listeners (`ref.listen`, `BlocListener`), never in `build`.

## Review checklist

- [ ] No meaningful values in widget `State` or `setState`; everything lifted to an owner
- [ ] Each piece of state has exactly one owner, scoped as high as it's meaningful
- [ ] State classes are freezed primary-constructor classes (or `@immutable`), with `IList`/`ISet`/`IMap` collections and value equality
- [ ] No in-place mutation; transitions are pure and unit-tested
- [ ] Sealed or `AsyncValue` states; no boolean-flag combinations
- [ ] Only connector widgets touch the state library; subscriptions use `select`
