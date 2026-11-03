# cc-skills-flutter

Opinionated Flutter/Dart skills for bigger projects.

These Claude Code skills teach your agent one consistent, no-nonsense way to build Flutter apps:

- **Feature-based folders.** Each feature owns its screens, components, providers, repositories, Retrofit API, and models, and exports them all from one barrel file.
- **Simple data layer.** Retrofit API → one concrete repository → Riverpod providers. No abstract repositories, use cases, or mappers.
- **`Result` instead of exceptions.** `Result.guard` catches once, failures are typed, and widgets switch on plain `AsyncValue`.
- **Immutable everything.** freezed models with Dart 3.13 primary constructors, `IList` collections, stateless widgets, and state lifted out of the UI.
- **Plain theme constants.** `AppColors`, global spacings, and `AppTheme` text styles named after your design file. No Material theme wrangling.
- **Token auth in one place.** A Dio interceptor attaches and refreshes tokens.
- **Modern Dart style.** Pattern matching instead of if/else, `async`/`await` only, dot shorthands (`.center`), `final` over `var`, and double quotes.

## Install

```
/plugin marketplace add Dee9975/cc-skills-flutter
/plugin install cc-skills-flutter@cc-skills-flutter
```

Then run `/flutter-how-to configure` inside your project.

Requires Dart 3.13+.

## License

[MIT](LICENSE)
