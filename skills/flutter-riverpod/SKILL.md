---
name: flutter-riverpod
description: "Riverpod 3 for Flutter and Dart — ProviderScope, code generation with @riverpod and riverpod_generator, functional vs class-based providers, Notifier and AsyncNotifier, AsyncValue consumed only with switch expressions and statements (never .when/.maybeWhen/.whenData/.map), converting repository Result values into AsyncValue (valueOrThrow in build, toAsyncValue in mutations), ref.watch vs ref.read vs ref.listen, select, family arguments, autoDispose and keepAlive, ref.mounted after async gaps, invalidate/refresh, automatic retry, overrides for testing with ProviderContainer, riverpod_lint. Use when the project imports flutter_riverpod, hooks_riverpod, or riverpod, or when writing, reviewing, or testing providers."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.3.0"
---

**Persona:** You write Riverpod the way its docs recommend today: generated providers, `Notifier`/`AsyncNotifier` classes, `ref.watch` in build. Legacy `StateNotifier`, `StateProvider`, and `ChangeNotifierProvider` are out.

> Check the installed version in `pubspec.lock`. This skill targets Riverpod 3.x. On 2.x, codegen and Notifiers work the same way, but generated providers take typed refs (`FooRef ref`) instead of `Ref ref`, and there's no automatic retry or `ref.mounted`.

## Setup

```yaml
dependencies:
  flutter_riverpod: ^3.4.0
  riverpod_annotation: ^4.0.0
dev_dependencies:
  build_runner: any
  riverpod_generator: ^4.0.0
  riverpod_lint: ^3.1.0   # enable it per riverpod_lint's README (analysis_options plugins:)
```

Verified together: flutter_riverpod 3.4.3, riverpod_annotation 4.0.7, riverpod_generator 4.0.9. Provider files only need `import "package:riverpod_annotation/riverpod_annotation.dart";`, which re-exports `Ref`. Widgets import `flutter_riverpod`.

`runApp(const ProviderScope(child: App()));`. Run `dart run build_runner watch -d` while developing.

## Providers

In the feature-based layout (see `flutter-project-layout`), each feature's providers live in `features/<feature>/providers/`: DI providers for its Retrofit API and repositories, plus the Notifiers that own its state. Infrastructure providers (`dioProvider`, `routerProvider`) live in `core/`. Other features import a provider only through the owning feature's barrel file.


```dart
part "products.g.dart";

// Functional: wiring and simple fetches (read-only)
@Riverpod(keepAlive: true)
ProductsApi productsApi(Ref ref) => ProductsApi(ref.watch(dioProvider));

@Riverpod(keepAlive: true)
ProductsRepository productsRepository(Ref ref) => ProductsRepository(ref.watch(productsApiProvider));

@riverpod
Future<Product> product(Ref ref, String id) async =>   // family via parameters
    (await ref.watch(productsRepositoryProvider).byId(id)).valueOrThrow();

// Class-based: state + methods that mutate it
@riverpod
class Cart extends _$Cart {
  @override
  IList<Item> build() => const IListConst([]);

  void add(Item item) => state = state.add(item);                      // IList returns a new list
  void remove(String id) => state = state.removeWhere((i) => i.id == id);
}

@riverpod
class ProductList extends _$ProductList {
  @override
  Future<IList<Product>> build() async =>
      (await ref.watch(productsRepositoryProvider).page(1)).valueOrThrow();   // Result → AsyncValue

  Future<void> addProduct(CreateProductRequest p) async {
    final result = await ref.read(productsRepositoryProvider).create(p);
    if (!ref.mounted) return;
    switch (result) {
      case Ok():
        ref.invalidateSelf();            // refetch; or update state optimistically
      case Err(:final failure):
        ref.read(productListErrorsProvider.notifier).report(failure);   // surface without losing the list
    }
  }
}
```

- Generated providers are **autoDispose by default**. Use `@Riverpod(keepAlive: true)` for app-lifetime state (auth, settings, clients), or call `ref.keepAlive()` conditionally.
- Family parameters must have value equality (primitives, records, freezed classes). A new `List` instance as a parameter creates a new provider every time.
- `build()` is where dependencies are watched. Methods use `ref.read`.

## Immutability

