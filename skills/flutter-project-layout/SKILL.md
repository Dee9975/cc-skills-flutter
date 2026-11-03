---
name: flutter-project-layout
description: "Feature-based Flutter app architecture — every feature (auth, products, checkout) is a self-contained folder with its own screens, components, providers, repositories, api (Retrofit-generated clients), and models; a core/ folder for cross-cutting infrastructure (Dio, router, theme, env, shared components); strict dependency direction inside a feature (screens → providers → repositories → api); a barrel file per feature (and core) that exports every file and is the only import path; route registration per feature; file naming; test mirroring; dependency injection with Riverpod; flavors with --dart-define-from-file; monorepos with pub workspaces. Use when starting a Flutter project, adding a feature, deciding where a file belongs, or reviewing imports across features."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.3.0"
---

**Persona:** You organize the app by feature. Everything `auth` needs (screens, components, providers, repositories, its Retrofit API, and models) lives under `features/auth/`. Deleting a feature means deleting one folder.

## The layout

```
lib/
  main.dart                        # bootstrap: bindings, error handlers, ProviderScope, runApp
  app.dart                         # MaterialApp.router, theme, localization
  core/                            # infrastructure shared by every feature (no feature logic)
    core.dart                      # barrel: exports every file in core/
    api/
      dio_provider.dart            # tokenStore, plainDio, dio (+ AuthInterceptor), SessionExpiry
      auth_interceptor.dart        # token attach + refresh (see dart-networking)
      auth_refresh_api.dart        # Retrofit client for /auth/refresh on the plain Dio
      auth_tokens.dart
      token_store.dart             # flutter_secure_storage wrapper
    storage/
      shared_preferences_provider.dart   # overridden in main.dart (see flutter-riverpod)
    result/
      result.dart                  # Result<T> (Ok / Err, guard, toAsyncValue, valueOrThrow) + AppFailure
    router/router.dart             # composes each feature's routes
    theme/app_theme.dart           # AppColors, spacing constants, AppTheme text styles (see flutter-theming)
    env/env.dart                   # String.fromEnvironment values
    components/                    # design-system widgets used by 2+ features (AppButton, AppTextField)
  features/
    auth/
      auth.dart                    # barrel: exports every file in the feature
      auth_routes.dart             # List<RouteBase> for this feature
      api/
        auth_api.dart              # @RestApi Retrofit interface
        auth_api.g.dart            # generated
      models/
        login_request.dart         # freezed + json_serializable (+ .freezed.dart / .g.dart)
        user.dart                  # the one User model: Retrofit returns it, the UI shows it
      repositories/
        auth_repository.dart
      providers/
        auth_api_provider.dart     # DI: AuthApi
        auth_repository_provider.dart
        auth_session.dart          # Notifier owning the session state
        login_form.dart            # Notifier owning the login form state
      screens/
        login_screen.dart          # route target; connector widget
        sign_up_screen.dart
      components/
        login_form_view.dart       # presentational: values in, callbacks out
        social_sign_in_buttons.dart
    products/
      products.dart  products_routes.dart
      api/  models/  repositories/  providers/  screens/  components/
  l10n/
test/
  features/auth/                   # mirrors lib/features/auth/
    repositories/auth_repository_test.dart
    providers/login_form_test.dart
    components/login_form_view_test.dart
    screens/login_screen_test.dart
integration_test/
```

A feature only creates the folders it needs. A settings feature with no backend has no `api/`.

## What goes where

| Folder | Contains | May import |
| --- | --- | --- |
| `screens/` | Route-level **connector** widgets. They read providers and map state to component props. One screen per route. | own `providers/`, `components/`, `models/`; `core/`; other features' barrels |
| `components/` | **Presentational** widgets: immutable, deterministic, values and callbacks only (see `flutter-widgets`) | own `components/`, `models/`; `core/components/`, `core/theme/` |
| `providers/` | Riverpod providers: DI wiring for the api and repositories, and the Notifiers that own the feature's state | own `repositories/`, `models/`; `core/`; other features' barrels |
| `repositories/` | Data access for the feature. Wraps every api call in `Result.guard` and caches where needed. Returns `Future<Result<T>>` | own `api/`, `models/`; `core/api/`, `core/result/` |
| `api/` | Retrofit `@RestApi` interfaces and their generated `.g.dart` files. Nothing hand-written beyond the interface. | own `models/` |
| `models/` | Immutable freezed/json_serializable models, one per entity (see `dart-json-serialization`) | own `models/` |

