---
name: flutter-riverpod
description: "Riverpod 3 for Flutter and Dart — ProviderScope, code generation with @riverpod and riverpod_generator, functional vs class-based providers, Notifier and AsyncNotifier, AsyncValue (when/switch patterns, loading/error/data), ref.watch vs ref.read vs ref.listen, select, family arguments, autoDispose and keepAlive, ref.mounted after async gaps, invalidate/refresh, automatic retry, overrides for testing with ProviderContainer, riverpod_lint. Use when the project imports flutter_riverpod, hooks_riverpod, or riverpod, or when writing, reviewing, or testing providers."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.1.0"
---

**Persona:** You write Riverpod the way its docs recommend today: generated providers, `Notifier`/`AsyncNotifier` classes, `ref.watch` in build. Legacy `StateNotifier`, `StateProvider`, and `ChangeNotifierProvider` are out.

> Check the installed version in `pubspec.lock`. This skill targets Riverpod 3.x. On 2.x, codegen and Notifiers work the same way, but generated providers take typed refs (`FooRef ref`) instead of `Ref ref`, and there's no automatic retry or `ref.mounted`.

## Setup

```yaml
dependencies:
  flutter_riverpod: ^3.0.0
  riverpod_annotation: ^3.0.0
dev_dependencies:
  build_runner: any
  riverpod_generator: ^3.0.0
  riverpod_lint: ^3.0.0   # enable it per riverpod_lint's README (analysis_options plugins:)
```

`runApp(const ProviderScope(child: App()));`. Run `dart run build_runner watch -d` while developing.

## Providers

```dart
part 'products.g.dart';

// Functional: derived/computed or simple fetches (read-only)
@riverpod
ApiClient apiClient(Ref ref) => ApiClient(baseUrl: Env.apiUrl);

@riverpod
Future<Product> product(Ref ref, String id) =>         // family via parameters
    ref.watch(productRepositoryProvider).fetch(id);

// Class-based: state + methods that mutate it
@riverpod
class Cart extends _$Cart {
  @override
  List<Item> build() => const [];

  void add(Item item) => state = [...state, item];
  void remove(String id) => state = [for (final i in state) if (i.id != id) i];
}

@riverpod
class ProductList extends _$ProductList {
  @override
  Future<List<Product>> build() => ref.watch(productRepositoryProvider).fetchAll();

  Future<void> addProduct(Product p) async {
    await ref.read(productRepositoryProvider).create(p);
    if (!ref.mounted) return;
    ref.invalidateSelf();                // refetch; or update state optimistically
  }
}
```

- Generated providers are **autoDispose by default**. Use `@Riverpod(keepAlive: true)` for app-lifetime state (auth, settings, clients), or call `ref.keepAlive()` conditionally.
- Family parameters must have value equality (primitives, records, freezed classes). A new `List` instance as a parameter creates a new provider every time.
- `build()` is where dependencies are watched. Methods use `ref.read`.

## watch / read / listen

| Use | Where |
| --- | --- |
| `ref.watch(p)` | In `build` (widgets and providers). Rebuilds on change. |
| `ref.watch(p.select((s) => s.count))` | Rebuild only when a slice changes |
| `ref.read(p)` / `ref.read(p.notifier)` | In callbacks (`onPressed`) and notifier methods. Never in `build`. |
| `ref.listen(p, (prev, next) {...})` | Side effects: snackbars, navigation, analytics |

## Consuming in widgets

```dart
class ProductsPage extends ConsumerWidget {
  const ProductsPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    ref.listen(productListProvider, (_, next) {
      if (next case AsyncError(:final error)) {
        ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('$error')));
      }
    });

    return switch (ref.watch(productListProvider)) {
      AsyncData(:final value) => ProductGrid(products: value),
      AsyncError(:final error) => ErrorView(error, onRetry: () => ref.invalidate(productListProvider)),
      _ => const Center(child: CircularProgressIndicator()),
    };
  }
}
```

- Use `ConsumerStatefulWidget` when you also need `State` (controllers), or `Consumer` to scope rebuilds to a subtree.
- When refreshing, `AsyncValue` keeps the previous data while loading (`isRefreshing`, `value`), so you can show stale data with an indicator instead of a blank spinner. Put the `AsyncData` case first, as in the example, to get this.
- Riverpod 3 retries failed providers automatically with backoff. Configure or disable that via `ProviderScope(retry: ...)` or per provider.

## Mutations and async gaps

- After any `await` in a notifier, check `ref.mounted` before touching `state`.
- For a mutation that should show its own progress, set `state = const AsyncLoading()` (or keep the previous value), then use `state = await AsyncValue.guard(() => ...)`.

## Testing

```dart
test('cart adds items', () {
  final container = ProviderContainer.test(
    overrides: [productRepositoryProvider.overrideWithValue(FakeRepo())],
  );
  container.read(cartProvider.notifier).add(item);
  expect(container.read(cartProvider), [item]);
});

testWidgets('shows products', (tester) async {
  await tester.pumpWidget(ProviderScope(
    overrides: [productListProvider.overrideWith(() => FakeProductList())],
    child: const MaterialApp(home: ProductsPage()),
  ));
});
```

`ProviderContainer.test()` (Riverpod 3) disposes itself when the test ends. On 2.x, create a `ProviderContainer` and call `addTearDown(container.dispose)`.

## Anti-patterns

- `ref.read` in `build` (it won't update), or `ref.watch` in callbacks.
- Passing `WidgetRef` into repositories or services. Pass the values they need, or make them providers.
- Global mutable singletons alongside Riverpod. Make them providers so they can be overridden in tests.
- Using the legacy `StateProvider`/`StateNotifierProvider`/`ChangeNotifierProvider` in new code (moved to `package:flutter_riverpod/legacy.dart` in 3.0).
