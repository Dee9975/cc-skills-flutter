# cc-skills-flutter

Opinionated Flutter/Dart skills for bigger projects.

These skills for Codex and Claude Code teach your agent one consistent, no-nonsense way to build Flutter apps:

- **Feature-based folders.** `lib/src/core/` for shared infrastructure, and one folder per feature under `lib/src/` owning its Retrofit API, models, repository, providers, screens, and components, all exported from one barrel file.
- **Simple data layer.** Retrofit API → one concrete repository → Riverpod providers. No abstract repositories, use cases, or mappers.
- **`Result` instead of exceptions.** `Result.guard` catches once, failures are typed, and widgets switch on plain `AsyncValue`.
- **Immutable everything.** freezed models with Dart 3.13 primary constructors, `IList` collections, stateless widgets, and state lifted out of the UI.
- **Plain theme constants with dark mode.** A color palette, light/dark color roles read as `ref.textSecondary`, global `space*` spacings, and `AppTextStyles`. No `Theme.of(context)` in widgets.
- **Tested where bugs live.** Real API responses as JSON fixtures, hand-written fake repositories, and provider tests with `ProviderContainer`.
- **Token auth in one place.** For APIs that need it, a Dio interceptor attaches and refreshes tokens.
- **Modern Dart style.** Pattern matching instead of if/else, `async`/`await` only, dot shorthands (`.center`), `final` over `var`, and double quotes.

## Install

Requires Dart 3.13+.

### Codex

Run these commands in your terminal with the Codex CLI installed.

```sh
codex plugin marketplace add Dee9975/cc-skills-flutter
codex plugin add cc-skills-flutter@cc-skills-flutter
```

To test a local checkout, replace `Dee9975/cc-skills-flutter` in the first command with the absolute path to the checkout.

Start a new Codex session in your Flutter project. Enter `$cc-skills-flutter:flutter-how-to configure` to add project guidance to `AGENTS.md`.

### Claude Code

```
/plugin marketplace add Dee9975/cc-skills-flutter
/plugin install cc-skills-flutter@cc-skills-flutter
```

Then run `/cc-skills-flutter:flutter-how-to configure` inside your project to add guidance to `CLAUDE.md`.

## License

[MIT](LICENSE)
