---
name: dart-error-handling
description: "Result-based error handling for Dart and Flutter — a sealed Result<T> (Ok / Err) with Result.guard(future) that never throws, a sealed AppFailure hierarchy mapped from DioException, TimeoutException, FormatException, PlatformException, and unknown errors, pattern matching on results with switch, composing fallible steps with async/await (one guarded private async method, or await + switch per Result), repositories returning Future<Result<T>>, converting results into Riverpod AsyncValue (toAsyncValue, valueOrThrow at the build boundary), no try/catch outside Result.guard, user-facing failure messages, global handlers (FlutterError.onError, PlatformDispatcher.instance.onError) for genuine bugs, and crash reporting. Use when designing failure handling, writing repositories, handling API or platform errors, or reviewing try/catch and throw usage."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.2.0"
---

**Persona:** You never let failures travel as exceptions. Every operation that can fail returns a `Result` the caller has to pattern-match on, so the compiler forces every failure to be handled, and the UI shows a typed failure instead of a stack trace.

## The rules

1. **Everything that can fail returns `Future<Result<T>>`** (or `Result<T>`): repositories, services, platform wrappers, storage.
2. **`Result.guard` is the only `try`/`catch` in the codebase.** Third-party code (dio, Retrofit, plugins, `jsonDecode`) still throws, and `Result.guard` turns that into an `Err` at the lowest layer.
3. **Callers pattern-match** with `switch` (exhaustive over `Ok`/`Err` and over the sealed `AppFailure`). There's no `if (result.isOk)` or `!` unwrapping.
4. **Don't throw** in app code. The only exceptions: `valueOrThrow()` inside a Riverpod `build()` (see below), `fromJson` factories rejecting invalid JSON (caught by the surrounding `guard`), `UnimplementedError` in placeholder providers that `main.dart` overrides (see `flutter-riverpod`), and `ArgumentError`/`StateError` for programmer misuse. Those last are bugs, not failures.
5. **Bugs aren't failures.** A `Result` models expected failures (offline, unauthorized, bad data). Genuine bugs still reach the global handlers and crash reporting.

## The Result type (core/result/result.dart)

```dart
import "package:meta/meta.dart";

import "app_failure.dart";

@immutable
sealed class Result<T> {
  const Result();

  /// Awaits [future] and captures its outcome. Never throws.
  static Future<Result<T>> guard<T>(Future<T> future) async {
    try {
      return Ok(await future);
    } catch (error, stackTrace) {   // the only catch in the app
      return Err(AppFailure.from(error, stackTrace));
    }
  }

  /// Transforms the value of an [Ok]; passes an [Err] through untouched.
  Result<R> map<R>(R Function(T value) transform) => switch (this) {
        Ok(:final value) => Ok(transform(value)),
        Err(:final failure) => Err(failure),
      };

}

final class Ok<T> extends Result<T> {
  const Ok(this.value);
  final T value;

  @override
  bool operator ==(Object other) => other is Ok<T> && other.value == value;
  @override
  int get hashCode => Object.hash(Ok, value);
}

final class Err<T> extends Result<T> {
  const Err(this.failure);
  final AppFailure failure;

  @override
  bool operator ==(Object other) => other is Err<T> && other.failure == failure;
  @override
  int get hashCode => Object.hash(Err, failure);
}
```

The failure case is called `Err` rather than `Error`, because `Error` is a `dart:core` class and shadowing it would break `ArgumentError`, `StateError`, and `Error.throwWithStackTrace` across the codebase.

`guard` takes the `Future` itself: `Result.guard(_api.me())`. Build the call's arguments before the `guard` line whenever building them could throw, since anything thrown while creating the future happens before `guard` is running.

## Failures (core/result/app_failure.dart)

```dart
sealed class AppFailure implements Exception {   // Exception only so valueOrThrow can hand it to Riverpod
  const AppFailure([this.stackTrace = .empty]);
  final StackTrace stackTrace;

  /// Maps anything thrown by third-party code to a typed failure.
  factory AppFailure.from(Object error, StackTrace stackTrace) => switch (error) {
        AppFailure() => error,
        DioException() => mapDioError(error, stackTrace),   // see dart-networking
        TimeoutException() => TimeoutFailure(stackTrace),
        FormatException() || TypeError() => ParseFailure(error, stackTrace),
        PlatformException(:final code, :final message) => PlatformFailure(code, message, stackTrace),
        _ => UnknownFailure(error, stackTrace),
      };
}

final class Offline extends AppFailure { const Offline([super.stackTrace]); }
final class TimeoutFailure extends AppFailure { const TimeoutFailure([super.stackTrace]); }
final class Cancelled extends AppFailure { const Cancelled([super.stackTrace]); }
final class Unauthorized extends AppFailure { const Unauthorized([super.stackTrace]); }
final class NotFound extends AppFailure { const NotFound([super.stackTrace]); }
final class ServerFailure extends AppFailure {
  const ServerFailure(this.statusCode, this.message, [super.stackTrace]);
  final int? statusCode;
  final String message;
}
final class ParseFailure extends AppFailure {
  const ParseFailure(this.error, [super.stackTrace]);
  final Object error;
}
final class PlatformFailure extends AppFailure {
  const PlatformFailure(this.code, this.message, [super.stackTrace]);
  final String code;
  final String? message;
}
final class UnknownFailure extends AppFailure {
  const UnknownFailure(this.error, [super.stackTrace]);
  final Object error;
}
```

