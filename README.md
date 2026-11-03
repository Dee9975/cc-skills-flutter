# cc-skills-flutter

AI agent skills for production-ready **Flutter** and **Dart** projects. They work with Claude Code and other agents that support the [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) format.

Each skill is a focused `SKILL.md` covering one topic: rules, idiomatic examples, anti-patterns, and a review checklist. The agent loads a skill automatically when your task matches its description. The `flutter-how-to` orchestrator picks the right combination of skills for each task.

## Install

### Claude Code (plugin marketplace)

```
/plugin marketplace add Dee9975/cc-skills-flutter
/plugin install cc-skills-flutter@cc-skills-flutter
```

### Manual

Copy the skills you want into your personal or project skills directory:

```bash
git clone https://github.com/Dee9975/cc-skills-flutter.git
cp -r cc-skills-flutter/skills/* ~/.claude/skills/          # all projects
# or
cp -r cc-skills-flutter/skills/* your_app/.claude/skills/   # one project
```

To make a project always load the right skills, run `/flutter-how-to configure` inside it.

## Skills

### Orchestrator

| Skill | Purpose |
| --- | --- |
| `flutter-how-to` | Routes any Flutter/Dart task to the right combination of skills; configures a project's CLAUDE.md |

### Core Dart

| Skill | Covers |
| --- | --- |
| `dart-code-style` | Effective Dart naming, formatting, idioms, imports, doc comments |
| `dart-null-safety` | Promotion, `!`, `late`, null-aware operators and elements |
| `dart-async` | Futures, streams, async gaps in Flutter, isolates |
| `dart-error-handling` | Sealed `Result` type with `Result.guard`, typed `AppFailure`s, Riverpod `AsyncValue` integration, global handlers |
| `dart-modernize` | Records, patterns, sealed and modifier classes, extension types, SDK and API migrations |

### Flutter UI & architecture

| Skill | Covers |
| --- | --- |
| `flutter-widgets` | Composition, lifecycle, keys, BuildContext, controllers, forms, animations |
| `flutter-layout` | Constraints model, overflow fixes, scrolling and slivers, responsive layouts |
| `flutter-performance` | Profiling, rebuilds, painting cost, images, startup, app size, memory |
| `flutter-navigation` | go_router, redirects, shell routes, deep links, PopScope |
| `flutter-project-layout` | Feature-based architecture: each feature owns its screens, components, providers, repositories, Retrofit api, and models |
| `flutter-theming` | Material 3, ColorScheme, dark mode, ThemeExtension tokens, fonts |
| `flutter-accessibility` | Semantics, tap targets, contrast, text scaling, a11y tests |

### State & data

| Skill | Covers |
| --- | --- |
| `flutter-state-management` | Choosing an approach, immutable sealed state, where logic lives |
| `flutter-riverpod` | Riverpod 3 codegen, Notifier/AsyncNotifier, AsyncValue, testing |
| `flutter-bloc` | Cubit vs Bloc, transformers, BlocListener/Builder, bloc_test |
| `dart-networking` | dio + Retrofit API clients, auth interceptors, error mapping, retries, uploads |
| `dart-json-serialization` | freezed 4 + json_serializable with primary constructors, immutable collections, unions, DTOs |
| `flutter-local-storage` | shared_preferences, secure storage, drift, offline-first |

### Quality & tooling

| Skill | Covers |
| --- | --- |
| `flutter-testing` | Unit, widget, golden, and integration tests, mocktail, flaky tests |
| `dart-lint` | analysis_options.yaml, rule sets, strict modes, suppressions |
| `dart-dependency-management` | pub constraints, upgrades, version solving, choosing packages |
| `flutter-ci` | GitHub Actions, signing, store releases, versioning |
| `flutter-troubleshooting` | Common runtime errors, Gradle and CocoaPods failures, release-only bugs |
| `flutter-platform-channels` | Pigeon, MethodChannel/EventChannel, plugins, FFI |

## Versions

The skills target **Dart 3.13+** (primary constructors) and current **stable Flutter**, along with Riverpod 3, Bloc 9, freezed 4, Retrofit, fast_immutable_collections, and go_router. Where advice depends on a version, the skill says so and tells the agent to check `pubspec.yaml` / `pubspec.lock` first.

## Contributing

Issues and PRs are welcome. See [CLAUDE.md](CLAUDE.md) for the skill authoring conventions.

## License

[MIT](LICENSE)
