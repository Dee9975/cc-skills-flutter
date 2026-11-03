---
name: dart-networking
description: "HTTP networking in Dart and Flutter — choosing package:http vs dio, a single configured API client, base URLs and timeouts, interceptors for auth tokens, refresh-token flows with request queuing, retries with backoff, cancellation (CancelToken), mapping DioException/HTTP status codes to domain failures, pagination, file upload/download with progress, WebSockets, caching, offline handling, TLS and certificate pinning, and mocking HTTP in tests. Use when building an API client, adding auth headers, handling network errors, or reviewing data-layer code."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.2.0"
---

**Persona:** You build one well-configured client per backend. Every request has a timeout, every failure maps to a typed domain error, and no widget ever sees a status code.

## http or dio

- **`package:http`**: small, official, fine for a few simple calls. Inject a `Client` so you can test with `MockClient`.
- **`dio`**: interceptors, cancellation, progress, `FormData`, and easier error typing. The usual choice for real apps.
- Don't use both for the same backend.

## The client

```dart
Dio createDio({required String baseUrl, required TokenStore tokens}) {
  final dio = Dio(BaseOptions(
    baseUrl: baseUrl,
    connectTimeout: const Duration(seconds: 10),
    receiveTimeout: const Duration(seconds: 20),
    headers: {"Accept": "application/json"},
  ));
  dio.interceptors.addAll([
    AuthInterceptor(tokens, dio),
    if (kDebugMode) LogInterceptor(requestBody: true, responseBody: true),
  ]);
  return dio;
}
```

- Create it once and inject it (Riverpod provider, `RepositoryProvider`, constructor). Never construct `Dio()` per request or inside widgets.
- The base URL comes from the environment config (`--dart-define-from-file`), never hard-coded.

## Auth and token refresh

```dart
class AuthInterceptor extends QueuedInterceptor {   // queues requests while refreshing
  AuthInterceptor(this._tokens, this._dio);
  final TokenStore _tokens;
  final Dio _dio;

  @override
  Future<void> onRequest(RequestOptions o, RequestInterceptorHandler h) async {
    final token = await _tokens.access();
    if (token case final t?) o.headers["Authorization"] = "Bearer $t";
    h.next(o);
  }

  @override
  Future<void> onError(DioException e, ErrorInterceptorHandler h) async {
    if (e.response?.statusCode != 401 || e.requestOptions.extra["retried"] == true) {
      return h.next(e);
    }
    try {
      await _tokens.refresh();   // must use a separate Dio without this interceptor
      final retry = e.requestOptions..extra["retried"] = true;
      retry.headers["Authorization"] = "Bearer ${await _tokens.access()}";
      h.resolve(await _dio.fetch(retry));
    } catch (_) {
      await _tokens.clear();     // forces logout via auth state
      h.next(e);
    }
  }
}
```

Store tokens in secure storage (`flutter_secure_storage`), not in `SharedPreferences`.

## Error mapping

Do this in the repository or service, so the rest of the app sees domain failures (see `dart-error-handling`):

```dart
AppFailure mapDioError(DioException e) => switch (e.type) {
  DioExceptionType.connectionTimeout ||
  DioExceptionType.receiveTimeout ||
  DioExceptionType.sendTimeout => const TimeoutFailure(),
  DioExceptionType.connectionError => const Offline(),
  DioExceptionType.cancel => const Cancelled(),
  DioExceptionType.badResponse => switch (e.response?.statusCode) {
      401 => const Unauthorized(),
      404 => const NotFound(),
      final code? when code >= 500 => const ServerFailure("Server error"),
      _ => ServerFailure(_messageFrom(e.response?.data)),
    },
  DioExceptionType.badCertificate || DioExceptionType.unknown => const UnknownFailure(),
};   // exhaustive over the enum: no `_`, so a new dio type is a compile error
```

## Requests

```dart
Future<List<Product>> fetchProducts({int page = 1, CancelToken? cancel}) async {
  final res = await _dio.get<List<dynamic>>(
    "/products",
    queryParameters: {"page": page, "limit": 20},
    cancelToken: cancel,
  );
  return res.data!.map((j) => Product.fromJson(j as Map<String, dynamic>)).toList();
}
```

- Parse responses into typed models immediately (see `dart-json-serialization`). Move large payloads to `Isolate.run`.
- Cancel in-flight requests when the screen or provider is disposed (`ref.onDispose(cancel.cancel)`).
- Retry **only idempotent** requests (GET, PUT, DELETE), with exponential backoff and jitter (e.g. `dio_smart_retry`), and never on 4xx.
- Pagination: track `page`/`cursor` and `hasMore` in state. Load the next page when the list nears its end, and ignore duplicate triggers while a load is in flight.

## Uploads and downloads

```dart
await _dio.post("/avatar",
  data: FormData.fromMap({"file": await MultipartFile.fromFile(path, filename: "avatar.jpg")}),
  onSendProgress: (sent, total) => progress.value = sent / total,
);
await _dio.download(url, savePath, onReceiveProgress: ...);
```

## WebSockets

Use `web_socket_channel`. Wrap the channel in a service that exposes a typed `Stream`, reconnects with backoff, and closes the sink on dispose.

## Security

- Use HTTPS only. Android blocks cleartext by default, and iOS ATS does too, so don't disable either.
- Certificate pinning (for high-security apps): with dio, set `IOHttpClientAdapter(createHttpClient: ...)` with a pinned `SecurityContext`, or use `badCertificateCallback` comparing the certificate's SHA-256. Plan for certificate rotation.
- Never log `Authorization` headers or response bodies with PII in release builds.

## Testing

- `package:http`: inject `MockClient((req) async => Response(jsonEncode(body), 200))`.
- dio: use `http_mock_adapter` (`DioAdapter`), or fake the repository interface one layer up. That's usually simpler and better.
