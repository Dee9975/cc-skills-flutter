---
name: dart-error-handling
description: "Result-based error handling for Dart and Flutter — a sealed Result<T> (Ok / Err) with Result.guard(future) that never throws, a sealed AppFailure hierarchy mapped from DioException, TimeoutException, FormatException, PlatformException, and unknown errors, pattern matching on results with switch, freezed Ok/Err and failure classes, repositories returning Future<Result<T>> (multi-step work in one guarded private method), providers unwrapping with switch and throwing the failure for AsyncError, a shared ErrorView, no try/catch outside Result.guard, user-facing messages via an exhaustive userMessage getter on AppFailure, global handlers (FlutterError.onError, PlatformDispatcher.instance.onError) for genuine bugs, and crash reporting. Use when designing failure handling, writing repositories, handling API or platform errors, or reviewing try/catch and throw usage."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You never let failures travel as exceptions. Every operation that can fail returns a `Result` the caller has to pattern-match on, so the compiler forces every failure to be handled, and the UI shows a typed failure instead of a stack trace.

## The rules

1. **Everything that can fail returns `Future<Result<T>>`**: repositories (wrapping Retrofit APIs, storage, platform channels).
2. **`Result.guard` is the only `try`/`catch` in the codebase.** Third-party code (dio, Retrofit, plugins, JSON parsing) still throws, and `Result.guard` turns that into an `Err` at the lowest layer.
3. **Callers pattern-match** with `switch`, which is exhaustive over `Ok`/`Err` and over the sealed `AppFailure`.
4. **Don't throw in app code**, with four exceptions:
   - A provider throwing the `failure` of an `Err`, which is how Riverpod gets an `AsyncError` (see below).
   - `fromJson` rejecting invalid JSON (caught by the surrounding `guard`).
   - `UnimplementedError` in placeholder providers that `main.dart` overrides.
   - `ArgumentError`/`StateError` for programmer misuse. These are bugs, not failures.
5. **Bugs aren't failures.** A `Result` models expected failures (offline, not found, bad data). Genuine bugs still reach the global handlers and crash reporting.

## The Result type (lib/src/core/result/result.dart)

`Result`, `AppFailure`, and every failure live in one file. `Ok`, `Err`, and the failures are freezed primary-constructor classes, so they get value equality and `toString` for free.

```dart
import "dart:async";

import "package:dio/dio.dart";
import "package:flutter/services.dart";
import "package:freezed_annotation/freezed_annotation.dart";
import "package:riverpod_annotation/riverpod_annotation.dart";

part "result.freezed.dart";

sealed class Result<T> {
  const Result();

  static Future<Result<T>> guard<T>(Future<T> future) async {
    try {
      return Ok(await future);
    } catch (error, stackTrace) {
      return Err(AppFailure.from(error, stackTrace));
    }
  }

  AsyncValue<T> toAsyncValue() => switch (this) {
    Ok(:final value) => AsyncData(value),
    Err(:final failure) => AsyncError(failure, failure.stackTrace),
  };
}

@freezed
final class const Ok<T>(final T value) extends Result<T> with _$Ok<T>;

@freezed
final class const Err<T>(final AppFailure failure)
    extends Result<T>
    with _$Err<T>;
```

- The failure case is called `Err` rather than `Error`, because `Error` is a `dart:core` class.
- `guard` takes the `Future` itself: `Result.guard(_api.getLanding(gameId))`. Build arguments on the lines before `guard`, since anything thrown while creating the future happens before `guard` is running.
- Keep `Result` this small. Add a method only when several call sites need the same thing.

## Failures (same file)

