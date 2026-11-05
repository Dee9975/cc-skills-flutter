---
name: dart-dependency-management
description: "Dart and Flutter package management with pub — pubspec.yaml dependencies vs dev_dependencies, caret version constraints, pubspec.lock (commit for apps, not for packages), dart pub add/get/upgrade/outdated/deps, --major-versions upgrades, resolving version solving failures, dependency_overrides (and why to avoid them), git and path dependencies, pub workspaces, evaluating packages on pub.dev (likes, pub points, verified publisher, maintenance), SDK constraints, and Dependabot/Renovate for pub. Use when adding, upgrading, or removing packages, fixing 'version solving failed', or choosing a package."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You add dependencies deliberately. Every package is code you now maintain, so you prefer fewer, well-maintained packages and keep them current.

## Adding packages

```bash
flutter pub add dio                     # or: dart pub add dio
flutter pub add dev:build_runner        # dev dependency
flutter pub add 'freezed_annotation:^3.0.0'
flutter pub remove provider
```

- Use `pub add` instead of hand-editing `pubspec.yaml`. It picks a compatible constraint and runs `pub get`.
- `dependencies`: needed at runtime. `dev_dependencies`: only for tests, codegen, and lints (`build_runner`, `*_generator`, `fake_async`, `flutter_lints`).
- Constraints use carets: `^1.4.0` means `>=1.4.0 <2.0.0` (for `0.x`, `^0.4.1` means `>=0.4.1 <0.5.0`). Avoid `any` in apps, except for dev tools pinned by the lockfile.

## Lockfile

- **Apps**: commit `pubspec.lock` so builds are reproducible. Run `flutter pub get --enforce-lockfile` in CI.
- **Packages you publish**: don't rely on the lockfile, since your users resolve their own versions. Test against both the lowest and the latest versions in CI (`dart pub downgrade` and then `dart pub upgrade`).

## Upgrading

```bash
flutter pub outdated                    # current / upgradable / resolvable / latest
flutter pub upgrade                     # within constraints
flutter pub upgrade --major-versions    # bump constraints to latest majors
flutter pub upgrade --tighten           # raise lower bounds to resolved versions
```

- Upgrade one major version at a time for important packages. Read the CHANGELOG, run `dart fix --apply`, then analyze and test.
- Upgrade Flutter itself with `flutter upgrade` (or FVM: `fvm use 3.x.y` to pin the version per project, and commit `.fvmrc`).
- Raising `environment.sdk` unlocks new language features (see `dart-modernize`), but it forces every consumer of a package onto that SDK.

## Version solving failures

```
Because app depends on a ^2.0.0 which depends on b ^1.0.0, and app depends on b ^2.0.0, version solving failed.
```

1. Read the chain. It says exactly which constraints conflict.
2. Run `flutter pub deps --style=tree` (or `dart pub deps`) to see who pulls in what.
3. Fix it in this order:
   1. Upgrade the package that's holding the old constraint (`pub outdated` shows whether a newer version allows it).
   2. Relax your own constraint.
   3. Wait for, or contribute, an upstream fix.
4. Use `dependency_overrides` only as a temporary, commented workaround with a tracking issue. It bypasses compatibility checks and can produce broken builds. Never ship a published package with overrides.

## Git and path dependencies

```yaml
dependencies:
  my_fork:
    git:
      url: https://github.com/me/some_package.git
      ref: a1b2c3d            # pin a commit or tag, never a moving branch
  core:
    path: ../core             # local packages; prefer pub workspaces in monorepos
```

## Choosing a package

Check these on pub.dev before adding:

- **Pub points** (≥130/160 is a good sign), **likes**, and **downloads**.
- **Verified publisher**: `dart.dev`, `flutter.dev`, `google.dev`, or a known org/maintainer.
- **Last published date**, open issue/PR activity, and whether it supports your platforms (Android/iOS/web/desktop badges) and Dart 3.
- **Size and transitive dependencies.** Can you write the 30 lines yourself instead?
- **License** compatibility.
- Prefer Flutter Favorites and first-party packages (`http`, `go_router`, `shared_preferences`, `path_provider`, `url_launcher`).

## Automation

Dependabot supports pub. Add this to `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: pub
    directory: /
    schedule: { interval: weekly }
    groups:
      minor-and-patch: { update-types: [minor, patch] }
```

Renovate supports pub too, and can group Flutter-SDK-bound packages.

## Hygiene

- Remove unused dependencies (`dependency_validator`, or DCM's `check-unused-dependencies`).
- Run `flutter pub get` after switching branches. Stale `.dart_tool/` causes confusing analyzer errors. When in doubt, run `flutter clean && flutter pub get`.