Dependency direction inside a feature is one way:

```
screens ─▶ providers ─▶ repositories ─▶ api
   │            │              │           │
   └──▶ components             └───────────┴──▶ models
```

- **A Retrofit API is only called by its repository.** Each API gets exactly one concrete repository (`final class ProductsRepository`), shared by every screen in the feature. When a screen needs something new, add a method to that repository.
- **No clean-architecture scaffolding.** No abstract repository + `Impl` pair, no use cases or interactors, no remote/local data-source classes, no mapper classes, no per-screen repository variants. Tests mock or `implements` the concrete repository (every Dart class is already an interface).
- Components never import providers, repositories, or api. If a part of a screen needs its own narrow subscription for rebuild performance, write it as a small connector widget in `screens/` (or private to the screen file), not in `components/`.
- Screens never import repositories or api directly. They go through providers.
- Nothing above `api/` ever sees an exception. Repositories return `Result<T>`, providers turn results into `AsyncValue<T>`, and screens match on domain models and `AppFailure`.

## Barrels: one import per feature

Every feature has a barrel file named after it (`features/auth/auth.dart`) that **exports every file in the feature**. `core/` has one too (`core/core.dart`). Code imports the barrel, never an individual file. That applies inside the feature as well as from other features:

```dart
// features/auth/auth.dart
export "api/auth_api.dart";
export "auth_routes.dart";
export "components/login_form_view.dart";
export "components/social_sign_in_buttons.dart";
export "models/login_request.dart";
export "models/user.dart";
export "providers/auth_api_provider.dart";
export "providers/auth_repository_provider.dart";
export "providers/auth_session.dart";
export "providers/login_form.dart";
export "repositories/auth_repository.dart";
export "screens/login_screen.dart";
export "screens/sign_up_screen.dart";
```

```dart
// features/auth/screens/login_screen.dart
import "package:flutter/material.dart";
import "package:flutter_riverpod/flutter_riverpod.dart";

import "package:app/core/core.dart";
import "package:app/features/auth/auth.dart";   // its own feature's barrel, too
```

- **Add every new file to its barrel** in the same change. Generated `part` files (`.g.dart`, `.freezed.dart`) aren't exported, because they belong to their library.
- Barrels never `show`/`hide`. They export everything.
- Files importing their own feature's barrel is fine: Dart allows circular imports between libraries.
- **Names must be unique across the app**, since a screen may import several barrels. Prefix generic names with the feature (`AuthSession`, `CartView`), never `View` or `Repository`.
- `core/` never imports from `features/`. The only exception is `core/router/router.dart`, which composes the feature route lists.
- No circular **feature** dependencies. If `orders` and `products` need each other, move the shared piece into one of them or into `core/`.
- Even though everything is exported, the layer rules above still apply: components don't touch providers, and only repositories call APIs. When a feature needs another feature's data, it uses that feature's providers.

## Routes per feature

```dart
// features/auth/auth_routes.dart
final List<RouteBase> authRoutes = [
  GoRoute(path: "/login", builder: (context, state) => const LoginScreen()),
  GoRoute(path: "/sign-up", builder: (context, state) => const SignUpScreen()),
];

// core/router/router.dart
@Riverpod(keepAlive: true)
GoRouter router(Ref ref) => GoRouter(
      routes: [...authRoutes, ...productsRoutes, ...checkoutRoutes],
      redirect: ...,   // see flutter-navigation
    );
```

## Naming

| Kind | File | Class / symbol |
| --- | --- | --- |
| Screen | `login_screen.dart` | `LoginScreen` |
| Component | `login_form_view.dart` | `LoginFormView` |
| Notifier | `login_form.dart` | `LoginForm` → `loginFormProvider` |
| DI provider | `auth_repository_provider.dart` | `authRepositoryProvider` |
| Repository | `auth_repository.dart` | `AuthRepository` |
| Retrofit API | `auth_api.dart` | `AuthApi` |
| Model | `user.dart` | `User` |
| Request body | `login_request.dart` | `LoginRequest` |

## A feature end to end

