---
name: dart-networking
description: "HTTP networking in Dart and Flutter — dio with Retrofit-generated API clients (@RestApi, @GET/@POST, @Path/@Query/@Body, retrofit_generator) in each feature's api/ folder, a single configured Dio, base URLs and timeouts, interceptors for auth tokens, refresh-token flows with request queuing, retries with backoff, cancellation (CancelToken), repositories returning Result via Result.guard, mapping DioException/HTTP status codes to AppFailure, pagination, file upload/download with progress, WebSockets, caching, offline handling, TLS and certificate pinning, and mocking HTTP in tests. Use when building an API client, adding auth headers, handling network errors, or reviewing data-layer code."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.2.0"
---

**Persona:** You build one well-configured client per backend. Every request has a timeout, every call returns a `Result` with a typed `AppFailure`, and no widget ever sees a status code or an exception.

## Stack

- **dio** is the HTTP client: interceptors, cancellation, progress, and typed errors.
- **Retrofit** (`retrofit` + `retrofit_generator`) generates the API clients. Each feature declares its endpoints as an `@RestApi` interface in `features/<feature>/api/` (see `flutter-project-layout`). No hand-written `dio.get(...)` calls for REST endpoints.
- Request and response bodies are immutable freezed / json_serializable DTOs in the feature's `models/`.
- `package:http` only appears in pure-Dart tools or packages that can't depend on dio.

```yaml
dependencies:
  dio: ^5.0.0
  retrofit: ^4.0.0
  json_annotation: ^4.9.0
  freezed_annotation: ^3.0.0
dev_dependencies:
  build_runner: any
  retrofit_generator: any      # pick the version compatible with your json_serializable/freezed generators
  json_serializable: any
  freezed: ^3.0.0
```

## The Dio instance (core/api/dio_provider.dart)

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

- Create it once in `core/api/` (`@Riverpod(keepAlive: true) Dio dio(Ref ref) => createDio(...)`), and hand it to every feature's Retrofit client. Never construct `Dio()` per request or inside a feature.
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
    switch (await Result.guard(_refreshAndRetry(e.requestOptions))) {
      case Ok(:final value):
        h.resolve(value);
      case Err():
        await _tokens.clear();   // forces logout via auth state
        h.next(e);
    }
  }

  Future<Response<dynamic>> _refreshAndRetry(RequestOptions original) async {
    await _tokens.refresh();     // must use a separate Dio without this interceptor
    final retry = original..extra["retried"] = true;
    retry.headers["Authorization"] = "Bearer ${await _tokens.access()}";
    return _dio.fetch(retry);
  }
}
```

Store tokens in secure storage (`flutter_secure_storage`), not in `SharedPreferences`.

## Error mapping

`AppFailure.from` (in `core/result/`, see `dart-error-handling`) calls this for every `DioException` that `Result.guard` catches, so repositories never map errors by hand:

```dart
AppFailure mapDioError(DioException e, StackTrace st) => switch (e.type) {
  DioExceptionType.connectionTimeout ||
  DioExceptionType.receiveTimeout ||
  DioExceptionType.sendTimeout => TimeoutFailure(st),
  DioExceptionType.connectionError => Offline(st),
  DioExceptionType.cancel => Cancelled(st),
  DioExceptionType.badResponse => switch (e.response?.statusCode) {
      401 => Unauthorized(st),
      404 => NotFound(st),
      final code? when code >= 500 => ServerFailure(code, "Server error", st),
      final code => ServerFailure(code, _messageFrom(e.response?.data), st),
    },
  DioExceptionType.badCertificate || DioExceptionType.unknown => UnknownFailure(e, st),
};   // exhaustive over the enum: no `_`, so a new dio type is a compile error
```

## Retrofit API clients

```dart
// features/products/api/products_api.dart
import "package:dio/dio.dart";
import "package:retrofit/retrofit.dart";

