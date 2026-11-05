---
name: flutter-theming
description: "Project theming with light and dark mode, without reading Material's theme in widgets — lib/src/core/theme/ with AppColors (raw palette named by color), AppColorPairs (one ({Color light, Color dark}) record per role), the AppColorsRef extension on WidgetRef (ref.surface, ref.textSecondary that follow the dark-mode setting), global spacing constants (spaceSM…spaceXXXL), AppTextStyles (title1-3, paragraph1-3, Bold variants, no color), AppTheme.light/dark ThemeData built from the same pairs for Flutter's built-in widgets, and a persisted DarkTheme notifier. Use when setting up a theme, adding colors, text styles, or spacings, adding dark mode, or reviewing widgets for hard-coded styles or Theme.of lookups."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You keep design tokens as plain constants in `lib/src/core/theme/`. Widgets read colors through `ref.<role>`, text styles from `AppTextStyles`, and spacing from the `space*` constants. They never call `Theme.of(context)`, and never hard-code a color or size that belongs to the design.

## Files

```
lib/src/core/theme/
  app_colors.dart          # AppColors: the raw palette
  app_color_pairs.dart     # ColorPair + AppColorPairs: light/dark color per role
  app_colors_ref.dart      # AppColorsRef on WidgetRef: ref.surface, ref.textSecondary, …
  app_spacing.dart         # spaceSM … spaceXXXL
  app_text_styles.dart     # AppTextStyles: title1 … paragraph3Bold
  app_theme.dart           # AppTheme.light / AppTheme.dark for built-in widgets
  dark_theme_provider.dart # DarkTheme: the persisted light/dark choice
```

## Palette: AppColors

Raw colors named after the color itself. They have no light or dark meaning, and widgets don't use them directly.

```dart
/// The colour palette. These are raw colours with no light or dark meaning;
/// UI code reads the themed pairs from `AppColorsRef` (`ref.surface`,
/// `ref.textSecondary`, …) instead.
abstract final class AppColors {
  // Brand.
  static const Color prussianBlue = Color(0xFF000022);
  static const Color deepNavy = Color(0xFF001242);
  static const Color oceanBlue = Color(0xFF0094C6);
  static const Color balticBlue = Color(0xFF005E7C);
  static const Color inkBlack = Color(0xFF040F16);

  // Neutrals and status colours for the light theme.
  static const Color snow = Color(0xFFF6FAFE);
  static const Color slate700 = Color(0xFF40484C);
  static const Color red = Color(0xFFBA1A1A);

  // Neutrals and status colours for the dark theme.
  static const Color frost = Color(0xFFE6EEF3);
  static const Color slate300 = Color(0xFF9DB0BC);
  static const Color sky = Color(0xFF6FC8EA);
  static const Color salmon = Color(0xFFFFB4AB);

  static const Color white = Color(0xFFFFFFFF);
}
```

## Roles: AppColorPairs

Every role the UI uses, defined once, with a palette color for each theme:

```dart
/// A colour for each theme.
typedef ColorPair = ({Color light, Color dark});

/// Every themed colour role, defined once. [AppColorsRef] reads these for
/// widgets and [AppTheme] for Flutter's built-in widgets, so the two always
/// agree.
abstract final class AppColorPairs {
  /// Page and header background.
  static const ColorPair surface = (light: AppColors.snow, dark: AppColors.prussianBlue);

  /// Main text.
  static const ColorPair textPrimary = (light: AppColors.inkBlack, dark: AppColors.frost);

  /// Captions, labels and placeholder icons.
  static const ColorPair textSecondary = (light: AppColors.slate700, dark: AppColors.slate300);

  /// Highlights that aren't text, e.g. stat bars and win dots.
  static const ColorPair primary = (light: AppColors.balticBlue, dark: AppColors.oceanBlue);

  /// Second highlight, e.g. the home team's stat bars.
  static const ColorPair accent = (light: AppColors.oceanBlue, dark: AppColors.sky);

  /// Errors and the live game label.
  static const ColorPair error = (light: AppColors.red, dark: AppColors.salmon);

  /// Text and icons on [primary].
  static const ColorPair onPrimary = (light: AppColors.white, dark: AppColors.white);
}
```

## Reading colors in widgets: AppColorsRef