```dart
// api/auth_api.dart (see dart-networking for Retrofit details)
@RestApi()
abstract class AuthApi {
  factory AuthApi(Dio dio) = _AuthApi;

  @POST("/auth/login")
  @Extra({"auth": false})                 // public endpoint: no token attached
  Future<AuthTokens> login(@Body() LoginRequest body);

  @GET("/auth/me")
  Future<User> me();
}

// providers/auth_api_provider.dart
@Riverpod(keepAlive: true)
AuthApi authApi(Ref ref) => AuthApi(ref.watch(dioProvider));

// providers/auth_repository_provider.dart
@Riverpod(keepAlive: true)
AuthRepository authRepository(Ref ref) =>
    AuthRepository(ref.watch(authApiProvider), ref.watch(tokenStoreProvider));

// repositories/auth_repository.dart
final class AuthRepository {
  const AuthRepository(this._api, this._tokens);
  final AuthApi _api;
  final TokenStore _tokens;

  Future<Result<User>> login({required String email, required String password}) async {
    final request = LoginRequest(email: email, password: password);
    return Result.guard(_login(request));
  }

  Future<Result<User>> me() => Result.guard(_api.me());

  Future<User> _login(LoginRequest request) async {
    final tokens = await _api.login(request);
    await _tokens.save(access: tokens.accessToken, refresh: tokens.refreshToken);
    return _api.me();
  }
}

// screens/login_screen.dart: the connector
class LoginScreen extends ConsumerWidget {
  const LoginScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final form = ref.watch(loginFormProvider);
    final notifier = ref.read(loginFormProvider.notifier);
    return Scaffold(
      body: LoginFormView(
        email: form.email,
        emailError: form.emailError,
        isSubmitting: form.isSubmitting,
        onEmailChanged: notifier.emailChanged,
        onPasswordChanged: notifier.passwordChanged,
        onSubmit: notifier.submit,
      ),
    );
  }
}
```

`LoginFormView` in `components/` is a `StatelessWidget` taking exactly those props.

## Dependency injection

- Everything is wired with Riverpod providers in each feature's `providers/` folder, and infrastructure providers (`dioProvider`, `tokenStoreProvider`, `routerProvider`) live in `core/`.
- Classes take their dependencies through constructors (repositories take the api, notifiers read repositories through `ref`), so tests override the providers or construct the classes directly.
- No service locators (`get_it`) or global singletons alongside Riverpod.
- If the project uses Bloc instead of Riverpod, name the folder `blocs/` instead of `providers/`, and wire the dependencies with `RepositoryProvider`. Everything else stays the same.

## Environments and flavors

- Keep per-environment config in JSON files: `flutter run --dart-define-from-file=config/dev.json`, read in `core/env/env.dart` with `const apiUrl = String.fromEnvironment("API_URL");`.
- Use native flavors (`--flavor dev`) when environments need different bundle IDs, icons, or Firebase configs.
- Never commit secrets. `--dart-define` values are compiled into the binary.

## main.dart

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  // error handlers first (see dart-error-handling)
  final prefs = await SharedPreferencesWithCache.create(
    cacheOptions: const SharedPreferencesWithCacheOptions(allowList: {"locale", "onboarded"}),
  );
  runApp(ProviderScope(
    overrides: [sharedPreferencesProvider.overrideWithValue(prefs)],
    child: const App(),
  ));
}
```

Keep it short: initialize only what the first frame needs. Async-created, app-wide values are injected with `overrideWithValue` so their providers stay synchronous (see `flutter-riverpod`).

## Monorepos

- When features grow large, or are shared between apps, promote a feature folder into its own package (`packages/feature_auth/`) with the same internal layout. Its `lib/feature_auth.dart` becomes the barrel.
- Use **pub workspaces** (Dart 3.6+): a root `pubspec.yaml` with `workspace: [...]`, and `resolution: workspace` in each member. Add `melos` for cross-package scripts.
- `core/` becomes `packages/core/`, and `core/components/` can become a `ui_kit` package.

## Review checklist

- [ ] New code lives under the feature that owns it; nothing feature-specific in `core/`
- [ ] Components import no providers, repositories, or api
- [ ] Screens don't import repositories or api
- [ ] Repositories return `Result<T>` and never throw
- [ ] Every file is exported from its feature's barrel; all imports go through `core/core.dart` and the feature barrels, never individual files
- [ ] `test/` mirrors the feature folders