- `state` is always a deeply immutable value: a freezed primary-constructor class, a record, a primitive, or an `IList`/`ISet`/`IMap`. Replace it (`state = state.copyWith(...)`, `state = state.add(item)`). Never mutate it in place: `state.add(x)` doesn't notify listeners, and it breaks every widget that assumed the old value was stable.
- A Notifier has no mutable fields other than `state`. Dependencies are read through `ref`, and anything else that changes over time is part of `state`.
- Lift UI state into notifiers too (selected tab, filters, expanded items, form drafts), scoped to the route with autoDispose. Don't keep it in a `ConsumerStatefulWidget`.
- Only connector widgets (`ConsumerWidget`, `Consumer`) touch `ref`. Pass values and notifier methods down as plain props and callbacks to presentational `StatelessWidget`s.

## Async-initialized dependencies: create in main.dart, inject with overrideWithValue

Some app-wide objects can only be created asynchronously: `SharedPreferencesWithCache.create()`, `PackageInfo.fromPlatform()`, a loaded config, an initialized SDK. **Don't make them `FutureProvider`s.** Every consumer would then have to handle an `AsyncValue` for something that's ready before the first frame. Instead:

1. Declare a **synchronous**, keepAlive provider whose body throws `UnimplementedError`. That only runs if someone forgets the override, which is a programmer mistake (see `dart-error-handling`).
2. Create the values in `main.dart` before `runApp`, in parallel.
3. Inject them with `overrideWithValue` on the root `ProviderScope`.

```dart
// core/storage/shared_preferences_provider.dart
@Riverpod(keepAlive: true)
SharedPreferencesWithCache sharedPreferences(Ref ref) =>
    throw UnimplementedError("sharedPreferencesProvider must be overridden in main.dart");

@Riverpod(keepAlive: true)
PackageInfo packageInfo(Ref ref) =>
    throw UnimplementedError("packageInfoProvider must be overridden in main.dart");

// Downstream providers stay synchronous: no AsyncValue anywhere in the chain
@Riverpod(keepAlive: true)
SettingsRepository settingsRepository(Ref ref) => SettingsRepository(ref.watch(sharedPreferencesProvider));
```

```dart
// main.dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  // error handlers first (see dart-error-handling), so startup failures are reported
  final (prefs, info) = await (
    SharedPreferencesWithCache.create(
      cacheOptions: const SharedPreferencesWithCacheOptions(allowList: {"locale", "onboarded"}),
    ),
    PackageInfo.fromPlatform(),
  ).wait;

  runApp(ProviderScope(
    overrides: [
      sharedPreferencesProvider.overrideWithValue(prefs),
      packageInfoProvider.overrideWithValue(info),
    ],
    child: const App(),
  ));
}
```

- Use this only for things that are needed **app-wide** and are **fast** to create, because they delay the first frame. Keep the list short and await them together with the record `.wait`. A slow or feature-specific async value stays an `AsyncNotifier`/`FutureProvider` with a loading state.
- Objects that can be constructed synchronously (`FlutterSecureStorage`, `Dio`, drift's lazily opened database) are ordinary providers and need no override.
- Tests override the same providers with in-memory or fake instances. Forgetting the override fails loudly with the `UnimplementedError`.

## Results into AsyncValue

Repositories return `Future<Result<T>>` (see `dart-error-handling`). Providers convert results so that widgets see a plain `AsyncValue<T>`, never `AsyncValue<Result<T>>`:

- **In `build()`** (and `FutureProvider` bodies): `return (await repo.load()).valueOrThrow();`. An `Err` becomes `AsyncError(failure)`. This is the only place app code throws.
- **In mutation methods**: `state = (await repo.save(x)).toAsyncValue();`, after checking `ref.mounted`. When a failed mutation shouldn't replace loaded data, `switch` on the result and store the failure somewhere else (a dedicated field in the state, or a separate provider).
- **Never use `AsyncValue.guard`.** `Result.guard` in the repository already captured the failure.
- Widgets match on typed failures: `AsyncError(error: Offline()) => const OfflineBanner()`.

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
        ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text("$error")));
      }
    });

    return switch (ref.watch(productListProvider)) {
      AsyncData(:final value) => ProductGrid(products: value),
      AsyncError(:final error) => ErrorView(error, onRetry: () => ref.invalidate(productListProvider)),
      AsyncLoading() => const Center(child: CircularProgressIndicator()),   // exhaustive: AsyncValue is sealed
    };
  }
}
```

- **Always `switch` on `AsyncValue`; never use `.when`, `.maybeWhen`, `.whenOrNull`, `.whenData`, `.map`, `.maybeMap`, or `.mapOrNull`.** `AsyncValue` is sealed, so a `switch` expression over `AsyncData` / `AsyncError` / `AsyncLoading` is exhaustive. It can match typed failures (`AsyncError(error: Offline())`) and use `when` guards, and it reads like every other branch in the codebase:

```dart
// Bad
ref.watch(productListProvider).when(
  data: (products) => ProductGrid(products: products),
  error: (e, _) => ErrorView(message: "$e"),
  loading: () => const Spinner(),
);