```dart
/// Themed colours. Each getter picks its side of an [AppColorPairs] pair;
/// reading one watches [darkThemeProvider], so the widget rebuilds when the
/// theme changes.
extension AppColorsRef on WidgetRef {
  /// [dark] while the dark theme is on, otherwise [light].
  Color color({required Color dark, required Color light}) {
    return watch(darkThemeProvider) ? dark : light;
  }

  /// The current theme's side of [pair].
  Color pair(ColorPair pair) => color(dark: pair.dark, light: pair.light);

  /// Page and header background.
  Color get surface => pair(AppColorPairs.surface);

  /// Main text.
  Color get textPrimary => pair(AppColorPairs.textPrimary);

  /// Captions, labels and placeholder icons.
  Color get textSecondary => pair(AppColorPairs.textSecondary);

  /// Highlights that aren't text, e.g. stat bars and win dots.
  Color get primary => pair(AppColorPairs.primary);

  /// Second highlight, e.g. the home team's stat bars.
  Color get accent => pair(AppColorPairs.accent);

  /// Errors and the live game label.
  Color get error => pair(AppColorPairs.error);

  /// Text and icons on [primary].
  Color get onPrimary => pair(AppColorPairs.onPrimary);
}
```

- A widget that needs a themed color is a `ConsumerWidget` and reads `ref.textSecondary`, `ref.primary`, and so on. That's the only reason many row and section components are `ConsumerWidget`s.
- One-off light/dark values that aren't a role use `ref.color(dark: …, light: …)`.
- Adding a role means three edits: a pair in `AppColorPairs`, a getter in `AppColorsRef`, and (if built-in widgets need it) a slot in `AppTheme`.

## Spacing

```dart
// Spacing scale for padding, margins and gaps.

const double spaceSM = 4;
const double spaceMD = 8;
const double spaceLG = 12;
const double spaceXL = 16;
const double spaceXXL = 24;
const double spaceXXXL = 32;
```

Spacings are plain global constants: `padding: const .symmetric(horizontal: spaceXL, vertical: spaceMD)`, `const SizedBox(width: spaceMD)`. Layout sizes specific to one component, such as a column width shared by rows and their header, are global constants in that component's file (`const double leaderRankWidth = 28;`).

## Text styles: AppTextStyles

```dart
/// Every text style the app uses, as constants. `1` is the biggest, `3` the
/// smallest; each has a bold variant.
///
/// No colour is set, so text uses the default text colour unless a
/// `copyWith(color: ref.…)` adds one.
abstract final class AppTextStyles {
  static const TextStyle title1 = TextStyle(fontSize: 24, fontWeight: .w500);
  static const TextStyle title2 = TextStyle(fontSize: 20, fontWeight: .w500);
  static const TextStyle title3 = TextStyle(fontSize: 16, fontWeight: .w500);

  static const TextStyle title1Bold = TextStyle(fontSize: 24, fontWeight: .w700);
  static const TextStyle title2Bold = TextStyle(fontSize: 20, fontWeight: .w700);
  static const TextStyle title3Bold = TextStyle(fontSize: 16, fontWeight: .w700);

  static const TextStyle paragraph1 = TextStyle(fontSize: 16, fontWeight: .w400);
  static const TextStyle paragraph2 = TextStyle(fontSize: 14, fontWeight: .w400);
  static const TextStyle paragraph3 = TextStyle(fontSize: 12, fontWeight: .w400);

  static const TextStyle paragraph1Bold = TextStyle(fontSize: 16, fontWeight: .w700);
  static const TextStyle paragraph2Bold = TextStyle(fontSize: 14, fontWeight: .w700);
  static const TextStyle paragraph3Bold = TextStyle(fontSize: 12, fontWeight: .w700);
}
```

- Name styles after the design system's scale. Here, that's `title`/`paragraph` 1–3 with bold variants.
- Styles carry no color. The default comes from the theme, and secondary text adds one: `AppTextStyles.paragraph3.copyWith(color: ref.textSecondary)`.

## Built-in widgets: AppTheme

`NavigationBar`, `SegmentedButton`, `Switch`, chips, and progress indicators read `ThemeData`. Build both themes from the same pairs:

