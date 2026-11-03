---
name: flutter-testing
description: "Testing Flutter and Dart code — the test pyramid (unit, widget, integration), package:test and flutter_test, testWidgets with WidgetTester (pump, pumpAndSettle, finders, tap, enterText), fakes vs mocks with mocktail, testing async code and streams (expectLater, emitsInOrder, fake_async), golden tests (matchesGoldenFile, alchemist), integration_test on devices, testing Riverpod/Bloc, coverage, and fixing flaky tests (pumpAndSettle timeouts, timers pending, network images). Use when writing or reviewing tests, setting up test infrastructure, or debugging failing or flaky tests."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.2.0"
---

**Persona:** You test behaviour through public APIs. That means many fast unit tests, focused widget tests for each screen state, and a few integration tests for critical flows. Each one is deterministic.

## Pyramid

| Type | Tests | Tool | Speed |
| --- | --- | --- | --- |
| Unit | Models, repositories, notifiers/blocs, pure functions | `package:test` / `flutter_test` | ms |
| Widget | One widget/screen with faked dependencies, every state | `testWidgets` | ~100ms |
| Golden | Visual regressions for key components/screens | `matchesGoldenFile` | ~100ms |
| Integration | Critical end-to-end flows on a device/emulator | `integration_test` | seconds+ |

`test/` mirrors `lib/` feature by feature: `lib/features/cart/providers/cart.dart` → `test/features/cart/providers/cart_test.dart`. Test repositories with a fake Retrofit API, providers with overridden repositories, components with plain props, and screens with overridden providers.

## Unit tests

```dart
void main() {
  group("CartState", () {
    test("total sums item prices", () {
      final cart = const CartState().add(item(price: 300)).add(item(price: 200));
      expect(cart.total, 500);
    });

    test("remove returns a new state and leaves the original untouched", () {
      final before = const CartState().add(item(id: "a"));
      final after = before.remove("a");
      expect(after.items, isEmpty);
      expect(before.items, hasLength(1));
    });

    test("changing items returns a new list and leaves the state untouched", () {
      final cart = const CartState().add(item());
      final grown = cart.items.add(item());   // IList: returns a new instance
      expect(cart.items, hasLength(1));
      expect(grown, hasLength(2));
    });
  });
}
```

State transitions are pure functions on immutable values (see `flutter-state-management`), so most logic tests need no mocks, no `setUp`, and no async.

- Use one behaviour per test, named as a sentence: `"returns cached value when offline"`.
- Arrange / act / assert. No logic (loops, ifs) inside tests.

## Fakes and mocks (mocktail)

```dart
class MockProductRepo extends Mock implements ProductRepository {}

final repo = MockProductRepo();
when(() => repo.fetchAll()).thenAnswer((_) async => Ok([p1, p2]));
when(() => repo.fetch(any())).thenAnswer((_) async => const Err(NotFound()));   // results, never thenThrow
// ...
verify(() => repo.fetchAll()).called(1);
```

- Prefer hand-written **fakes** (`FakeProductRepo` with an in-memory list) for repositories you use in many tests. Use **mocks** to verify interactions or to stub one-off errors.
- Call `registerFallbackValue(FakeX())` in `setUpAll` when you use `any()` with custom types.
- Mock at your own boundaries: the repository class (`implements ProductsRepository`, or a mocktail mock), and the Retrofit API in repository tests. Never mock `Dio`, `http.Client`, or Flutter itself, when faking one layer up would do.

## Testing Result values

```dart
class MockAuthApi extends Mock implements AuthApi {}

setUpAll(() => registerFallbackValue(const LoginRequest(email: "", password: "")));

test("login maps 401 to Unauthorized", () async {
  final api = MockAuthApi();
  when(() => api.login(any())).thenThrow(DioException(       // the API is third-party code: it throws
    requestOptions: RequestOptions(),
    type: .badResponse,
    response: Response(requestOptions: RequestOptions(), statusCode: 401),
  ));
  final repo = AuthRepository(api, FakeTokenStore());

  final result = await repo.login(email: "a@b.c", password: "wrong");

  expect(result, isA<Err<User>>().having((r) => r.failure, "failure", isA<Unauthorized>()));
});

test("me returns the user", () async {
  final api = MockAuthApi();
  when(() => api.me()).thenAnswer((_) async => user);
  expect(await AuthRepository(api, FakeTokenStore()).me(), Ok(user));   // Ok has value equality
});
```

Assert on failure **types** with `isA`/`having`, not equality, because failures carry stack traces.

