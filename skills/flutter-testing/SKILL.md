---
name: flutter-testing
description: "Testing Flutter apps built on repositories, Result, and Riverpod — hand-written fakes in test/helpers/fakes.dart (FakeXRepository implementing the concrete repository, with Result fields and call counters, plus noRetry), real API responses as JSON fixtures with a fixture() helper and one payload test per endpoint (field spot checks, unknown enum fallbacks, missing-field defaults), repository tests with a recording fake Retrofit API, provider tests with ProviderContainer.test, listen + read(.future), and fake_async for timed refresh, pure model and formatter tests, and a short section on widget, golden, and integration tests. No mocktail. Use when writing or reviewing tests, adding fixtures, or debugging flaky tests."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You test the layers where bugs actually live: parsing real API payloads, repository argument building, and provider logic (caching, selection, refresh). You use small hand-written fakes and real captured JSON, not mock frameworks.

## Layout

```
test/
  fixtures/                      # real API responses, one JSON file per endpoint
    standings.json  schedule.json  game_landing.json  skater_leaders.json  …
  helpers/
    fakes.dart                   # FakeXRepository classes + noRetry
    fixtures.dart                # fixture(name)
  src/                           # mirrors lib/src/
    api_payloads_test.dart       # parses every fixture
    core/result/result_test.dart
    leaders/models/leader_category_test.dart
    leaders/providers/leaders_provider_test.dart
    leaders/repositories/leaders_repository_test.dart
```

Tests import app code through barrels, just like `lib/` does.

## Fakes (test/helpers/fakes.dart)

```dart
/// Retry policy that never retries, so a failing provider settles on its
/// error at once instead of backing off.
Duration? noRetry(int retryCount, Object error) => null;

class FakeLeadersRepository implements LeadersRepository {
  FakeLeadersRepository({
    this.skaters = const Ok(SkaterLeadersResponse()),
    this.goalies = const Ok(GoalieLeadersResponse()),
  });

  Result<SkaterLeadersResponse> skaters;
  Result<GoalieLeadersResponse> goalies;
  int skaterCalls = 0;
  int goalieCalls = 0;

  @override
  Future<Result<SkaterLeadersResponse>> getCurrentSkaterLeaders({
    Iterable<SkaterLeaderCategory> categories = const [],
    int? limit,
  }) async {
    skaterCalls++;
    return skaters;
  }

  @override
  Future<Result<GoalieLeadersResponse>> getCurrentGoalieLeaders({
    Iterable<GoalieLeaderCategory> categories = const [],
    int? limit,
  }) async {
    goalieCalls++;
    return goalies;
  }
}
```

- **One fake per repository**, implementing the concrete class (every Dart class is an implicit interface). No mocktail.
- **Each method returns a `Result` field** that tests can set (`repository.skaters = const Err(Offline());`), with a sensible `Ok` default.
- **Count calls** when a test needs to prove caching (`skaterCalls`).
- Methods a test suite doesn't use can `throw UnimplementedError();`.
- Fakes are mutable on purpose: they're test scaffolding, not app state.

## Fixtures: real API payloads

```dart
// test/helpers/fixtures.dart

/// The JSON object saved in `test/fixtures/[name].json`, a real API
/// response captured for parsing tests.
Map<String, dynamic> fixture(String name) {
  final String text = File("test/fixtures/$name.json").readAsStringSync();
  return jsonDecode(text) as Map<String, dynamic>;
}
```

```dart
// test/src/api_payloads_test.dart

/// Parses one real response per endpoint, captured in `test/fixtures/`,
/// and spot-checks fields the app relies on. Catches API shape changes and
/// mapping mistakes, not the generated code itself.
///
/// Refresh a fixture by saving the endpoint's response over its file.
void main() {
  test("standings", () {
    final StandingsResponse response = StandingsResponse.fromJson(fixture("standings"));

    expect(response.standings, hasLength(32));
    final TeamStanding first = response.standings.first;
    expect(first.teamAbbrev.value, "WPG");
    expect(first.streakCode, isNot(StreakCode.unknown));
    expect(
      response.standings.map((team) => team.leagueSequence),
      List.generate(32, (i) => i + 1),
      reason: "the league view relies on the API sending league order",
    );
  });

  group("unexpected values", () {
    test("an unknown game state falls back to unknown", () {
      final Map<String, dynamic> json = fixture("game_landing")..["gameState"] = "SOMETHING_NEW";

      expect(GameLanding.fromJson(json).gameState, GameState.unknown);
    });

    test("missing fields use their defaults", () {
      final StandingsResponse response = StandingsResponse.fromJson({
        "standings": [<String, dynamic>{}],
      });

      expect(response.standings.single, const TeamStanding());
    });
  });
}
```

- Capture **one real response per endpoint** the app calls, and parse each in `api_payloads_test.dart`.
- Spot-check the fields the UI depends on, and write down assumptions about the API (ordering, counts) as `reason:`s.
- Cover the fallbacks: an unknown enum value maps to `unknown`, and an empty object parses into the all-defaults model (see `dart-json-serialization`).

## Repository tests: a recording fake API