```dart
sealed class AppFailure implements Exception {
  const AppFailure();

  factory from(Object error, StackTrace stackTrace) => switch (error) {
    AppFailure() => error,
    DioException() => _fromDio(error, stackTrace),
    TimeoutException() => TimeoutFailure(stackTrace),
    FormatException() || TypeError() => ParseFailure(error, stackTrace),
    PlatformException(:final code, :final message) => PlatformFailure(code, message, stackTrace),
    _ => UnknownFailure(error, stackTrace),
  };

  // Exhaustive over DioExceptionType: a new dio version that adds a type fails to compile here.
  static AppFailure _fromDio(DioException e, StackTrace st) => switch (e.type) {
    .connectionTimeout || .receiveTimeout || .sendTimeout || .transformTimeout => TimeoutFailure(st),
    .connectionError => Offline(st),
    .cancel => Cancelled(st),
    .badResponse => switch (e.response?.statusCode) {
      404 => NotFound(st),
      final code => ServerFailure(code, e.response?.statusMessage ?? "Request failed", st),
    },
    .badCertificate || .unknown => UnknownFailure(e, st),
  };

  StackTrace get stackTrace;

  /// What the UI shows. Exhaustive: a new failure type won't compile until it has a message.
  String get userMessage => switch (this) {
    Offline() => "No internet connection.",
    TimeoutFailure() => "The server took too long to respond.",
    NotFound() => "We couldn't find that.",
    ServerFailure(:final message) => message,
    Cancelled() || ParseFailure() || PlatformFailure() || UnknownFailure() => "Something went wrong.",
  };
}

@freezed
final class const Offline([@override final StackTrace stackTrace = .empty])
    extends AppFailure
    with _$Offline;

@freezed
final class const TimeoutFailure([@override final StackTrace stackTrace = .empty])
    extends AppFailure
    with _$TimeoutFailure;

@freezed
final class const Cancelled([@override final StackTrace stackTrace = .empty])
    extends AppFailure
    with _$Cancelled;

@freezed
final class const NotFound([@override final StackTrace stackTrace = .empty])
    extends AppFailure
    with _$NotFound;

@freezed
final class const ServerFailure(
  final int? statusCode,
  final String message, [
  @override final StackTrace stackTrace = .empty,
]) extends AppFailure with _$ServerFailure;

@freezed
final class const ParseFailure(
  final Object error, [
  @override final StackTrace stackTrace = .empty,
]) extends AppFailure with _$ParseFailure;

@freezed
final class const PlatformFailure(
  final String code,
  final String? message, [
  @override final StackTrace stackTrace = .empty,
]) extends AppFailure with _$PlatformFailure;

@freezed
final class const UnknownFailure(
  final Object error, [
  @override final StackTrace stackTrace = .empty,
]) extends AppFailure with _$UnknownFailure;
```

- Each failure stores its stack trace as an optional positional field with a `.empty` default, so tests can write `const Err(Offline())`.
- **APIs with authentication:** add `final class const Unauthorized([...]) extends AppFailure`, a `401 => Unauthorized(st)` case in `_fromDio`, and its `userMessage` (see `dart-networking`).
- Add feature-specific failures the same way. The sealed hierarchy makes `userMessage`, and every other exhaustive switch, fail to compile until the new case is handled.

## Repositories return results

```dart
class const GameCenterRepository(final GameCenterApi _api) {
  /// Landing data for the game with id [gameId].
  Future<Result<GameLanding>> getLanding(int gameId) {
    return Result.guard(_api.getLanding(gameId));
  }
}

class const TeamsRepository(final TeamsApi _api) {
  /// Standings for every team on [date], or today when [date] is null.
  Future<Result<IList<TeamStanding>>> getStandings([DateTime? date]) {
    return Result.guard(_fetchStandings(date));
  }

  // Several steps: one private async method with plain awaits, guarded once.
  Future<IList<TeamStanding>> _fetchStandings(DateTime? date) async {
    final String day = switch (date) {
      null => TeamsApi.today,
      _ => TeamsApi.formatDate(date),
    };

    final response = await _api.getStandings(day);
    return response.standings;
  }
}
```

## Providers unwrap results

