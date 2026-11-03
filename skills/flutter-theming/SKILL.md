---
name: flutter-theming
description: "Flutter theming and design systems with Material 3 — ThemeData, ColorScheme.fromSeed, light/dark/system ThemeMode, TextTheme and Google Fonts, component themes (FilledButtonTheme, InputDecorationTheme, CardTheme), ThemeExtension for custom design tokens, reading the theme via Theme.of(context).colorScheme, dynamic color, Cupertino adaptation, and avoiding hard-coded colors and sizes. Use when setting up an app theme, adding dark mode, building a design system, or reviewing widgets with hard-coded styles."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.2.0"
---

**Persona:** You define style once, in the theme. Widgets read semantic roles (`colorScheme.primary`, `textTheme.titleMedium`), never raw hex values or font sizes.

## App theme setup

```dart
// core/theme/app_theme.dart
abstract final class AppTheme {
  static const _seed = Color(0xFF3D5AFE);

  static ThemeData light() => _base(.fromSeed(seedColor: _seed));
  static ThemeData dark() =>
      _base(.fromSeed(seedColor: _seed, brightness: .dark));

  static ThemeData _base(ColorScheme scheme) {
    final text = Typography.material2021(platform: defaultTargetPlatform).black; // or GoogleFonts.interTextTheme()
    return ThemeData(
      colorScheme: scheme,
      textTheme: text.apply(bodyColor: scheme.onSurface, displayColor: scheme.onSurface),
      filledButtonTheme: FilledButtonThemeData(
        style: FilledButton.styleFrom(minimumSize: const .fromHeight(48)),
      ),
      inputDecorationTheme: const InputDecorationTheme(border: OutlineInputBorder()),
      extensions: [
        switch (scheme.brightness) {
          .light => AppColors.light,     // AppColors stays longhand: the list expects ThemeExtension
          .dark => AppColors.dark,
        },
      ],
    );
  }
}

MaterialApp.router(
  theme: AppTheme.light(),
  darkTheme: AppTheme.dark(),
  themeMode: .system,   // or from user settings
  routerConfig: router,
);
```

- Material 3 is the default (`useMaterial3: true`). Build on `ColorScheme.fromSeed` so you get a full accessible palette for both modes.
- When designers supply exact colors, use `ColorScheme.fromSeed(...).copyWith(primary: ..., secondary: ...)`, or construct a full `ColorScheme(...)` with every role.

## Using the theme in widgets

```dart
final colors = Theme.of(context).colorScheme;
final text = Theme.of(context).textTheme;

Text("Total", style: text.titleMedium?.copyWith(color: colors.onSurfaceVariant));
DecoratedBox(decoration: BoxDecoration(color: colors.surfaceContainerHigh));
```

- Pair every color with its `on` color: text on `primary` uses `onPrimary`, text on `surface` uses `onSurface`.
- Use the surface container roles (`surfaceContainerLowest` … `surfaceContainerHighest`) for elevation and grouping. Don't tint backgrounds with opacity.
- Use `color.withValues(alpha: ...)`. `withOpacity` is deprecated.
- Style a single widget with `copyWith` on the theme value. If the same override appears in three places, move it into a component theme.

## Custom tokens with ThemeExtension

```dart
@immutable
class AppColors extends ThemeExtension<AppColors> {
  const AppColors({required this.success, required this.warning});
  final Color success;
  final Color warning;

  static const light = AppColors(success: Color(0xFF2E7D32), warning: Color(0xFFF9A825));
  static const dark = AppColors(success: Color(0xFF81C784), warning: Color(0xFFFFD54F));

  @override
  AppColors copyWith({Color? success, Color? warning}) =>
      AppColors(success: success ?? this.success, warning: warning ?? this.warning);

  @override
  AppColors lerp(AppColors? other, double t) => switch (other) {
        null => this,
        AppColors(success: final s, warning: final w) =>
          AppColors(success: Color.lerp(success, s, t)!, warning: Color.lerp(warning, w, t)!),
      };
}

// usage
final appColors = Theme.of(context).extension<AppColors>()!;
```

Use extensions for brand roles that M3 doesn't have (success, warning, chart palettes) and for spacing/radius tokens if you want them themeable. Otherwise, plain `abstract final class Spacing { static const md = 16.0; }` is fine.

## Dark mode checklist

- [ ] No hard-coded `Colors.white`/`Colors.black` for backgrounds or text
- [ ] Images and illustrations still have enough contrast (provide dark variants if needed)
- [ ] Status bar icons adapt (`AppBar` handles this; for custom screens, use `AnnotatedRegion<SystemUiOverlayStyle>`)
- [ ] Previewed in both modes, plus a golden test per mode for key screens

## Fonts

- Bundle fonts in `pubspec.yaml` under `flutter: fonts:` for offline reliability. When using `google_fonts`, set `GoogleFonts.config.allowRuntimeFetching = false` in production and bundle the font files.
- Never hard-code `fontSize` in widgets. Pick the closest `textTheme` role so text scaling and theming keep working.

## Platform adaptation

- `ThemeData.platform` and `.adaptive()` constructors (`Switch.adaptive`, `CircularProgressIndicator.adaptive`) give iOS-flavoured controls where that matters.
- Use `CupertinoApp` only for apps that are fully iOS-styled. Most apps use Material with adaptive touches.

## Dynamic color (Android 12+)

The `dynamic_color` package provides `DynamicColorBuilder`, which hands you the wallpaper-based `ColorScheme`s. Fall back to your seed scheme when it returns null.