import "../models/product_dto.dart";
import "../models/create_product_dto.dart";

part "products_api.g.dart";

@RestApi()
abstract class ProductsApi {
  factory ProductsApi(Dio dio) = _ProductsApi;   // baseUrl comes from the shared Dio

  @GET("/products")
  Future<List<ProductDto>> list({
    @Query("page") int page = 1,
    @Query("limit") int limit = 20,
    @CancelRequest() CancelToken? cancelToken,
  });

  @GET("/products/{id}")
  Future<ProductDto> byId(@Path("id") String id);

  @POST("/products")
  Future<ProductDto> create(@Body() CreateProductDto body);

  @DELETE("/products/{id}")
  Future<void> delete(@Path("id") String id);

  @MultiPart()
  @POST("/products/{id}/image")
  Future<void> uploadImage(
    @Path("id") String id,
    @Part(name: "file") MultipartFile file,
    @SendProgress() ProgressCallback? onSendProgress,
  );
}
```

- Run `dart run build_runner build -d` to generate `products_api.g.dart`. Never edit generated files.
- The interface holds only endpoint declarations. The feature's repository wraps every call in `Result.guard` (see `dart-error-handling`) and maps DTOs to domain models:

```dart
// features/products/repositories/products_repository.dart
final class ProductsRepository {
  const ProductsRepository(this._api);
  final ProductsApi _api;

  Future<Result<List<Product>>> page(int page, {CancelToken? cancel}) async {
    final result = await Result.guard(_api.list(page: page, cancelToken: cancel));
    return result.map((dtos) => List.unmodifiable(dtos.map((d) => d.toDomain())));
  }

  Future<Result<Product>> create(CreateProductDto body) async {
    final result = await Result.guard(_api.create(body));
    return result.map((dto) => dto.toDomain());
  }
}
```

- Use `@Headers({...})` / `@Header("X-Foo")` for per-endpoint headers. Auth headers come from the shared interceptor, never from the endpoint.
- Use `HttpResponse<T>` as the return type only when you need status codes or response headers.
- Move large payload parsing to an isolate (see `dart-json-serialization`). Retrofit supports a custom `Parser` (`@RestApi(parser: Parser.FlutterCompute)`) for that.
- Cancel in-flight requests when the screen or provider is disposed (`ref.onDispose(cancel.cancel)`).
- Retry **only idempotent** requests (GET, PUT, DELETE), with exponential backoff and jitter (e.g. `dio_smart_retry`), and never on 4xx.
- Pagination: track `page`/`cursor` and `hasMore` in state. Load the next page when the list nears its end, and ignore duplicate triggers while a load is in flight.

## Uploads and downloads

- Declare uploads in the Retrofit interface with `@MultiPart()`, `@Part()`, and `@SendProgress()`, as above. Report progress into the owning notifier's state, never into widget state.
- For file downloads to disk, call the shared Dio's `download(url, savePath, onReceiveProgress: ...)` from the repository. That's the one place a direct Dio call is expected.

## WebSockets

Use `web_socket_channel`. Wrap the channel in a service that exposes a typed `Stream`, reconnects with backoff, and closes the sink on dispose.

## Security

- Use HTTPS only. Android blocks cleartext by default, and iOS ATS does too, so don't disable either.
- Certificate pinning (for high-security apps): with dio, set `IOHttpClientAdapter(createHttpClient: ...)` with a pinned `SecurityContext`, or use `badCertificateCallback` comparing the certificate's SHA-256. Plan for certificate rotation.
- Never log `Authorization` headers or response bodies with PII in release builds.

## Testing

- Repositories: construct them with a fake implementation of the Retrofit interface (`class FakeProductsApi implements ProductsApi`), or a mocktail mock. No HTTP involved.
- Retrofit clients themselves: test them against `http_mock_adapter` (`DioAdapter`) only when the serialization is tricky.
- Everything above repositories overrides the repository provider.
