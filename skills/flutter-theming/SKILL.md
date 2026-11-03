---
name: flutter-theming
description: "Project theming without Material's theme machinery — one file (core/theme/app_theme.dart) with an AppColors class of static const Colors, global const double spacings (spacingSm, spacingMd), and an AppTheme class holding static const TextStyles named exactly as in the project's design language (headingLarge, bodyRegular, caption), plus a minimal ThemeData only for the Material widgets still in use. Widgets use the constants directly instead of Theme.of(context), ColorScheme roles, TextTheme, or ThemeExtension. Covers fonts, copyWith overrides, adding tokens, and keeping hard-coded hex values and numbers out of widgets. Use when setting up an app theme, adding colors, text styles, or spacings, or reviewing widgets for hard-coded styles."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.3.0"
---

**Persona:** You keep design tokens in one plain file of constants, named the way the design file names them. Widgets reference `AppColors.primary`, `AppTheme.bodyRegular`, and `spacingMd` directly. Material's `ColorScheme` roles, `TextTheme` slots, and `ThemeExtension` boilerplate aren't the source of truth.

## The theme file (core/theme/app_theme.dart)

Everything lives in this one file: colors, spacings, text styles, and the small bit of Material glue.

```dart
import "package:flutter/material.dart";

/// Every color in the project, named as in the design file.
abstract final class AppColors {
  static const Color primary = Color(0xFF3D5AFE);
  static const Color onPrimary = Color(0xFFFFFFFF);
  static const Color background = Color(0xFFF7F7F9);
  static const Color surface = Color(0xFFFFFFFF);
  static const Color textPrimary = Color(0xFF15161A);
  static const Color textSecondary = Color(0xFF5C5F6A);
  static const Color border = Color(0xFFE3E4E8);
  static const Color success = Color(0xFF2E7D32);
  static const Color error = Color(0xFFD32F2F);
}

// Every spacing in the project: plain global constants.
const double spacingXxs = 2;
const double spacingXs = 4;
const double spacingSm = 8;
const double spacingMd = 16;
const double spacingLg = 24;
const double spacingXl = 32;

/// Text styles named as in the design file, plus the Material glue.
abstract final class AppTheme {
  static const String fontFamily = "Inter";

  static const TextStyle headingLarge = TextStyle(
    fontFamily: fontFamily,
    fontSize: 32,
    height: 40 / 32,            // line height from the design (40px)
    fontWeight: .w700,
    letterSpacing: -0.5,
    color: AppColors.textPrimary,
  );
  static const TextStyle headingSmall = TextStyle(
    fontFamily: fontFamily,
    fontSize: 20,
    height: 28 / 20,
    fontWeight: .w600,
    color: AppColors.textPrimary,
  );
  static const TextStyle bodyRegular = TextStyle(
    fontFamily: fontFamily,
    fontSize: 16,
    height: 24 / 16,
    fontWeight: .w400,
    color: AppColors.textPrimary,
  );
  static const TextStyle caption = TextStyle(
    fontFamily: fontFamily,
    fontSize: 12,
    height: 16 / 12,
    fontWeight: .w500,
    color: AppColors.textSecondary,
  );

  /// Only what Material widgets (Scaffold, TextField, buttons) read. Not a place to define styles.
  static final ThemeData material = ThemeData(
    fontFamily: fontFamily,
    scaffoldBackgroundColor: AppColors.background,
    colorScheme: .fromSeed(seedColor: AppColors.primary, primary: AppColors.primary, error: AppColors.error),
    textTheme: const TextTheme(bodyMedium: bodyRegular),
  );
}
```

```dart
MaterialApp.router(theme: AppTheme.material, routerConfig: router);
```

The rules:

- **Colors** are `static const Color` fields on `AppColors`. Names come from the design file (`textSecondary`, `brandBlue`, `danger`), not from Material roles.
- **Spacings** are global `const double`s (`spacingSm`, `spacingMd`), named after the design's spacing scale.
- **Text styles** are `static const TextStyle` fields on `AppTheme`, using **exactly the names in the design language**. If Figma says "Heading/Large" and "Body/Regular", the fields are `headingLarge` and `bodyRegular`. Each style carries its font family, size, line height (`height: lineHeightPx / fontSize`), weight, letter spacing, and default color.
- **`AppTheme.material`** is the only `ThemeData`. It holds just enough for the Material widgets you still use to match the constants. Don't add component themes or `ThemeExtension`s to it.
- **Adding a token** means adding one constant to this file. Never declare colors, sizes, or text styles inside feature folders.

## Using it in widgets

```dart
class PriceRow extends StatelessWidget {
  const PriceRow({super.key, required this.label, required this.price, required this.isOnSale});
  final String label;
  final String price;
  final bool isOnSale;

  @override
  Widget build(BuildContext context) => Container(
        padding: const .symmetric(horizontal: spacingMd, vertical: spacingSm),
        decoration: BoxDecoration(
          color: AppColors.surface,
          border: .all(color: AppColors.border),
          borderRadius: .circular(spacingSm),
        ),
        child: Row(
          spacing: spacingSm,
          children: [
            Expanded(child: Text(label, style: AppTheme.bodyRegular)),
            Text(price, style: AppTheme.headingSmall.copyWith(color: isOnSale ? AppColors.error : null)),
          ],
        ),
      );
}
```

- Reference constants directly. No `Theme.of(context).colorScheme...` or `Theme.of(context).textTheme...` lookups. That also means less rebuild coupling to `Theme`.
- Everything is `const`, so widgets that use only these constants stay `const`-constructible.
- Use `copyWith` for one-off variations (`AppTheme.bodyRegular.copyWith(color: AppColors.error)`). If the same variation appears in three places, it's a design token: add it to the file with its design name.
- **No raw values in widgets.** No `Color(0xFF...)`, no `Colors.blue`, no `fontSize: 14`, no `EdgeInsets.all(12)` with a magic number. Use a constant, or add one.

## Fonts

- Bundle font files under `assets/fonts/` and declare them in `pubspec.yaml` under `flutter: fonts:`, using the family name that `AppTheme.fontFamily` refers to.
- Don't fetch fonts at runtime.

## Text scaling and accessibility

- Explicit `fontSize`s still scale with the user's text-size setting (`TextScaler`). Never disable it globally (see `flutter-accessibility`).
- Check that each text/background pair in `AppColors` meets contrast requirements (4.5:1 for body text) when adding colors.

## Dark mode

Static constants mean one palette. If the design has a dark mode, it defines a second set of colors. Ask before adding it, because it changes this pattern: the colors then have to be resolved at runtime instead of being plain constants.

## Review checklist

- [ ] All colors, spacings, and text styles come from `core/theme/app_theme.dart`
- [ ] Text style names match the design file's names
- [ ] No `Color(0x...)`, `Colors.*`, raw `fontSize`, or magic-number paddings in widgets
- [ ] No `Theme.of(context)` lookups for colors or text styles; no `ThemeExtension`
- [ ] `AppTheme.material` only contains what Material widgets need
