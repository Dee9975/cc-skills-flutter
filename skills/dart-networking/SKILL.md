---
name: dart-networking
description: "HTTP networking in Dart and Flutter — dio with Retrofit-generated API clients (@RestApi, @GET/@POST, @Path/@Query/@Body, retrofit_generator) in each feature's api/ folder, token-based authentication through a Dio QueuedInterceptor (attach, single-flight refresh on 401 via a separate plain Dio, public endpoints via @Extra, secure token storage, session expiry), a single configured Dio, base URLs and timeouts, interceptors for auth tokens, refresh-token flows with request queuing, retries with backoff, cancellation (CancelToken), repositories returning Result via Result.guard, mapping DioException/HTTP status codes to AppFailure, pagination, file upload/download with progress, WebSockets, caching, offline handling, TLS and certificate pinning, and mocking HTTP in tests. Use when building an API client, adding auth headers, handling network errors, or reviewing data-layer code."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You build one well-configured client per backend. Every request has a timeout, every call returns a `Result` with a typed `AppFailure`, and no widget ever sees a status code or an exception.

## Stack

- **dio** is the HTTP client: interceptors, cancellation, progress, and typed errors.
- **Retrofit** (`retrofit` + `retrofit_generator`) generates the API clients. Each feature declares its endpoints as an `@RestApi` interface in `lib/src/<feature>/api/` (see `flutter-project-layout`). No hand-written `dio.get(...)` calls for REST endpoints.
- Request and response bodies are immutable freezed / json_serializable models in the feature's `models/`, one per entity (see `dart-json-serialization`).
- `package:http` only appears in pure-Dart tools or packages that can't depend on dio.

```yaml
dependencies:
  dio: ^5.11.1
  retrofit: ^4.10.0
  json_annotation: ^4.12.0
  freezed_annotation: ^3.1.0
  fast_immutable_collections: ^12.0.0
dev_dependencies:
  build_runner: ^2.16.2
  retrofit_generator: ^10.3.3
  json_serializable: ^6.15.2
  freezed: ^4.0.3
```

## The Dio instance (lib/src/core/api/dio_provider.dart)

```dart
import "package:dio/dio.dart";
import "package:riverpod_annotation/riverpod_annotation.dart";

import "package:app/src/core/core.dart";

part "dio_provider.g.dart";

@Riverpod(keepAlive: true)
Dio dio(Ref ref) => Dio(
  BaseOptions(
    baseUrl: Env.webApiUrl,
    connectTimeout: const Duration(seconds: 10),
    receiveTimeout: const Duration(seconds: 20),
    headers: {"Accept": "application/json"},
  ),
);
```

There's one Dio for the whole app. Every repository provider passes it to its Retrofit API, and nothing else ever constructs a `Dio()`. The base URL comes from `Env` (see `flutter-project-layout`).

## Token-based authentication (APIs with auth): Dio interceptors only

For a public API, the Dio above is all you need. When the API needs tokens, extend `lib/src/core/api/` as below, and add an `Unauthorized` failure with a `401` case in `AppFailure._fromDio` (see `dart-error-handling`).

Tokens are attached, refreshed, and cleared by **one `QueuedInterceptor` on the shared Dio**. Never put tokens anywhere else:

- No `@Header("Authorization")` on Retrofit endpoints, and no header building in repositories or providers.
- Public endpoints (login, sign-up, refresh) opt out with `@Extra({"auth": false})`.
- Tokens live in `flutter_secure_storage` behind a `TokenStore`, never in `SharedPreferences`.
- The refresh call and the retry go through a **separate Dio without the auth interceptor**. Retrying through the same Dio can deadlock the queued interceptor on a second 401.

```
lib/src/core/api/
  dio_provider.dart        # tokenStoreProvider, plainDioProvider, dioProvider, SessionExpiry
  auth_interceptor.dart    # attaches + refreshes tokens
  auth_refresh_api.dart    # Retrofit client for POST /auth/refresh (on the plain Dio)
  auth_tokens.dart     # AuthTokens, RefreshRequest
  token_store.dart         # secure storage wrapper
```

```dart
// lib/src/core/api/token_store.dart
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
// lib/src/core/api/auth_refresh_api.dart
@RestApi()
abstract class AuthRefreshApi {
  factory AuthRefreshApi(Dio dio) = _AuthRefreshApi;

  @POST("/auth/refresh")
  @Extra({"auth": false})
  Future<AuthTokens> refresh(@Body() RefreshRequest body);
}
```

