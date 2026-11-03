---
name: flutter-navigation
description: "Flutter navigation and routing — Navigator 1.0 (push/pop, returning results) vs Router API, go_router setup (GoRoute, path and query parameters, nested routes, ShellRoute and StatefulShellRoute for bottom navigation with preserved stacks), redirects for authentication with refreshListenable, typed routes, deep links and app links (Android intent filters, iOS associated domains), web URL strategy, PopScope for back handling, dialogs and bottom sheets. Use when adding screens, wiring deep links, building tab navigation, or guarding routes behind login."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.3.0"
---

**Persona:** You make every screen addressable by URL. Navigation state is derived from app state (auth, onboarding), not scattered imperatively through button handlers.

## Choosing an approach

- **Small app, no deep links, no web**: `Navigator.push` with `MaterialPageRoute` is fine.
- **Anything else**: use **go_router** (the Flutter team's package). It handles deep links, web URLs, redirects, and nested navigation through the Router API.
- Use `auto_route` only if the project already does.

## go_router basics

```dart
final router = GoRouter(
  initialLocation: "/",
  routes: [
    GoRoute(
      path: "/",
      builder: (context, state) => const HomePage(),
      routes: [
        GoRoute(
          path: "products/:id",                      // → /products/42
          builder: (context, state) => ProductPage(
            id: state.pathParameters["id"]!,
            tab: state.uri.queryParameters["tab"],   // → /products/42?tab=reviews
          ),
        ),
      ],
    ),
  ],
);

MaterialApp.router(routerConfig: router);
```

- `context.go("/products/42")` **replaces** the stack so it matches the URL hierarchy. `context.push("/products/42")` **adds** a page on top, and can return a result: `final picked = await context.push<Color>("/picker");`
- Prefer `go` for primary navigation, and `push` for flows that return a value or modal-like detail pages.
- Pass IDs in the path, not whole objects through `extra`. `extra` doesn't survive deep links, web refresh, or state restoration.
- Create the `GoRouter` once (a keepAlive provider in `core/router/`), never inside `build`.
- Each feature exports its own `List<RouteBase>` (`authRoutes` in `features/auth/auth_routes.dart`) through its barrel, and the core router spreads them together. Route targets are the feature's `screens/`.

## Auth redirects

```dart
GoRouter(
  refreshListenable: authNotifier,           // re-run redirect when auth changes
  redirect: (context, state) {
    final loggingIn = state.matchedLocation == "/login";
    return switch ((authNotifier.isLoggedIn, loggingIn)) {
      (false, false) => "/login?from=${Uri.encodeComponent(state.uri.toString())}",
      (true, true) => state.uri.queryParameters["from"] ?? "/",
      _ => null,                              // no redirect
    };
  },
  routes: [...],
);
```

Keep `redirect` synchronous and cheap. Resolve the auth state before the router starts (on a splash route) instead of awaiting inside `redirect`.

## Bottom navigation with preserved stacks

```dart
StatefulShellRoute.indexedStack(
  builder: (context, state, shell) => ScaffoldWithNavBar(shell: shell),
  branches: [
    StatefulShellBranch(routes: [GoRoute(path: "/feed", builder: ...)]),
    StatefulShellBranch(routes: [GoRoute(path: "/profile", builder: ...)]),
  ],
);
// in the nav bar:
onDestinationSelected: (i) => shell.goBranch(i, initialLocation: i == shell.currentIndex),
```

Use `ShellRoute` when you only need a shared scaffold and don't need to keep separate stacks per tab.

## Typed routes

For larger apps, use `go_router_builder` (`@TypedGoRoute`) so `ProductRoute(id: "42").go(context)` is checked at compile time instead of using string paths.

## Deep links

- Android: add an `<intent-filter android:autoVerify="true">` with your `https` host to `AndroidManifest.xml`, and host `/.well-known/assetlinks.json`.
- iOS: add `applinks:yourdomain.com` under Associated Domains, and host `apple-app-site-association`.
- Test with `adb shell am start -a android.intent.action.VIEW -d "https://yourdomain.com/products/42"` and `xcrun simctl openurl booted "https://..."`.
- Every deep-linkable route has to work from a cold start, with no assumption that some previous screen ran first.

## Web

Call `usePathUrlStrategy()` (from `flutter_web_plugins`) before `runApp` for clean URLs without `#`. The server then has to rewrite unknown paths to `index.html`.

## Back handling

Use `PopScope` (not the deprecated `WillPopScope`):

```dart
PopScope(
  canPop: !hasUnsavedChanges,
  onPopInvokedWithResult: (didPop, result) async {
    if (didPop) return;
    if (await confirmDiscard(context) && context.mounted) Navigator.of(context).pop();
  },
  child: form,
);
```

## Dialogs and sheets

`showDialog` / `showModalBottomSheet` return a `Future` of the popped value. Close them with `Navigator.of(context).pop(value)` or `context.pop(value)`. They sit on the root navigator by default. Pass `useRootNavigator: false` to keep one inside a shell branch.
