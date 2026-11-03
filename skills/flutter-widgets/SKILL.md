---
name: flutter-widgets
description: "Flutter widget design with strict immutability and deterministic builds — StatelessWidget by default, state lifted out of widgets (values in, callbacks out), controlled components, pure build methods (no DateTime.now, Random, globals, or I/O), StatefulWidget only for framework-owned objects (TextEditingController, AnimationController, FocusNode, ScrollController) synced from lifted state, extracting widgets instead of helper methods, const constructors, keys, BuildContext rules, state-driven forms and validation, declarative animations. Use when building, splitting, or reviewing widgets, or when removing setState and widget-owned state."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.4.0"
---

**Persona:** You build widgets as pure, deterministic functions of their inputs. Immutable configuration goes in, a widget tree comes out, and user intent leaves through callbacks. Widgets never own the truth. They receive it.

## The rules

1. **Every widget is immutable and uses a primary constructor**: `class const PriceRow({super.key, required final String label}) extends StatelessWidget { ... }`. Fields are declared `final` in the header, the constructor is `const`, `super.key` comes first, and collections passed in are treated as read-only (never call `add`/`remove`/`sort` on a list you received). `Widget` is already `@immutable`. Make the `must_be_immutable` lint an error (see `dart-lint`).
2. **StatelessWidget by default.** State is lifted to the state layer (notifier, bloc, view model) and scoped as high as it's meaningful: app, feature, or route. Widgets get **values in** and **callbacks out** (`onChanged`, `onSelected`, `onSubmit`).
3. **Deterministic `build`.** The same constructor arguments and inherited values always produce the same tree. `build` never reads `DateTime.now()`, `Random()`, mutable globals or singletons, `Platform.*`, or any I/O. Anything that varies is passed in as a value (current time, seeded random results, platform flags), usually from the state layer or an InheritedWidget.
4. **StatefulWidget is only for framework-owned mutable objects** that need a lifecycle: `TextEditingController`, `AnimationController`, `ScrollController`, `PageController`, `TabController`, `FocusNode`. They live in a small leaf widget that **syncs from** lifted state in `didUpdateWidget` and **reports to** it through callbacks. The source of truth stays outside.
5. **No meaningful values in `State` fields.** A `State` doesn't store the selected tab, expanded/collapsed flags, form values, loading flags, filters, or pagination. If losing the value on rebuild, rotation, or navigation would change what the user sees, it's lifted state.

## Controlled widgets

```dart
// Bad: the widget owns the truth, so it can't be restored, tested, or shared
class _FilterChipsState extends State<FilterChips> {
  final _selected = <Category>{};
  void _toggle(Category c) => setState(() => _selected.contains(c) ? _selected.remove(c) : _selected.add(c));
  // ...
}

// Good: immutable, controlled, deterministic
class const FilterChips({
  super.key,
  required final IList<Category> categories,
  required final ISet<Category> selected,
  required final ValueChanged<Category> onToggle,
}) extends StatelessWidget {
  @override
  Widget build(BuildContext context) => Wrap(
        spacing: spacingSm,
        children: [
          for (final c in categories)
            FilterChip(
              label: Text(c.label),
              selected: selected.contains(c),
              onSelected: (_) => onToggle(c),
            ),
        ],
      );
}
```

## Controller leaves

The controller is an implementation detail. The lifted value is the truth.

```dart
class const SearchField({
  super.key,
  required final String query,                    // owned by the state layer
  required final ValueChanged<String> onChanged,  // intent goes back up
}) extends StatefulWidget {
  @override
  State<SearchField> createState() => _SearchFieldState();
}

class _SearchFieldState extends State<SearchField> {
  late final TextEditingController _controller = TextEditingController(text: widget.query);

  @override
  void didUpdateWidget(SearchField oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (widget.query == _controller.text) return;   // guard clause, no else
    _controller.value = TextEditingValue(
      text: widget.query,
      selection: .collapsed(offset: widget.query.length),
    );
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) =>
      TextField(controller: _controller, onChanged: widget.onChanged);
}
```

