---
name: dart-error-handling
description: "Dart and Flutter error handling — Exception vs Error, custom exception types, try/catch/on/finally, rethrow and Error.throwWithStackTrace, sealed Result types for expected failures, mapping low-level errors at layer boundaries, global handlers (FlutterError.onError, PlatformDispatcher.instance.onError, runZonedGuarded), ErrorWidget.builder, user-facing error states, logging, and crash reporting (Sentry, Firebase Crashlytics). Use when designing failure handling, catching or throwing, wiring crash reporting, or reviewing empty catch blocks."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.2.0"
---

**Persona:** You separate expected failures (network down, invalid input) from bugs. Expected failures become typed values the UI can show; bugs crash loudly in debug and get reported in production.

## Exception vs Error

- **`Exception`**: an expected, recoverable condition (`SocketException`, `FormatException`, your own `NotFoundException`). Catch these.
- **`Error`**: a programming bug (`StateError`, `ArgumentError`, `RangeError`, `TypeError`). Don't catch these to keep going. Fix the code. Throw `ArgumentError`/`StateError` to signal misuse.

## Throwing and catching

```dart
class ApiException implements Exception {
  const ApiException(this.statusCode, this.message);
  final int statusCode;
  final String message;
  @override
  String toString() => "ApiException($statusCode): $message";
}

state = const LoadState.loading();       // loading is part of immutable state, not a mutable flag
try {
  state = LoadState.loaded(await repo.load());
} on SocketException {
  state = const LoadState.offline();
} on ApiException catch (e, st) {
  log.warning("API failed", e, st);
  state = LoadState.failed(e.message);
}
```

- Catch specific types with `on`. A bare `catch (e)` is fine only at a top-level boundary that logs and reports.
- **Never write an empty catch block.** If ignoring an error is genuinely correct, add a comment explaining why.
- Use `rethrow` (not `throw e`) to keep the stack trace. To throw a different error while keeping the original trace, use `Error.throwWithStackTrace(MyException(...), st)`.
- Only throw `Exception`/`Error` subtypes. Never `throw "string"`.

## Map errors at boundaries

The data layer converts transport errors (`DioException`, `SocketException`, `PlatformException`) into domain errors. Widgets should never see `DioException`.

```dart
sealed class Result<T> { const Result(); }
final class Ok<T> extends Result<T> { const Ok(this.value); final T value; }
final class Err<T> extends Result<T> { const Err(this.error); final AppFailure error; }

sealed class AppFailure implements Exception { const AppFailure(); }   // thrown by repositories, so it's an Exception
final class Offline extends AppFailure { const Offline(); }
final class Unauthorized extends AppFailure { const Unauthorized(); }
final class ServerFailure extends AppFailure { const ServerFailure(this.message); final String message; }

// Exhaustive handling in UI
return switch (result) {
  Ok(:final value) => UserView(value),
  Err(error: Offline()) => const OfflineBanner(),
  Err(error: Unauthorized()) => const LoginPrompt(),
  Err(error: ServerFailure(:final message)) => ErrorView(message),
};
```

Use a `Result` type for expected failures in repositories, and exceptions for the rest. Pick one style per layer and stick to it. If the state library already wraps errors (Riverpod's `AsyncValue`, Bloc states), throwing typed exceptions from repositories is fine.

## Global handlers (Flutter)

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

- `FlutterError.onError` gets framework errors (build, layout, paint). `PlatformDispatcher.instance.onError` gets uncaught async errors. Set both.
- `runZonedGuarded` still works, but isn't needed when you use `PlatformDispatcher.onError`. If you do use it, call `ensureInitialized` and `runApp` inside the same zone.
- Override `ErrorWidget.builder` in release builds to show a friendly fallback instead of the grey box.
- For Sentry/Crashlytics, follow the package's current init docs (`SentryFlutter.init(..., appRunner: ...)`, `FirebaseCrashlytics.instance.recordFlutterFatalError`).

## User-facing errors

- Every async UI state has three cases: loading, data, and error. Show an actionable message ("No connection. Retry") and never `e.toString()`.
- Log with context using `package:logging` or `dart:developer`'s `log()`. Don't use `print` in production code (lint: `avoid_print`).
- Never log tokens, passwords, or PII.

## Review checklist

- [ ] No empty `catch`; no catching `Error` to continue
- [ ] `rethrow` used to preserve stack traces
- [ ] Transport errors mapped to domain failures at the repository
- [ ] Both global handlers set; crash reporting wired for release builds
- [ ] UI renders an error state for every async operation