## Async and streams

```dart
test("emits progress", () {
  expect(uploader.progress, emitsInOrder([0.0, 0.5, 1.0, emitsDone]));
});

test("debounces", () {
  fakeAsync((async) {
    search.query("fl");
    async.elapse(const Duration(milliseconds: 300));
    expect(api.calls, 1);
  });
});
```

Use `expectLater` when you need to `await` a stream matcher before continuing.

## Widget tests

**Presentational widgets** are deterministic functions of their props, so test them by pumping values and asserting on callbacks. They need no fakes, no providers, and no blocs:

```dart
testWidgets("FilterChips reports toggles and renders selection", (tester) async {
  Category? toggled;
  await tester.pumpWidget(MaterialApp(
    home: FilterChips(categories: const [books, music], selected: const {books}, onToggle: (c) => toggled = c),
  ));

  expect(tester.widget<FilterChip>(find.widgetWithText(FilterChip, "Books")).selected, isTrue);
  await tester.tap(find.text("Music"));
  expect(toggled, music);
});
```

**Connector widgets** (pages) are tested by overriding the state layer with fixed states:

```dart
testWidgets("shows error and retries", (tester) async {
  final repo = FakeProductRepo(failFirst: true);
  await tester.pumpWidget(MaterialApp(home: ProductsPage(repo: repo)));

  await tester.pump();                          // let the future resolve
  expect(find.text("Something went wrong"), findsOneWidget);

  await tester.tap(find.widgetWithText(FilledButton, "Retry"));
  await tester.pumpAndSettle();
  expect(find.byType(ProductCard), findsNWidgets(2));
});
```

- Wrap the widget in what it needs: `MaterialApp` (theme, directionality, navigator), `ProviderScope` with overrides, or `BlocProvider.value`.
- `pump()` advances one frame. `pump(duration)` advances time. `pumpAndSettle()` pumps until no frames are scheduled, so it **times out on infinite animations** (spinners). Use `pump` with a duration there.
- Use finders in this order of preference: `find.byType`, `find.text`, `find.bySemanticsLabel` (which doubles as a11y coverage), and `find.byKey` as a last resort for ambiguous cases.
- Test every UI state: loading, empty, data, error.
- Use `tester.enterText`, `tester.drag`, and `tester.scrollUntilVisible` for interaction.
- Set the screen size per test with `tester.view.physicalSize` / `devicePixelRatio`, and reset it with `addTearDown(tester.view.reset)`.

## Golden tests

```dart
testWidgets("product card golden", (tester) async {
  await tester.pumpWidget(MaterialApp(theme: AppTheme.light(), home: const ProductCard(product: sample)));
  await expectLater(find.byType(ProductCard), matchesGoldenFile("goldens/product_card_light.png"));
});
```

- Update them with `flutter test --update-goldens`, and review the image diffs in the PR.
- Font rendering differs across OSes, so generate and compare goldens on one platform (usually the CI Linux image). Consider `alchemist`, which renders CI-stable goldens with blocked-out text.
- Cover both light and dark mode, and a large text scale, for key components.

## Integration tests

```dart
// integration_test/checkout_test.dart
void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();
  testWidgets("user can check out", (tester) async {
    app.main();
    await tester.pumpAndSettle();
    // ...
  });
}
```

Run them with `flutter test integration_test` on a device or emulator. Keep them few and point them at a fake or staging backend. Consider `patrol` if you need native interactions (permission dialogs, notifications).

## Flakiness checklist

- **"A Timer is still pending"**: something started a timer or animation that never finished. Dispose it, or advance time with `pump(duration)`.
- **Network images in tests**: they fail by default. Inject an image provider, or use `mocktail_image_network`.
- **Real time / dates / randomness**: widgets never read `DateTime.now()` or `Random()`. The state layer gets them from an injected `Clock` (`package:clock`) or a seeded `Random`, and passes the results down as values.
- **Hidden widget state**: if a test has to tap through a screen just to reach a state, that state is trapped in a `StatefulWidget`. Lift it, and pump the state directly.
- **Shared state**: reset singletons and fakes in `setUp`. No test should depend on another test's order.
- **Undisposed controllers**: `flutter_test`'s leak tracker can flag them. Fix the leak rather than suppressing the warning.

## Coverage

Run `flutter test --coverage` to produce `coverage/lcov.info`, and view it with `genhtml` or an IDE plugin. Aim for full coverage of logic (notifiers, repositories, mappers). Don't chase 100% on widget layout code.