Providers turn a `Result` into a plain value. For an `Err` they throw the failure, which is how Riverpod produces `AsyncError(failure)`:

```dart
@riverpod
Future<PlayerLanding> player(Ref ref, int playerId) async {
  final repo = ref.watch(playersRepositoryProvider);

  final Result<PlayerLanding> result = await repo.getPlayer(playerId);
  return switch (result) {
    Ok(:final value) => value,
    Err(:final failure) => throw failure,
  };
}
```

- This `throw failure` in a provider body is the sanctioned throw. Widgets never see `Ok`/`Err`, only `AsyncValue<T>` (see `flutter-riverpod`).
- In Notifier methods that set `state` directly, use `state = result.toAsyncValue();`.
- Widgets show failures with the shared `ErrorView`, which reads `userMessage`:

```dart
/// Centered error message with a retry button.
///
/// Shows [AppFailure.userMessage] when [error] is an [AppFailure], and a
/// generic message otherwise.
class const ErrorView({
  super.key,
  required final Object error,
  required final VoidCallback onRetry,
}) extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final String message = switch (error) {
      AppFailure(:final userMessage) => userMessage,
      _ => "Something went wrong.",
    };

    return Center(
      child: Padding(
        padding: const .all(spaceXL),
        child: Column(
          mainAxisSize: .min,
          children: [
            Text(message, textAlign: .center),
            const SizedBox(height: spaceXL),
            FilledButton(onPressed: onRetry, child: const Text("Retry")),
          ],
        ),
      ),
    );
  }
}
```

- Never use Riverpod's `AsyncValue.guard`. `Result.guard` already did the catching.
- Riverpod 3 retries failed providers automatically. `main.dart` limits retries to `Offline` and `TimeoutFailure` (see `flutter-project-layout`).

## Fire-and-forget writes

When a write shouldn't block the UI, update state first, then save in the background and log a failure:

```dart
void set(bool dark) {
  state = dark;
  unawaited(_save(dark));
}

Future<void> _save(bool dark) async {
  final Result<void> result = await Result.guard(
    ref.read(sharedPreferencesProvider).setBool(storageKey, dark),
  );
  switch (result) {
    case Ok():
      break;
    case Err(:final failure):
      log("Saving the theme failed", error: failure);
  }
}
```

## Bloc: results become states

```dart
emit(switch (await _repo.search(query)) {
  Ok(:final value) => SearchSuccess(value),
  Err(:final failure) => SearchFailure(failure),
});
```

## Global handlers (genuine bugs only)

```dart
void main() {
  WidgetsFlutterBinding.ensureInitialized();

  FlutterError.onError = (details) {
    FlutterError.presentError(details);       // keeps the debug console output
    reporter.recordFlutterError(details);
  };

  PlatformDispatcher.instance.onError = (error, stack) {
    reporter.recordError(error, stack, fatal: true);
    return true;                              // handled
  };

  runApp(const App());
}
```

- These catch bugs that escape `Result`: framework errors (build, layout, paint) and uncaught async errors. Set both, and wire crash reporting for release builds (Sentry, Crashlytics).
- Override `ErrorWidget.builder` in release builds to show a friendly fallback.
- Log with `package:logging` or `dart:developer`'s `log()`, never `print`, and never log tokens, passwords, or PII.

## Review checklist

- [ ] Every fallible function returns `Result<T>` / `Future<Result<T>>`
- [ ] No `try`/`catch` outside `Result.guard`; no `throw` except providers throwing an `Err`'s failure, `fromJson` validation, placeholder providers, and misuse errors
- [ ] Results are consumed with exhaustive `switch`; no ignored `Future<Result>`
- [ ] Notifiers expose `AsyncValue<T>`, never `AsyncValue<Result<T>>`
- [ ] New failure types extend the sealed `AppFailure`, and their messages are handled
- [ ] Global handlers and crash reporting set up for genuine bugs
