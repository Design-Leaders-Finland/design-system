# design_leaders_system

The Design System of Design Leaders Finland in-house provided apps.

[![Deploy](https://github.com/Design-Leaders-Finland/design-system/actions/workflows/deploy.yml/badge.svg)](https://github.com/Design-Leaders-Finland/design-system/actions/workflows/deploy.yml)
[![Netlify Status](https://api.netlify.com/api/v1/badges/d36dc6ec-951d-4e67-92c4-850d74c94650/deploy-status)](https://app.netlify.com/projects/design-leaders-design-system/deploys)

## Features

### Design Tokens

- **Colors**: Pre-defined color palette (`AppColors`) with semantic color definitions
- **Typography**: Font sizing (`FontSize`), weights (`AppFontWeight`), line heights (`AppLineHeight`), letter spacing (`AppLetterSpacing`), and text styles (`AppTypography`, `FontFamily`)
- **Spacing**: Consistent spacing scale (`Spacing`), border radius (`AppBorderRadius`), and shadows (`AppShadow`)

### Theme

- **AppTheme**: Pre-configured light and dark themes with Material 3
- **AppColorScheme**: Theme extension for accessing custom colors
- **AppTextScheme**: Theme extension for accessing custom text styles
- **BuildContext extensions**: Convenient accessors for colors, text styles, and density

### Widgets

- **AppText**: Text widget with predefined styles (display, heading, label, body variants)
- **Buttons**: `SolidButton`, `AppOutlinedButton`, `GhostButton` with loading state support
- **Gap**: Spacing widget for consistent layout gaps

## Usage

### As a Git Dependency

Add this package to your `pubspec.yaml`:

```yaml
dependencies:
  design_leaders_system:
    git:
      url: https://github.com/Design-Leaders-Finland/design-system.git
      ref: main # or specify a tag/commit for stability
```

Using the `https` instead of `ssh` is possible as long as the repository is public.

The theme and widgets are built on [`material_ui`](https://pub.dev/packages/material_ui), not on
`package:flutter/material.dart`. Your app has to use it too, because the two libraries' types
(such as `ThemeData`) are not interchangeable:

```bash
flutter pub add material_ui
```

### Example

```dart
import 'package:material_ui/material_ui.dart';
import 'package:design_leaders_system/design_leaders_system.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: AppTheme.lightTheme,
      darkTheme: AppTheme.darkTheme,
      home: const MyHomePage(),
    );
  }
}

class MyHomePage extends StatelessWidget {
  const MyHomePage({super.key});

  @override
  Widget build(BuildContext context) {
    // Access colors via context extension
    final colors = context.colors;

    return Scaffold(
      backgroundColor: colors.background,
      body: Column(
        children: [
          AppText.heading('Hello World'),
          const Gap.md(),
          SolidButton(
            onPressed: () {},
            child: const AppText.label('Click me'),
          ),
        ],
      ),
    );
  }
}
```

## Widgetbook

Interactive [Widgetbook](https://www.widgetbook.io/) gallery for the Design
Leaders Finland design system.

```bash
# Enter the directory
cd widgetbook

# Install dependencies
flutter pub get

# Run the gallery in Chrome
flutter run -d chrome
```

The widgetbook is automatically deployed to Netlify on every push to `main` branch and can be viewed at
[`design-leaders-design-system.netlify.app`](https://design-leaders-design-system.netlify.app/) and
[`ds.designleaders.fi`](https://ds.designleaders.fi)

## Development

Prerequisites: Flutter `>=3.50.4` with Dart `^3.14.4`.

```bash
# Get dependencies
flutter pub get

# Format source
dart format --set-exit-if-changed .

# Run static analysis
flutter analyze

# Run tests
flutter test

# Build the Widgetbook release
cd widgetbook
flutter build web --release --wasm
```

Widgetbook deployment is performed by `.github/workflows/deploy.yml` on pushes to `main`. Publish package releases by tagging a reviewed commit and pin consumers to a tag or commit rather than an unreviewed branch.

## License

[Apache 2.0](LICENSE) © Design Leaders Finland
