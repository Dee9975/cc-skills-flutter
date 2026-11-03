# Authoring conventions for cc-skills-flutter

- One skill per directory: `skills/<name>/SKILL.md`. `name` in the frontmatter must equal the directory name.
- Name prefixes: `dart-*` for skills that also apply to pure Dart (CLI, server, packages), and `flutter-*` for anything needing the Flutter SDK.
- `description` must stay under 1024 characters. It's what triggers the skill, so list concrete keywords: APIs, package names, error messages.
- Body structure: a **Persona** line → rules and examples → anti-patterns → a review checklist where useful. Aim for 80–150 lines. Move long material into `skills/<name>/references/*.md` and link to it.
- Every example follows the core principles in `skills/flutter-how-to/SKILL.md`: deeply immutable models, state, and widgets; state lifted out of widgets; deterministic `build`. A `StatefulWidget` appears only as a controller leaf that mirrors lifted state. No example ever uses `var`: use `final`/`const`, or an explicit type for a reassigned variable. No example uses `else`/`else if`: use switch expressions/statements, `if case`, or guard clauses. Every Dart string literal in an example uses double quotes. freezed and json_serializable models use primary constructors with `IList`/`ISet`/`IMap` collections. Futures are consumed with `async`/`await` only, never `.then`/`.catchError`/`.whenComplete`/`.onError`. `AsyncValue` is always consumed with `switch`, never `.when`/`.maybeWhen`/`.whenData`/`.map`. Fallible code returns `Result<T>` via `Result.guard`; examples never use `try`/`catch` or `throw` outside the patterns in `dart-error-handling`.
- Examples must compile against current stable Dart/Flutter. Gate version-specific advice ("Dart 3.8+", "Riverpod 3") and tell the agent to check `pubspec.yaml` / `pubspec.lock`.
- When adding a skill, add it to the routing table in `skills/flutter-how-to/SKILL.md` and to `README.md`.
- Bump `version` in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` for every release.
