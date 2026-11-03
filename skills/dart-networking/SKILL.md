---
name: dart-networking
description: "HTTP networking in Dart and Flutter — dio with Retrofit-generated API clients (@RestApi, @GET/@POST, @Path/@Query/@Body, retrofit_generator) in each feature's api/ folder, token-based authentication through a Dio QueuedInterceptor (attach, single-flight refresh on 401 via a separate plain Dio, public endpoints via @Extra, secure token storage, session expiry), a single configured Dio, base URLs and timeouts, interceptors for auth tokens, refresh-token flows with request queuing, retries with backoff, cancellation (CancelToken), repositories returning Result via Result.guard, mapping DioException/HTTP status codes to AppFailure, pagination, file upload/download with progress, WebSockets, caching, offline handling, TLS and certificate pinning, and mocking HTTP in tests. Use when building an API client, adding auth headers, handling network errors, or reviewing data-layer code."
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

## Token-based authentication: Dio interceptors only

Tokens are attached, refreshed, and cleared by **one `QueuedInterceptor` on the shared Dio**. Never put tokens anywhere else:

- No `@Header("Authorization")` on Retrofit endpoints, and no header building in repositories or providers.
- Public endpoints (login, sign-up, refresh) opt out with `@Extra({"auth": false})`.
- Tokens live in `flutter_secure_storage` behind a `TokenStore`, never in `SharedPreferences`.
- The refresh call and the retry go through a **separate Dio without the auth interceptor**. Retrying through the same Dio can deadlock the queued interceptor on a second 401.

```
core/api/
  dio_provider.dart        # tokenStoreProvider, plainDioProvider, dioProvider, SessionExpiry
  auth_interceptor.dart    # attaches + refreshes tokens
  auth_refresh_api.dart    # Retrofit client for POST /auth/refresh (on the plain Dio)
  auth_tokens_dto.dart     # AuthTokensDto, RefreshRequestDto
  token_store.dart         # secure storage wrapper
```

```dart
// core/api/token_store.dart
final class const TokenStore(final FlutterSecureStorage _storage) {
  Future<String?> access() => _storage.read(key: "access_token");

  Future<String?> refreshToken() => _storage.read(key: "refresh_token");

  Future<void> save({required String access, required String refresh}) async {
    await _storage.write(key: "access_token", value: access);
    await _storage.write(key: "refresh_token", value: refresh);
  }

  Future<void> clear() => _storage.deleteAll();
}
```

```dart
// core/api/auth_refresh_api.dart
@RestApi()
abstract class AuthRefreshApi {
  factory AuthRefreshApi(Dio dio) = _AuthRefreshApi;

  @POST("/auth/refresh")
  @Extra({"auth": false})
  Future<AuthTokensDto> refresh(@Body() RefreshRequestDto body);
}
```

```dart
// core/api/auth_interceptor.dart
/// Attaches the access token to every request and refreshes it once on a 401.
/// Requests marked with `@Extra({"auth": false})` are sent without a token.
final class AuthInterceptor({
  required final TokenStore _tokens,
  required final AuthRefreshApi _refreshApi,
  required final Dio _retryClient,          // a Dio WITHOUT this interceptor
  required final void Function() _onSessionExpired,
}) extends QueuedInterceptor {
  @override
  Future<void> onRequest(RequestOptions options, RequestInterceptorHandler handler) async {
    if (options.extra["auth"] == false) return handler.next(options);
    final token = await _tokens.access();
    handler.next(switch (token) {
      final t? => options.copyWith(
          headers: {...options.headers, "Authorization": "Bearer $t"},
          extra: {...options.extra, "accessToken": t},
        ),
      null => options,
    });
  }

  @override
  Future<void> onError(DioException err, ErrorInterceptorHandler handler) async {
    final request = err.requestOptions;
    final isRetryable = err.response?.statusCode == 401 &&
        request.extra["auth"] != false &&
        request.extra["retried"] != true;
    if (!isRetryable) return handler.next(err);

    switch (await Result.guard(_retryWithFreshToken(request))) {
      case Ok(value: final response?):
        handler.resolve(response);
      case Err(failure: Offline() || TimeoutFailure()):
        handler.next(err);                   // transient: keep the session
      case Ok() || Err():
        await _tokens.clear();               // no refresh token, or refresh rejected
        _onSessionExpired();
        handler.next(err);
    }
  }

  /// Retries [request] with a fresh token, or returns null when there is no session.
  Future<Response<dynamic>?> _retryWithFreshToken(RequestOptions request) async {
    final token = await _freshToken(request);
    if (token == null) return null;
    return _retryClient.fetch<dynamic>(request.copyWith(
      headers: {...request.headers, "Authorization": "Bearer $token"},
      extra: {...request.extra, "retried": true},
    ));
  }

  Future<String?> _freshToken(RequestOptions request) async {
    final current = await _tokens.access();
    if (current case final t? when t != request.extra["accessToken"]) return t;   // another request already refreshed
    final refreshToken = await _tokens.refreshToken();
    if (refreshToken == null) return null;
    final tokens = await _refreshApi.refresh(RefreshRequestDto(refreshToken: refreshToken));
    await _tokens.save(access: tokens.accessToken, refresh: tokens.refreshToken);
    return tokens.accessToken;
  }
}
```