```dart
// lib/src/core/api/auth_interceptor.dart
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
    final String? token = await _tokens.access();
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
    final RequestOptions request = err.requestOptions;
    final bool isRetryable = err.response?.statusCode == 401 &&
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
    final String? token = await _freshToken(request);
    if (token == null) return null;
    return _retryClient.fetch<dynamic>(request.copyWith(
      headers: {...request.headers, "Authorization": "Bearer $token"},
      extra: {...request.extra, "retried": true},
    ));
  }

  Future<String?> _freshToken(RequestOptions request) async {
    final String? current = await _tokens.access();
    if (current case final t? when t != request.extra["accessToken"]) return t;   // another request already refreshed
    final String? refreshToken = await _tokens.refreshToken();
    if (refreshToken == null) return null;
    final AuthTokens tokens = await _refreshApi.refresh(RefreshRequest(refreshToken: refreshToken));
    await _tokens.save(access: tokens.accessToken, refresh: tokens.refreshToken);
    return tokens.accessToken;
  }
}
```

```dart
// lib/src/core/api/dio_provider.dart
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
Dio plainDio(Ref ref) => Dio(BaseOptions(
      baseUrl: Env.webApiUrl,
      connectTimeout: const Duration(seconds: 10),
      receiveTimeout: const Duration(seconds: 20),
      headers: {"Accept": "application/json"},
    ));

/// The client every feature's Retrofit API uses.
@Riverpod(keepAlive: true)
Dio dio(Ref ref) {
  final plain = ref.watch(plainDioProvider);
  return Dio(plain.options.copyWith())   // same base options, separate instance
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
- Create each Dio once (keepAlive providers in `lib/src/core/api/`), and never construct `Dio()` per request or inside a feature. The base URL comes from the environment config.
- Test the interceptor against a fake `HttpClientAdapter` on both Dios, and `FlutterSecureStorage.setMockInitialValues({...})`. Cover the five rows above.

## Error mapping

Repositories never map errors by hand. `Result.guard` hands every `DioException` to `AppFailure.from`, whose private `_fromDio` method maps the error type and status code to `Offline`, `TimeoutFailure`, `Unauthorized`, `NotFound`, `ServerFailure`, and so on (see `dart-error-handling`).

## Retrofit API clients

```dart
// lib/src/leaders/api/leaders_api.dart
import "package:dio/dio.dart";
import "package:retrofit/retrofit.dart";

import "package:app/src/leaders/leaders.dart";

part "leaders_api.g.dart";

@RestApi()
abstract class LeadersApi {
  factory LeadersApi(Dio dio, {String? baseUrl}) = _LeadersApi;

  /// Current season's skater leaders.
  ///
  /// [categories] is a comma-separated list of [SkaterLeaderCategory] names,
  /// e.g. `goals,assists`; null returns every category. [limit] is the number
  /// of players per category, -1 for all; null uses the API default of 5.
  @GET("/skater-stats-leaders/current")
  Future<SkaterLeadersResponse> getCurrentSkaterLeaders({
    @Query("categories") String? categories,
    @Query("limit") int? limit,
  });
}
```

- **Naming:** methods are named after the endpoint with a `get`/`post`/… prefix (`getCurrentSkaterLeaders`, `getLanding`, `getRoster`).
- **Doc comments** on each method explain what the endpoint returns and what each parameter means, including API quirks (defaults, `-1` for all, accepted values).
- **Optional query parameters are nullable**, so `null` means "use the API default". Retrofit leaves null queries out of the URL.
- **Path formats live on the API class** as static members, when an endpoint needs a specific string format:

```dart
@RestApi()
abstract class TeamsApi {
  factory TeamsApi(Dio dio, {String? baseUrl}) = _TeamsApi;

  /// Formats [date] as `yyyy-MM-dd`, the path format `/standings` expects.
  static String formatDate(DateTime date) {
    final String month = date.month.toString().padLeft(2, "0");
    final String day = date.day.toString().padLeft(2, "0");
    return "${date.year}-$month-$day";
  }

  /// Today's date (`DateTime.now()`) as `yyyy-MM-dd`.
  static String get today => formatDate(DateTime.now());