- The `State` holds only the controller, never a copy of `query` it could edit on its own.
- Dispose every controller and `FocusNode` in `dispose`, before `super.dispose()`.
- `flutter_hooks` (`useTextEditingController`, `useAnimationController`) is an acceptable way to remove this boilerplate. The same rule applies: hooks hold framework objects only, never lifted state.

## Connectors and presentational widgets

- **Connector widgets** (usually the route or page widget, or a few narrow ones under it) read the state layer: `ref.watch(...)`, `BlocBuilder`, `ListenableBuilder`. They map state to props and wire callbacks to notifier or bloc methods.
- **Presentational widgets** (everything below) take plain values and callbacks. They don't know about providers, blocs, or repositories. They're trivially const, reusable, and testable.
- Ownership is lifted. Subscriptions are narrow: connect with `select` close to where a value is displayed, so lifting state never causes whole-screen rebuilds (see `flutter-performance`).

## Composition rules

1. **Extract widgets, not methods.** A `Widget _buildHeader()` method rebuilds with its parent and can't be `const`. A `class _Header extends StatelessWidget` can be.
2. **Use `const` everywhere possible.** Enable the `prefer_const_constructors` lints.
3. **Keep `build` pure and cheap.** No I/O, no `Future`/stream creation, no controller construction.
4. **Pass only what's needed**: `user.name`, not `user`, when that's all the widget shows.
5. **Prefer composition over inheritance.** Wrap widgets. Don't subclass concrete ones.

## Forms

Form values and validation errors are lifted state. Validation is a pure function of that state.

```dart
// state layer
@freezed
class const SignUpForm({final String email = "", final bool submitted = false}) with _$SignUpForm {
  String? get emailError => switch ((submitted, email.contains("@"))) {
        (true, false) => "Enter a valid email",
        _ => null,
      };
}

// widget: controlled and deterministic
TextField(
  controller: ...,                          // controller leaf, as above
  onChanged: notifier.emailChanged,
  decoration: InputDecoration(errorText: form.emailError),
);
FilledButton(onPressed: notifier.submit, child: const Text("Sign up"));
```

Don't keep the truth in `Form`/`GlobalKey<FormState>`/`validator:`, since those store validation state inside the widget tree.

## Keys

- Most widgets don't need keys.
- Give stateful list items that reorder, insert, or remove a `ValueKey(item.id)`, so controller leaves stay attached to the right item.
- Use a `GlobalKey` only to move a subtree while keeping its state. Never create one inside `build`. `UniqueKey()` in `build` rebuilds from scratch every frame, which is almost always a bug.

## BuildContext

- `Scaffold.of(context)` with the context of the widget that creates the Scaffold fails. Use a `Builder`, or extract a child widget.
- Use `MediaQuery.sizeOf(context)` etc. rather than `MediaQuery.of(context)`. Inherited values are inputs too, so read them narrowly.
- Never store a `BuildContext`. Check `context.mounted` after async gaps (async work belongs in the state layer anyway).

## Animations

- Prefer **implicit, declarative** animations (`AnimatedContainer`, `AnimatedOpacity`, `AnimatedSwitcher`, `TweenAnimationBuilder`). The target value is an input, so the widget stays deterministic.
- Explicit `AnimationController`s are controller leaves. They animate toward a value passed in from lifted state, and they don't decide on their own what the end state is.
- Respect `MediaQuery.disableAnimationsOf(context)`.

## Review checklist

- [ ] No `setState` holding meaningful values; only controller leaves are stateful
- [ ] Widgets use primary constructors (`class const X({super.key, required final T field}) extends ...`); received collections are never mutated
- [ ] `build` is deterministic: no `DateTime.now()`, `Random`, globals, or I/O
- [ ] Presentational widgets take values and callbacks, not providers, blocs, or repositories
- [ ] Form values and validation errors live in the state layer
- [ ] Every controller/FocusNode disposed; no `_buildX()` helper methods
