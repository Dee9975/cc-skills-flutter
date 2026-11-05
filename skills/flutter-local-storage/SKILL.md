---
name: flutter-local-storage
description: "Local persistence in Flutter — choosing between shared_preferences (SharedPreferencesAsync / SharedPreferencesWithCache), flutter_secure_storage for secrets and tokens, SQLite via drift or sqflite, NoSQL options (Hive CE, ObjectBox, Isar), files with path_provider, schema migrations, reactive queries with streams, offline-first caching with repositories, encryption, and testing with in-memory databases. Use when saving settings, caching API data, storing auth tokens, adding a local database, or writing migrations."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You pick the simplest store that fits the data. Secrets never go in plain storage, and every schema change ships with a migration.

## Choosing a store

| Data | Use |
| --- | --- |
| Small settings / flags (theme, onboarding done) | `shared_preferences` |
| Tokens, passwords, API keys, PII | `flutter_secure_storage` (Keychain / Android Keystore) |
| Relational or queryable data, offline cache | **drift** (type-safe SQLite, reactive) or `sqflite` |
| Simple object/key-value caches | Hive CE (`hive_ce`), or ObjectBox for high-performance object storage |
| Blobs: images, exports, downloads | Files under `path_provider` directories |

Check what the project already uses. Some packages lose maintenance (the original `hive` and `isar` have), so check pub.dev activity before adopting one.

## shared_preferences

```dart
// Async API: always reads from the platform, safe across isolates
final prefs = SharedPreferencesAsync();
await prefs.setBool("onboarded", true);
final bool onboarded = await prefs.getBool("onboarded") ?? false;

// Cached API: synchronous reads after one async create (good for values needed at startup, like the locale)
final SharedPreferencesWithCache cached = await SharedPreferencesWithCache.create(
  cacheOptions: const SharedPreferencesWithCacheOptions(allowList: {"locale", "onboarded"}),
);
final String? locale = cached.getString("locale");
```

- Prefer these over the legacy `SharedPreferences.getInstance()` in new code.
- Create `SharedPreferencesWithCache` once in `main.dart` and inject it with `sharedPreferencesProvider.overrideWithValue(prefs)`, so every repository reads it synchronously (see `flutter-riverpod`).
- Wrap access in a small `SettingsRepository` with typed getters. Key strings live in one place.
- Not for large data, lists of records, or anything secret.

## Secure storage

```dart
const storage = FlutterSecureStorage();
await storage.write(key: "refresh_token", value: token);
final String? token = await storage.read(key: "refresh_token");
```

- On iOS, Keychain items **survive app uninstall**. On first launch, clear stale credentials (check a flag in `shared_preferences`).
- Choose an iOS accessibility option (`IOSOptions(accessibility: .first_unlock)`) if you read tokens during background work.
- Keep secrets out of logs, and out of `--dart-define`.

## drift (SQLite)

```dart
class Todos extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get title => text().withLength(min: 1, max: 200)();
  BoolColumn get done => boolean().withDefault(const Constant(false))();
}

@DriftDatabase(tables: [Todos])
class AppDatabase extends _$AppDatabase {
  AppDatabase([QueryExecutor? e]) : super(e ?? driftDatabase(name: "app"));

  @override
  int get schemaVersion => 2;

  @override
  MigrationStrategy get migration => MigrationStrategy(
        onUpgrade: (m, from, to) async {
          if (from < 2) await m.addColumn(todos, todos.done);
        },
      );

  Stream<List<Todo>> watchOpen() => (select(todos)..where((t) => t.done.not())).watch();
}
```

- `watch()` queries return streams that update when the data changes. Feed them straight into `StreamBuilder`, a `StreamProvider`, or `emit.forEach`.
- **Every** schema change bumps `schemaVersion` and adds a migration step. Use drift's `make-migrations` tooling to generate schema snapshots and migration tests.
- Open a single database instance for the app (a provider or singleton). Multiple instances on one file cause locking problems.
- Run large writes in a `transaction` / `batch`.

## Offline-first repository pattern

```dart
final class const ProductsRepository(final ProductsApi _api, final AppDatabase _db) {
  Stream<List<Product>> watchProducts() => _db.watchProducts();   // UI reads from the DB only

  Future<Result<void>> refresh() => Result.guard(_refresh());

  Future<void> _refresh() async {
    final remote = await _api.list();
    await _db.replaceProducts(remote);   // one batch write; the watch() stream emits
  }
}
}
```

The database is the single source of truth: the network fills it, and the UI watches it. Queue offline writes in an outbox table and sync them when connectivity returns.

## Files

- `getApplicationDocumentsDirectory()`: user data that should persist (backed up on iOS).
- `getApplicationSupportDirectory()`: app-internal files the user doesn't see.
- `getTemporaryDirectory()`: caches the OS may clear.
- Don't hard-code paths. They differ by platform, and on iOS they change between installs.
- Web has no real filesystem. Use `shared_preferences`, IndexedDB (drift supports web via WASM), or downloads.

## Testing

- drift: `AppDatabase(NativeDatabase.memory())` for fast, isolated tests.
- shared_preferences: `SharedPreferencesAsyncPlatform.instance = InMemorySharedPreferencesAsync.empty();` (from `shared_preferences_platform_interface`), or fake your `SettingsRepository`.
- Secure storage: `FlutterSecureStorage.setMockInitialValues({...})`, or a fake `TokenStore` (`implements TokenStore`). Don't test the plugin itself.