```dart
/// Themes for Flutter's built-in widgets, built from the same
/// [AppColorPairs] as [AppColorsRef]. App code uses `ref.<colour>` and
/// [AppTextStyles] instead of reading the theme.
abstract final class AppTheme {
  static final ThemeData light = ThemeData(
    // The seed fills the roles not set below, e.g. container colours.
    colorScheme: ColorScheme.fromSeed(seedColor: AppColorPairs.primary.light).copyWith(
      primary: AppColorPairs.primary.light,
      onPrimary: AppColorPairs.onPrimary.light,
      tertiary: AppColorPairs.accent.light,
      surface: AppColorPairs.surface.light,
      onSurface: AppColorPairs.textPrimary.light,
      onSurfaceVariant: AppColorPairs.textSecondary.light,
      error: AppColorPairs.error.light,
    ),
    textTheme: _textTheme,
  );

  static final ThemeData dark = ThemeData(
    colorScheme: ColorScheme.fromSeed(
      seedColor: AppColorPairs.primary.dark,
      brightness: .dark,
    ).copyWith(
      primary: AppColorPairs.primary.dark,
      onPrimary: AppColorPairs.onPrimary.dark,
      tertiary: AppColorPairs.accent.dark,
      surface: AppColorPairs.surface.dark,
      onSurface: AppColorPairs.textPrimary.dark,
      onSurfaceVariant: AppColorPairs.textSecondary.dark,
      error: AppColorPairs.error.dark,
    ),
    textTheme: _textTheme,
  );

  // label* stay Flutter's defaults: buttons, chips and navigation labels
  // use them and keep their look.
  static const TextTheme _textTheme = TextTheme(
    headlineSmall: AppTextStyles.title1,
    titleLarge: AppTextStyles.title2,
    titleMedium: AppTextStyles.title3,
    bodyLarge: AppTextStyles.paragraph1,
    bodyMedium: AppTextStyles.paragraph2,
    bodySmall: AppTextStyles.paragraph3,
  );
}
```

## Dark mode: DarkTheme

```dart
/// Whether the dark theme is on. Starts light; the choice is saved and
/// restored on the next launch.
@Riverpod(keepAlive: true)
class DarkTheme extends _$DarkTheme {
  /// Preferences key the choice is saved under.
  static const String storageKey = "dark_theme";

  @override
  bool build() => ref.watch(sharedPreferencesProvider).getBool(storageKey) ?? false;

  /// Switches the theme at once and saves the choice in the background.
  void set(bool dark) {
    state = dark;
    unawaited(_save(dark));
  }

  /// A failed write keeps the theme for this session and is logged; the
  /// app then starts with the previous choice next time.
  Future<void> _save(bool dark) async {
    final Result<void> result = await Result.guard(
      ref.read(sharedPreferencesProvider).setBool(storageKey, dark),
    );
    switch (result) {
      case Ok():
        break;
      case Err(:final failure):
        log("Saving the theme failed", error: failure);
    }
  }
}
```

- `main.dart` includes `DarkTheme.storageKey` in the shared preferences `allowList` (see `flutter-project-layout`).
- `App` passes `theme: AppTheme.light, darkTheme: AppTheme.dark, themeMode: ref.watch(darkThemeProvider) ? .dark : .light`.
- A settings component toggles it: `SwitchListTile(value: ref.watch(darkThemeProvider), onChanged: ref.read(darkThemeProvider.notifier).set)`.
- Assets with light and dark variants follow the same provider. For example, `TeamLogo` swaps a `…_light.svg` URL for `…_dark.svg` with `switch (ref.watch(darkThemeProvider))`.

## Using it in a component

```dart
class const LeaderRow({
  super.key,
  required final int rank,
  required final StatLeader leader,
  required final LeaderCategory category,
  final VoidCallback? onTap,
}) extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final String name = "${leader.firstName.value} ${leader.lastName.value}";

    return InkWell(
      onTap: onTap,
      child: Padding(
        padding: const .symmetric(horizontal: spaceXL, vertical: spaceMD),
        child: Row(
          children: [
            SizedBox(
              width: leaderRankWidth,
              child: Text(
                "$rank",
                style: AppTextStyles.title3Bold.copyWith(color: ref.textSecondary),
              ),
            ),
            const SizedBox(width: spaceMD),
            Expanded(child: Text(name, maxLines: 1, overflow: .ellipsis, style: AppTextStyles.title3Bold)),
            Text(category.format(leader.value), style: AppTextStyles.title2Bold),
          ],
        ),
      ),
    );
  }
}
```

## Rules

- Colors come from `ref.<role>` (or `ref.color(dark:, light:)`). Never use `AppColors.*` in widgets, `Colors.*`, `Color(0x…)`, or `Theme.of(context)`.
- Text styles come from `AppTextStyles`, with `copyWith` for color or one-off tweaks.
- Spacing comes from the `space*` constants.
- `AppTheme` exists only for Flutter's built-in widgets. Don't read it back in app code.
- Check that each role's text/background pair meets contrast (4.5:1 for body text) in both themes when changing the palette (see `flutter-accessibility`).

## Review checklist

- [ ] Every themed color is an `AppColorPairs` role read with `ref.<role>`
- [ ] No `AppColors.*`, `Colors.*`, `Color(0x…)`, or `Theme.of(context)` in widgets
- [ ] Text uses `AppTextStyles`; spacing uses `space*`
- [ ] New roles are added to `AppColorPairs`, `AppColorsRef`, and (if needed) `AppTheme`
- [ ] Both themes checked
