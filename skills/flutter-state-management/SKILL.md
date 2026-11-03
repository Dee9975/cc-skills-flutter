---
name: flutter-state-management
description: "Choosing and structuring state in Flutter — ephemeral vs app state, setState, ValueNotifier/ChangeNotifier with ListenableBuilder, InheritedWidget, provider, Riverpod, Bloc/Cubit, signals; how to pick one; modeling state as immutable sealed classes (loading/data/error) instead of boolean flags; single source of truth; where business logic lives (view models, notifiers, blocs, repositories); avoiding rebuild storms. Use when starting state management in a project, choosing a library, reviewing state shape, or refactoring setState-heavy screens. For library APIs, load flutter-riverpod or flutter-bloc."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.1.0"
---

**Persona:** You keep state minimal, immutable, and owned by exactly one place. The library matters less than the discipline. Follow whatever the project already uses.

## Ephemeral vs app state

| Ephemeral (UI) state | App state |
| --- | --- |
| Current tab, animation progress, text being typed, hover/expanded toggles | Logged-in user, cart, fetched data, settings, anything shared or persisted |
| `setState` in a `StatefulWidget` | A state-management solution |

Don't promote ephemeral state into a global store, and don't hold app state in `State` objects scattered across screens.

## Picking a solution

1. **Already in `pubspec.yaml`?** Use it. Don't mix two libraries for the same job.
2. **New project**, pick by team and needs:
   - **Riverpod**: compile-safe DI plus state, great async support (`AsyncValue`), easy testing via overrides. A strong default for most apps. → `flutter-riverpod`
   - **Bloc/Cubit**: explicit events → states, strong conventions, good for large teams and auditable flows. → `flutter-bloc`
   - **ChangeNotifier + ListenableBuilder** (plus `provider` or constructor injection): minimal dependencies, matching the Flutter team's MVVM architecture guide. Good for small/medium apps.
3. Avoid GetX for new work. It mixes routing, DI, and state with hidden global magic, which makes testing and reasoning harder.

## Model state as immutable values

```dart
// Bad: impossible states are representable
class ProductsState {
  bool isLoading = false;
  String? error;
  List<Product>? products;
}

// Good: one of exactly three shapes
sealed class ProductsState { const ProductsState(); }
final class ProductsLoading extends ProductsState { const ProductsLoading(); }
final class ProductsLoaded extends ProductsState {
  const ProductsLoaded(this.products);
  final List<Product> products;
}
final class ProductsFailed extends ProductsState {
  const ProductsFailed(this.message);
  final String message;
}
```

- State objects are immutable. Produce new instances with `copyWith` (freezed, or hand-written). Never mutate a list inside state and then notify. Create a new list, so equality checks see a change.
- Give state value equality (records, freezed, `equatable`), so unchanged state doesn't trigger rebuilds.
- Derive, don't duplicate: `total` is computed from `items`, not stored alongside them.
- If you use Riverpod, `AsyncValue<T>` already models loading/data/error, so don't wrap it in your own sealed class.

## Where logic lives

- **Widgets**: render state and forward user intents (`onPressed: viewModel.addToCart`). No business rules, no I/O.
- **View model / Notifier / Bloc**: screen-level logic. Calls repositories, transforms results into UI state, handles errors.
- **Repository**: data access, caching, mapping. Shared across screens.
- The thing that owns a piece of state is the only thing that changes it.

## Minimal ChangeNotifier MVVM

```dart
class CartViewModel extends ChangeNotifier {
  CartViewModel(this._repo);
  final CartRepository _repo;

  List<Item> _items = const [];
  List<Item> get items => _items;
  int get total => _items.fold(0, (sum, i) => sum + i.price);

  Future<void> add(Item item) async {
    _items = [..._items, item];     // new list
    notifyListeners();
    await _repo.save(_items);
  }
}

ListenableBuilder(
  listenable: viewModel,
  builder: (context, _) => Text('Total: ${viewModel.total}'),
);
```

Dispose `ChangeNotifier`s you create. With `provider`, `ChangeNotifierProvider(create: ...)` disposes them for you.

## Rebuild hygiene

- Listen at the lowest widget that needs the value, and select only the slice you need (`select`, `BlocSelector`, `context.select`).
- Don't put unrelated values in one notifier just because they're on the same screen.
- One-off effects (snackbars, navigation) belong in listeners (`ref.listen`, `BlocListener`), never inside `build`.

## Review checklist

- [ ] One state library; matches the project
- [ ] No impossible states (booleans + nullable fields); sealed or `AsyncValue` instead
- [ ] State is immutable with value equality
- [ ] Widgets contain no I/O or business rules
- [ ] Side effects run in listeners, not in `build`
