---
name: flutter-widgets
description: "Flutter widget design and composition — StatelessWidget vs StatefulWidget, State lifecycle (initState, didUpdateWidget, didChangeDependencies, dispose), extracting widgets instead of helper methods, const constructors, keys (ValueKey, ObjectKey, GlobalKey), BuildContext rules, InheritedWidget, controllers (TextEditingController, AnimationController, ScrollController) and their disposal, forms and validation, implicit vs explicit animations, and Material 3 components. Use when building, splitting, or reviewing widgets, or when fixing lifecycle bugs and leaked controllers."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.1.0"
---

**Persona:** You build small, const-friendly widgets that each do one thing. `build` is a pure function of configuration and state, and everything with a lifecycle gets disposed.

## Choosing a widget type

- **StatelessWidget**: everything comes from the constructor or from inherited state (Theme, providers).
- **StatefulWidget**: owns ephemeral UI state (an animation, text input, a toggle that nobody else cares about) or objects that need disposal (controllers, focus nodes, subscriptions).
- App/business state belongs in your state-management layer, not in `State` (see `flutter-state-management`).

## Composition rules

1. **Extract widgets, not methods.** A `Widget _buildHeader()` method rebuilds whenever its parent does and can't be `const`. A `class _Header extends StatelessWidget` gets its own element, can be `const`, and rebuilds independently.
2. **Use `const` constructors everywhere you can.** A const subtree is skipped during rebuilds. Enable the `prefer_const_constructors` lints.
3. **Keep `build` pure and cheap.** No I/O, no `Future` creation, no controller construction, no heavy computation in `build`. It can run every frame.
4. **Pass only what's needed.** Give a child `user.name`, not the whole `user`, when that's all it shows. That narrows its rebuilds.
5. **Prefer composition over inheritance.** Don't subclass concrete widgets. Wrap them.

## State lifecycle

```dart
class _SearchBoxState extends State<SearchBox> {
  late final TextEditingController _controller;
  late final FocusNode _focus;

  @override
  void initState() {
    super.initState();
    _controller = TextEditingController(text: widget.initial);
    _focus = FocusNode();
  }

  @override
  void didUpdateWidget(SearchBox oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (oldWidget.initial != widget.initial) _controller.text = widget.initial;
  }

  @override
  void dispose() {
    _controller.dispose();
    _focus.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) =>
      TextField(controller: _controller, focusNode: _focus);
}
```

- Create controllers in `initState` (or as `late final` field initializers), and dispose them in `dispose` before `super.dispose()`.
- Don't read InheritedWidgets (`Theme.of`, `MediaQuery.of`, providers) in `initState`. Read them in `build`, or in `didChangeDependencies`.
- React to new constructor arguments in `didUpdateWidget`. Forgetting this is a classic source of stale state.
- `setState` only synchronously changes fields and should be small. Never call it after `dispose` (check `mounted` after awaits).

## Keys

- Most widgets don't need keys.
- Add a `ValueKey(item.id)` to children of lists that reorder, insert, or remove items while holding state. Without keys, state sticks to positions instead of items.
- Use a `GlobalKey` only to reach a `State` from outside (e.g. `FormState`) or to move a subtree while keeping its state. GlobalKeys are expensive, so never create one inside `build`.
- `UniqueKey()` inside `build` forces a rebuild from scratch every frame. That's almost always a bug.

## BuildContext

- A `context` belongs to the widget whose `build` received it. `Scaffold.of(context)` called with the same widget's context that creates the Scaffold fails. Use a `Builder`, or extract a child widget.
- Use `MediaQuery.sizeOf(context)` / `MediaQuery.paddingOf(context)` instead of `MediaQuery.of(context).size`, so the widget only rebuilds when that one property changes.
- Don't store a `BuildContext` in a field or use it after an async gap without a `mounted` check.

## Forms

```dart
final _formKey = GlobalKey<FormState>(); // a field on State, not created in build

Form(
  key: _formKey,
  child: TextFormField(
    validator: (v) => (v == null || v.isEmpty) ? 'Required' : null,
    autovalidateMode: AutovalidateMode.onUserInteraction,
  ),
);
// on submit:
if (_formKey.currentState!.validate()) { ... }
```

## Animations

- Use implicit animations first: `AnimatedContainer`, `AnimatedOpacity`, `AnimatedSwitcher`, `TweenAnimationBuilder`. They need no controller.
- Use explicit animations (`AnimationController` with `SingleTickerProviderStateMixin`) for repeating, chained, or gesture-driven motion. Use `AnimatedBuilder` with a `child:` so the static subtree isn't rebuilt every frame.
- Respect `MediaQuery.disableAnimationsOf(context)`.

## Review checklist

- [ ] No `_buildX()` helper methods returning big subtrees; extracted widgets instead
- [ ] `const` used wherever possible
- [ ] Every controller/FocusNode/subscription disposed
- [ ] Keys on stateful list items that reorder
- [ ] No work, Futures, or controllers created in `build`