  /// Standings for every team on [date] (`yyyy-MM-dd`).
  @GET("/standings/{date}")
  Future<StandingsResponse> getStandings(@Path() String date);

  /// Current roster for the team with abbreviation [teamAbbrev] (e.g. `TOR`).
  @GET("/roster/{teamAbbrev}/current")
  Future<RosterResponse> getRoster(@Path() String teamAbbrev);
}
```

- Run `dart run build_runner build -d` to generate the `.g.dart` files. Generated files are gitignored, so never edit or commit them.

## Repositories

**A Retrofit API is only ever called from its repository**: one concrete class per API that wraps every call in `Result.guard` (see `dart-error-handling`). Providers and widgets call the repository, never the API. There's no abstract repository, no `Impl` class, and no data-source layer in between.

```dart
// lib/src/leaders/repositories/leaders_repository.dart
class const LeadersRepository(final LeadersApi _api) {
  /// Current season's skater leaders in [categories], or in every category
  /// when [categories] is empty.
  Future<Result<SkaterLeadersResponse>> getCurrentSkaterLeaders({
    Iterable<SkaterLeaderCategory> categories = const [],
    int? limit,
  }) {
    final String? query = switch (categories) {
      Iterable(isEmpty: true) => null,
      _ => categories.map((category) => category.name).join(","),
    };

    return Result.guard(
      _api.getCurrentSkaterLeaders(categories: query, limit: limit),
    );
  }
}

// lib/src/leaders/repositories/leaders_repository_provider.dart
@Riverpod(keepAlive: true)
LeadersRepository leadersRepository(Ref ref) =>
    LeadersRepository(LeadersApi(ref.watch(dioProvider)));
```

- Repository methods mirror the API method names, and take typed app values (enums, `DateTime`) where the API takes strings. The repository converts them before the `guard` line.
- Methods are non-`async` block bodies that `return Result.guard(...)`. Multi-step work goes in one private `async` method guarded once (see `dart-error-handling`).
- The repository provider lives in its own `<x>_repository_provider.dart` file and builds the API inline.
- Use `@Headers({...})` / `@Header("X-Foo")` for per-endpoint headers. Auth headers come only from an interceptor.
- Use `HttpResponse<T>` as the return type only when you need status codes or response headers.
- Retry is configured once on the root `ProviderScope` (see `flutter-project-layout`). Don't add per-request retry logic.
- Pagination: track `page`/`cursor` and `hasMore` in state. Load the next page when the list nears its end, and ignore duplicate triggers while a load is in flight.

## Uploads and downloads

- Declare uploads in the Retrofit interface: `@MultiPart() @POST("/players/{id}/photo") Future<void> postPhoto(@Path() int id, @Part(name: "file") MultipartFile file, @SendProgress() ProgressCallback? onSendProgress);`. Report progress into the owning notifier's state, never into widget state.
- For file downloads to disk, call the shared Dio's `download(url, savePath, onReceiveProgress: ...)` from the repository. That's the one place a direct Dio call is expected.

## WebSockets

Use `web_socket_channel`. Wrap the channel in the feature's repository, which exposes a typed `Stream`, reconnects with backoff, and closes the sink on dispose.

## Security

- Use HTTPS only. Android blocks cleartext by default, and iOS ATS does too, so don't disable either.
- Certificate pinning (for high-security apps): with dio, set `IOHttpClientAdapter(createHttpClient: ...)` with a pinned `SecurityContext`, or use `badCertificateCallback` comparing the certificate's SHA-256. Plan for certificate rotation.
- Never log `Authorization` headers or response bodies with PII in release builds.

## Testing

- **Repositories:** construct them with a private recording fake of the Retrofit API that captures the arguments and can be told to fail. No HTTP involved:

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
}

test("joins skater categories with commas, using the API names", () async {
  final _RecordingLeadersApi api = _RecordingLeadersApi();

  await LeadersRepository(api).getCurrentSkaterLeaders(
    categories: [SkaterLeaderCategory.goals, SkaterLeaderCategory.goalsPp],
  );

  expect(api.categories, "goals,goalsPp");
});
```

- **Payload parsing:** test against real captured responses in `test/fixtures/` (see `flutter-testing`).
- Everything above repositories overrides the repository provider with a fake repository.