// Good
switch (ref.watch(productListProvider)) {
  AsyncData(:final value) => ProductGrid(products: value),
  AsyncError(error: AppFailure(:final userMessage)) => ErrorView(message: userMessage),
  AsyncError() => const ErrorView(message: "Something went wrong."),
  AsyncLoading() => const Spinner(),
}

// Side effects: if-case or a switch statement, not whenOrNull / maybeWhen
ref.listen(checkoutProvider, (_, next) {
  switch (next) {
    case AsyncData(value: OrderPlaced(:final orderId)):
      context.go("/orders/$orderId");
    case AsyncError(:final error):
      showFailureSnackBar(context, error);
    case AsyncData() || AsyncLoading():
      break;
  }
});
```

- To transform an `AsyncValue` (instead of `.whenData`), derive a new provider that `switch`es on the source, or `select` the slice you need: `ref.watch(cartProvider.select((cart) => cart.value?.items.length ?? 0))`.
- Use `ConsumerStatefulWidget` only for controller leaves (`TextEditingController`, `AnimationController`) that mirror provider state. Use `Consumer` to scope rebuilds to a subtree.
- When refreshing, `AsyncValue` keeps the previous data while loading (`isRefreshing`, `value`), so you can show stale data with an indicator instead of a blank spinner. Put the `AsyncData` case first, as in the example, to get this.
- Riverpod 3 retries failed providers automatically with backoff. Retry only transient failures:

```dart
ProviderScope(
  retry: (retryCount, error) => switch (error) {
    Offline() || TimeoutFailure() when retryCount < 3 => Duration(seconds: 1 << retryCount),
    _ => null,                             // Unauthorized, NotFound, ParseFailure, ...: don't retry
  },
  child: const App(),
);
```

Check the `retry` callback signature against the installed Riverpod version.

## Mutations and async gaps

- After any `await` in a notifier, check `ref.mounted` before touching `state`.
- For a mutation that should show its own progress, set `state = const AsyncLoading()`, then `state = (await repo.save(x)).toAsyncValue();` after checking `ref.mounted`.

## Testing

Override async-initialized providers exactly like `main.dart` does: `sharedPreferencesProvider.overrideWithValue(inMemoryPrefs)`.


```dart
test("cart adds items", () {
  final container = ProviderContainer.test(
    overrides: [productsRepositoryProvider.overrideWithValue(FakeProductsRepository())   // implements ProductsRepository],
  );
  container.read(cartProvider.notifier).add(item);
  expect(container.read(cartProvider), [item]);
});

testWidgets("shows products", (tester) async {
  await tester.pumpWidget(ProviderScope(
    overrides: [productListProvider.overrideWith(() => FakeProductList())],
    child: const MaterialApp(home: ProductsPage()),
  ));
});
```

`ProviderContainer.test()` (Riverpod 3) disposes itself when the test ends. On 2.x, create a `ProviderContainer` and call `addTearDown(container.dispose)`.

## Anti-patterns

- `ref.read` in `build` (it won't update), or `ref.watch` in callbacks.
- Calling a Retrofit API from a provider or widget. APIs are only called from their repository.
- Passing `WidgetRef` into repositories. Pass the values they need, or make them providers.
- Global mutable singletons alongside Riverpod. Make them providers so they can be overridden in tests.
- `.when` / `.maybeWhen` / `.whenOrNull` / `.whenData` / `.map` / `.maybeMap` / `.mapOrNull` on `AsyncValue`. Use `switch`.
- Using the legacy `StateProvider`/`StateNotifierProvider`/`ChangeNotifierProvider` in new code (moved to `package:flutter_riverpod/legacy.dart` in 3.0).