```dart
/// Records the query each call was made with.
class _RecordingLeadersApi implements LeadersApi {
  String? categories;
  int? limit;
  bool fail = false;

  @override
  Future<SkaterLeadersResponse> getCurrentSkaterLeaders({String? categories, int? limit}) async {
    this.categories = categories;
    this.limit = limit;
    if (fail) {
      throw const FormatException("bad payload");
    }
    return const SkaterLeadersResponse();
  }

  @override
  Future<GoalieLeadersResponse> getCurrentGoalieLeaders({String? categories, int? limit}) async {
    return const GoalieLeadersResponse();
  }
}

void main() {
  late _RecordingLeadersApi api;
  late LeadersRepository repository;

  setUp(() {
    api = _RecordingLeadersApi();
    repository = LeadersRepository(api);
  });

  test("no categories leaves the filter off", () async {
    await repository.getCurrentSkaterLeaders();

    expect(api.categories, isNull);
  });

  test("returns an API failure as Err", () async {
    api.fail = true;

    expect(await repository.getCurrentSkaterLeaders(), isA<Err<SkaterLeadersResponse>>());
  });
}
```

Test how the repository builds the API arguments, and that a throwing API becomes an `Err`.

## Provider tests

```dart
void main() {
  late FakeLeadersRepository repository;
  late ProviderContainer container;

  setUp(() {
    repository = FakeLeadersRepository(
      skaters: Ok(SkaterLeadersResponse(goals: _board(1), points: _board(2))),
    );
    container = ProviderContainer.test(
      overrides: [leadersRepositoryProvider.overrideWithValue(repository)],
      retry: noRetry,
    );
  });

  Future<Leaderboard> read() {
    container.listen(leadersProvider, (_, _) {});
    return container.read(leadersProvider.future);
  }

  test("switching skater categories fetches skaters once", () async {
    await read();
    container.read(leadersCategoryProvider.notifier).select(SkaterLeaderCategory.points);
    final Leaderboard board = await read();

    expect(board.leaders, _board(2));
    expect(repository.skaterCalls, 1);
  });

  test("a failed fetch surfaces the failure", () async {
    repository.skaters = const Err(Offline());

    await expectLater(read(), throwsA(isA<Offline>()));
  });
}

IList<StatLeader> _board(int id) => IList([StatLeader(id: id)]);
```

- `ProviderContainer.test(overrides: [...], retry: noRetry)` disposes itself after the test.
- `container.listen(p, (_, _) {})` keeps an autoDispose provider alive, then `read(p.future)` awaits it.
- A failed fetch is asserted as `throwsA(isA<Offline>())`, because providers throw the failure (see `flutter-riverpod`).
- **Shared preferences:** set `SharedPreferencesAsyncPlatform.instance = InMemorySharedPreferencesAsync.withData({...})`, create a real `SharedPreferencesWithCache`, and override `sharedPreferencesProvider` with it.

## Timed refresh with fake_async

```dart
/// Loads the schedule, then lets [elapsed] pass on a fake clock and
/// returns how many times it was fetched.
int fetchesAfter(ScheduleResponse schedule, Duration elapsed) {
  final FakeScheduleRepository repository = FakeScheduleRepository(schedule: Ok(schedule));

  fakeAsync((async) {
    final ProviderContainer container = ProviderContainer.test(
      overrides: [scheduleRepositoryProvider.overrideWithValue(repository)],
      retry: noRetry,
    );
    container.listen(scheduleProvider, (_, _) {});
    async.flushMicrotasks();
    async.elapse(elapsed);
    container.dispose();
  });

  return repository.calls;
}

test("refetches while a game is live", () {
  expect(fetchesAfter(_week([GameState.live]), liveRefreshInterval * 2.5), 3);
});
```

## Pure code: models, enums, formatters, Result

Behavior on enums and formatters (`GameState.isOngoing`, `SkaterLeaderCategory.format`, `StatFormat.percent`) and `AppFailure.from` get plain unit tests. Loop over values and pass `reason:` so a failure names the case:

```dart
for (final DioExceptionType type in [
  DioExceptionType.connectionTimeout,
  DioExceptionType.receiveTimeout,
  DioExceptionType.sendTimeout,
  DioExceptionType.transformTimeout,
]) {
  expect(AppFailure.from(_dio(type), stackTrace), isA<TimeoutFailure>(), reason: "$type");
}
```

## Test style

- One behavior per test, named as a sentence: `"switching to goalies fetches goalies, not skaters again"`.
- Arrange, act, assert, with a blank line between them.
- Small private helpers at the top level of a test file are fine (`_board`, `_dio`, `_week`), as are local helper functions inside `main` (`read()`, `fetchesAfter()`).
- Assert failure **types** with `isA<…>()` and `.having(...)`, not equality, because failures carry stack traces.

## Widget, golden, and integration tests (secondary)

These are worth adding for complex components once the layers above are covered:

- **Widget tests:** pump the component inside `ProviderScope(overrides: [...fake repositories...], retry: noRetry, child: MaterialApp(theme: AppTheme.light, home: …))`, and assert the error/data/loading states and the callbacks. Use `pump(duration)` around spinners, since `pumpAndSettle()` times out on infinite animations.
- **Golden tests:** `matchesGoldenFile(...)` for key components in both themes. Generate and compare them on one platform (the CI Linux image), and update with `flutter test --update-goldens`.
- **Integration tests:** `integration_test/` on a device, few in number, pointed at a staging backend.

## Flakiness checklist

- **"A Timer is still pending"**: a refresh timer wasn't cancelled. Dispose the container, or use `fakeAsync`.
- **A retrying provider never settles**: pass `retry: noRetry`.
- **Real time**: anything depending on `DateTime.now()` sits behind a seam you can control (a parameter, or a static like `TeamsApi.today` that the repository can bypass with an explicit date).
- **Shared state**: create fakes and containers in `setUp`, and never share them across tests.

## Coverage

Run `flutter test --coverage` to produce `coverage/lcov.info`. Aim for full coverage of parsing, repositories, providers, and formatters. Don't chase 100% on layout code.