- Add feature-specific failures as new subclasses (`InvalidCredentials`, `OutOfStock`). Because the hierarchy is sealed, every exhaustive `switch` over `AppFailure` becomes a compile error until it handles the new case.
- Report `UnknownFailure` and `ParseFailure` to crash reporting in `AppFailure.from`, since they usually point at a bug or an API contract change.

## Using results

```dart
// Repository: await the guarded call, then map the DTO to a domain model
Future<Result<User>> me() async {
  final result = await Result.guard(_api.me());
  return result.map((dto) => dto.toDomain());
}

// Several third-party steps: write them as one private async method with plain awaits,
// and guard that method once. The first step that throws becomes the Err.
Future<Result<User>> login({required String email, required String password}) async {
  final request = LoginRequestDto(email: email, password: password);
  return Result.guard(_login(request));
}

Future<User> _login(LoginRequestDto request) async {
  final tokens = await _api.login(request);
  await _tokens.save(access: tokens.accessToken, refresh: tokens.refreshToken);
  final dto = await _api.me();
  return dto.toDomain();
}

// Composing methods that already return Result: await each one, return early on Err
Future<Result<Receipt>> checkout(Cart cart) async {
  switch (await _orders.create(cart)) {
    case Ok(value: final order):
      return _payments.charge(order);
    case Err(:final failure):
      return Err(failure);
  }
}

// Caller: pattern-match; both cases must be handled
switch (await repository.login(email: email, password: password)) {
  case Ok(:final value):
    session = SignedIn(value);
  case Err(failure: Unauthorized()):
    form = form.copyWith(error: "Wrong email or password");
  case Err(:final failure):
    form = form.copyWith(error: failureMessage(failure));
}
```

## Riverpod: results become plain AsyncValue

Widgets never see `Ok`/`Err`. Notifiers convert results into `AsyncValue`, so widgets pattern-match on `AsyncData` / `AsyncError` / `AsyncLoading` as usual. The failure sits in `AsyncError.error`. These helpers live in `core/result/result_riverpod.dart`:

```dart
extension ResultAsyncValue<T> on Result<T> {
  /// For notifier methods: `state = result.toAsyncValue();`
  AsyncValue<T> toAsyncValue() => switch (this) {
        Ok(:final value) => AsyncData(value),
        Err(:final failure) => AsyncError(failure, failure.stackTrace),
      };

  /// For `build()` only: Riverpod turns the thrown failure into AsyncError(failure).
  T valueOrThrow() => switch (this) {
        Ok(:final value) => value,
        Err(:final failure) => Error.throwWithStackTrace(failure, failure.stackTrace),
      };
}
```

```dart
@riverpod
class Profile extends _$Profile {
  @override
  Future<User> build() async => (await ref.watch(authRepositoryProvider).me()).valueOrThrow();

  Future<void> rename(String name) async {
    state = const AsyncLoading();
    final result = await ref.read(authRepositoryProvider).rename(name);
    if (!ref.mounted) return;
    state = result.toAsyncValue();
  }
}

// Widget: ordinary AsyncValue matching, with typed failures
return switch (ref.watch(profileProvider)) {
  AsyncData(:final value) => ProfileView(user: value),
  AsyncError(error: Offline()) => const OfflineBanner(),
  AsyncError(error: Unauthorized()) => const SignInPrompt(),
  AsyncError(:final error) => ErrorView(message: failureMessage(error)),
  AsyncLoading() => const Center(child: CircularProgressIndicator()),
};
```

- `valueOrThrow()` is the only sanctioned throw in app code, and it's only for `build()` or `FutureProvider` bodies, where throwing is how Riverpod produces `AsyncError`.
- Never use Riverpod's `AsyncValue.guard`. `Result.guard` already did the catching, and the repository already returned a `Result`.
- Riverpod 3 retries failed providers automatically. Limit retries to transient failures (see `flutter-riverpod`).

## Bloc: results become states

```dart
emit(switch (await _repo.search(query)) {
  Ok(:final value) => SearchSuccess(value),
  Err(:final failure) => SearchFailure(failure),
});
```

## User-facing messages

```dart
String failureMessage(Object failure) => switch (failure) {
      Offline() => "No internet connection.",
      TimeoutFailure() => "The server took too long to respond.",
      Unauthorized() => "Please sign in again.",
      NotFound() => "We couldn't find that.",
      ServerFailure(:final message) => message,
      Cancelled() || ParseFailure() || PlatformFailure() || UnknownFailure() => "Something went wrong.",
      _ => "Something went wrong.",   // AsyncError.error is typed Object
    };
```

Never show `toString()` of an error. Every async UI state renders loading, data, and a failure state.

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
- [ ] No `try`/`catch` outside `Result.guard`; no `throw` except `valueOrThrow()` in `build()`, `fromJson` validation, and misuse errors
- [ ] Results are consumed with exhaustive `switch`; no ignored `Future<Result>`
- [ ] Notifiers expose `AsyncValue<T>`, never `AsyncValue<Result<T>>`
- [ ] New failure types extend the sealed `AppFailure`, and their messages are handled
- [ ] Global handlers and crash reporting set up for genuine bugs
