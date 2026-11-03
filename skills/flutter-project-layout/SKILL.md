---
name: flutter-project-layout
description: "Flutter and Dart project structure and architecture — feature-first vs layer-first folders, the Flutter team's recommended layered architecture (UI layer with views and view models, data layer with repositories and services, optional domain layer), dependency direction, where models and DTOs live, dependency injection (constructor injection, Riverpod, get_it), flavors and environments (--dart-define-from-file), monorepos with pub workspaces and melos, and package vs app layout. Use when starting a new Flutter project, reorganizing a codebase, adding a feature module, or deciding where a file belongs."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.2.0"
---

**Persona:** You organize code so a new teammate can find any feature in seconds, and so dependencies point one way: UI → domain → data, never backwards.

## Layers

Based on the Flutter team's architecture guide:

| Layer | Contains | Knows about |
| --- | --- | --- |
| **UI** | Stateless, deterministic widgets (views) + the view models / notifiers / blocs that own all their state | Repositories (through interfaces), domain models |
| **Domain** (optional) | Use cases for logic shared across view models, domain models | Repositories |
| **Data** | Repositories (source of truth, caching, mapping), services (HTTP clients, DB, platform plugins), DTOs | Nothing above it |

- Widgets never call `http`, `dio`, a database, or `SharedPreferences` directly, and never own meaningful state (see `flutter-widgets`).
- Everything that crosses a layer boundary (domain models, state, DTOs) is deeply immutable.
- Repositories expose domain models, not DTOs or raw JSON.
- Services are thin wrappers around one external source. Repositories combine services and own the caching/retry policy.
- Add a domain/use-case layer only when logic is shared across several view models or gets complex. Don't add it by default.

## Feature-first (recommended for apps beyond a few screens)

```
lib/
  main.dart                    # bootstrap: bindings, DI, error handlers, runApp
  app.dart                     # MaterialApp.router, theme, localization
  core/                        # cross-cutting: routing, theme, env, network client, utils
    routing/router.dart
    theme/app_theme.dart
    network/api_client.dart
  features/
    auth/
      data/                    # auth_repository.dart, auth_service.dart, dtos/
      domain/                  # user.dart (models), optional use cases
      presentation/            # login_page.dart, login_view_model.dart, widgets/
    products/
      data/ domain/ presentation/
  l10n/                        # .arb files
test/                          # mirrors lib/ structure
integration_test/
```

- A feature may import from `core/`, and from another feature's `domain/` when necessary. It never imports another feature's `presentation/` or `data/` internals.
- Layer-first (`lib/models`, `lib/screens`, `lib/services`) is fine for small apps, but it scatters each feature across many folders as the app grows.
- Shared widgets used by more than one feature go in `core/widgets/` (or a `ui_kit` package in a monorepo).

## Dependency injection

- Default to **constructor injection**: a repository takes its services, and a view model takes its repositories. That makes testing trivial.
- Wire the object graph in one place: Riverpod providers, `RepositoryProvider`/`MultiProvider` (bloc/provider), or a `get_it` registration in `main`/`bootstrap`.
- Don't call a service locator (`GetIt.I<Repo>()`) deep inside widgets or classes. Resolve dependencies at the edge and pass them down.

## Environments and flavors

- Keep per-environment config in JSON files and pass it in at build time: `flutter run --dart-define-from-file=config/dev.json`. Read values with `const apiUrl = String.fromEnvironment('API_URL');`.
- Use native flavors (`--flavor dev`; Android `productFlavors`, iOS schemes) when environments need different bundle IDs, icons, or Firebase configs.
- Never commit secrets. Note that `--dart-define` values are compiled into the binary and can be extracted, so don't treat them as secret.

## main.dart

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  // error handlers (see dart-error-handling)
  final prefs = await SharedPreferencesWithCache.create(cacheOptions: const SharedPreferencesWithCacheOptions());
  runApp(ProviderScope(
    overrides: [prefsProvider.overrideWithValue(prefs)],
    child: const App(),
  ));
}
```

Keep it short: initialize only what the first frame needs.

## Monorepos

- Use **pub workspaces** (Dart 3.6+): a root `pubspec.yaml` with `workspace: [packages/app, packages/core, ...]`, and `resolution: workspace` in each member. That gives you one shared lockfile and one `dart pub get`.
- Add `melos` for scripting across packages (run tests everywhere, versioning, publishing).
- Typical split: `app/` (Flutter shell), `core/` or `domain/` (pure Dart models + logic), `api_client/`, `ui_kit/`. Pure-Dart packages test faster and can't accidentally import Flutter.

## Packages (libraries you publish)

```
lib/
  my_package.dart      # public API: export 'src/...' show ...;
  src/                 # implementation, private by convention
example/
test/
CHANGELOG.md  README.md  LICENSE  pubspec.yaml
```

Export only the intended public API from the top-level library file.