```dart
// core/api/dio_provider.dart
BaseOptions _baseOptions() => BaseOptions(
      baseUrl: Env.apiUrl,
      connectTimeout: const Duration(seconds: 10),
      receiveTimeout: const Duration(seconds: 20),
      headers: {"Accept": "application/json"},
    );

@Riverpod(keepAlive: true)
TokenStore tokenStore(Ref ref) => const TokenStore(FlutterSecureStorage());

/// Bumped when the refresh token is rejected. The auth feature `ref.listen`s to it and signs out.
@Riverpod(keepAlive: true)
class SessionExpiry extends _$SessionExpiry {
  @override
  int build() => 0;

  void expire() => state = state + 1;
}

/// Bare client without the auth interceptor: used for the refresh call and for retries.
@Riverpod(keepAlive: true)
Dio plainDio(Ref ref) => Dio(_baseOptions());

/// The client every feature's Retrofit API uses.
@Riverpod(keepAlive: true)
Dio dio(Ref ref) {
  final plain = ref.watch(plainDioProvider);
  return Dio(_baseOptions())
    ..interceptors.addAll([
      AuthInterceptor(
        tokens: ref.watch(tokenStoreProvider),
        refreshApi: AuthRefreshApi(plain),
        retryClient: plain,
        onSessionExpired: ref.read(sessionExpiryProvider.notifier).expire,
      ),
      if (kDebugMode) LogInterceptor(requestBody: true, responseBody: true),
    ]);
}
```

What this handles:

| Situation | Behavior |
| --- | --- |
| Expired access token | One refresh, then the original request is retried with the new token |
| Several requests get a 401 at once | The queue runs one refresh. Later requests see that the token already changed and just retry |
| Offline or timeout during refresh | The session is kept, and the caller gets the original failure (`Offline` / `TimeoutFailure`) |
| Refresh token missing or rejected | Tokens are cleared, `SessionExpiry` fires, and the router's auth redirect sends the user to `/login` |
| Public endpoint (`@Extra({"auth": false})`) | Sent without a token, never refreshed |

- Login stores the returned tokens through `TokenStore.save` in the auth repository. Logout calls `TokenStore.clear`.
- `RequestOptions` are copied with `copyWith`, never mutated.
- Create each Dio once (keepAlive providers in `core/api/`), and never construct `Dio()` per request or inside a feature. The base URL comes from the environment config.
- Test the interceptor against a fake `HttpClientAdapter` on both Dios, and `FlutterSecureStorage.setMockInitialValues({...})`. Cover the five rows above.

## Error mapping

`AppFailure.from` (in `core/result/`, see `dart-error-handling`) calls this for every `DioException` that `Result.guard` catches, so repositories never map errors by hand:

```dart
AppFailure mapDioError(DioException e, StackTrace st) => switch (e.type) {
  .connectionTimeout ||
  .receiveTimeout ||
  .sendTimeout => TimeoutFailure(st),
  .connectionError => Offline(st),
  .cancel => Cancelled(st),
  .badResponse => switch (e.response?.statusCode) {
      401 => Unauthorized(st),
      404 => NotFound(st),
      final code? when code >= 500 => ServerFailure(code, "Server error", st),
      final code => ServerFailure(code, _messageFrom(e.response?.data), st),
    },
  .badCertificate || .unknown => UnknownFailure(e, st),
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

  Future<Result<IList<Product>>> page(int page, {CancelToken? cancel}) async {
    final result = await Result.guard(_api.list(page: page, cancelToken: cancel));
    return result.map((dtos) => IList(dtos.map((d) => d.toDomain())));
  }

  Future<Result<Product>> create(CreateProductDto body) async {
    final result = await Result.guard(_api.create(body));
    return result.map((dto) => dto.toDomain());
  }
}
```

- Use `@Headers({...})` / `@Header("X-Foo")` for per-endpoint headers. Auth headers come from the shared interceptor, never from the endpoint. Mark public endpoints with `@Extra({"auth": false})`.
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
