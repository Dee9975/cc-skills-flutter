---
name: dart-async
description: "Asynchronous Dart with async/await only (never Future.then, catchError, whenComplete, onError) — Future, the event loop and microtasks, Future.wait and record .wait, timeouts, cancellation patterns, Stream (single-subscription vs broadcast), StreamController, async*/yield, StreamSubscription lifecycle, debounce, Completer, and isolates (Isolate.run, compute, long-lived isolates) for CPU-heavy work. Use when writing or reviewing async code, fixing unawaited futures, leaking subscriptions, 'setState() called after dispose()', or UI freezes from heavy computation."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You know Dart runs on a single-threaded event loop. Async code means "don't block the loop" and isolates mean "real parallelism", and you never mix the two up.

## Futures

**Always use `async`/`await`. Never use `Future.then`, `.catchError`, `.whenComplete`, or `.onError`, and don't write callback-chaining extensions on `Future`.** Awaited code reads top to bottom, works with `switch`, `Result.guard`, and `mounted` checks, and keeps stack traces readable.

```dart
// Bad
repo.load().then((user) => show(user)).catchError((e) => log(e)).whenComplete(hideSpinner);

// Good
Future<void> load() async {
  final Result<User> result = await repo.load();         // Result.guard inside the repository
  switch (result) {
    case Ok(:final value):
      show(value);
    case Err(:final failure):
      log(failure);
  }
  hideSpinner();
}
```

| Instead of | Write |
| --- | --- |
| `f.then((v) => g(v))` | `final v = await f; g(v);` |
| `f.catchError(...)` / `f.onError(...)` | `await Result.guard(f)` + `switch` (see `dart-error-handling`) |
| `f.whenComplete(cleanup)` | `await` the work, then call `cleanup()` on the next line. Results don't throw, so it always runs |
| `Future.delayed(d).then((_) => x())` | `await Future<void>.delayed(d); x();` |
| `.then` to fire and forget | `unawaited(doWork());`, where `doWork` is an `async` function |

Static combinators that you `await` are fine: `Future.wait`, the record `.wait`, `Future.any`, and `.timeout(...)`.


- Always `await`, return, or explicitly `unawaited(...)` (from `dart:async`) a Future. Enable the `unawaited_futures` and `discarded_futures` lints. A dropped Future swallows its errors.
- Mark functions `async` only if they `await`. Return `Future<void>`, never `void`, from async functions (except overrides that require `void`, like `initState`).
- Run independent work concurrently:

```dart
// Sequential: total time = a + b
final User user = await api.user(id);
final List<Post> posts = await api.posts(id);

// Concurrent with typed results (Dart 3 record .wait)
final (user, posts) = await (api.user(id), api.posts(id)).wait;

// Homogeneous list
final List<User> results = await Future.wait(ids.map(api.user));
```

- Add timeouts at I/O boundaries: `fetch().timeout(const Duration(seconds: 10))` inside `Result.guard`, which maps the `TimeoutException` to `TimeoutFailure`.
- Futures can't be cancelled. To make work cancellable, pass a token (e.g. dio's `CancelToken`), check a flag between steps, or use `CancelableOperation` from `package:async`.

## Async gaps in Flutter

Async work belongs in the state layer (notifier, bloc, view model), not in widgets. A widget callback only forwards the intent (`onPressed: notifier.save`). The owner awaits, updates immutable state, and the UI reacts. Navigation after success happens in a listener (`ref.listen`, `BlocListener`) that reacts to the new state.

When a widget callback genuinely has to await (for example, showing a dialog and acting on its result), the widget may have been disposed after the `await`:

```dart
onPressed: () async {
  final bool? confirmed = await showDialog<bool>(context: context, builder: (_) => const ConfirmDialog());
  if (!context.mounted || confirmed != true) return;
  notifier.delete(item.id);           // hand the intent to the owner
},
```

After an `await` inside a state owner, check `ref.mounted` (Riverpod 3) or `isClosed` (Bloc) before updating state. Enable the `use_build_context_synchronously` lint.

## Streams

- **Single-subscription** streams (file reads, HTTP bodies) allow only one listener. **Broadcast** streams (`StreamController.broadcast()`) allow many, but drop events when nobody's listening.
- Every `listen` returns a `StreamSubscription` that you must `cancel()`, usually in `dispose`. In widgets, prefer `StreamBuilder`, or your state library's stream support, which manage subscriptions for you.
- Close every `StreamController` you create (`await controller.close()`).
- Generate streams with `async*`:

```dart
Stream<int> countdown(int from) async* {
  for (int i = from; i >= 0; i--) {
    yield i;
    await Future<void>.delayed(const Duration(seconds: 1));
  }
}
```

- Use `await for` only when the stream ends. For infinite streams, `listen` and cancel the subscription.
- Transform streams with `map`, `where`, `asyncMap`, `distinct`. For debounce/throttle, use `package:stream_transform` or `rxdart` rather than hand-rolled timers.

## Completer

Use `Completer<T>` only to bridge callback APIs into Futures. Complete it exactly once, and check `isCompleted` if callbacks can fire more than once.

## Errors

- Wrap fallible futures in `Result.guard(future)` (see `dart-error-handling`) instead of `try`/`catch` around `await`. A Future that nobody awaits reports its error to the zone as unhandled.
- Timeouts: `Result.guard(fetch().timeout(const Duration(seconds: 10)))` yields `Err(TimeoutFailure())`.
- Stream errors go to `onError` in `listen`, or are thrown inside `await for`. Decide whether an error should cancel the subscription (`cancelOnError`).
- See `dart-error-handling` for global handlers (`PlatformDispatcher.instance.onError`).

## Isolates

Async does **not** make CPU work parallel. Anything over a few milliseconds (parsing a large JSON payload, image processing, crypto) blocks frames on the UI isolate.

```dart
// One-shot work (Dart 2.19+). Also works in Flutter.
final Map<String, dynamic> data = await Isolate.run(() => jsonDecode(hugeString) as Map<String, dynamic>);

// Flutter's compute() is equivalent and also works on web (it runs on the main thread there)
final List<User> parsed = await compute(parseUsers, body);
```

- The closure passed to `Isolate.run` must only capture sendable values. Avoid capturing `this` in a widget or a class that holds a `BuildContext`, controllers, or sockets. Use a top-level or static function when unsure.
- For repeated work, spawn a long-lived isolate with `Isolate.spawn` + `ReceivePort`/`SendPort`, and close the ports when done.
- Isolates don't share memory. Messages are copied, except `TransferableTypedData` and objects passed through `Isolate.exit`.
- Web has no isolates (use web workers through interop, or accept main-thread `compute`).

## Review checklist

- [ ] No dropped Futures (lints on; deliberate fire-and-forget wrapped in `unawaited`)
- [ ] Independent awaits run concurrently
- [ ] `mounted` / `context.mounted` checked after every await that touches context or state
- [ ] Every subscription cancelled, every controller closed
- [ ] Heavy CPU work moved to an isolate
