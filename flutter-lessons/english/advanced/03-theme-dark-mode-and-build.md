# Advanced 03: App Theme, Dark Mode & Building for Release

## In Simple Words
Polished apps let users switch comfortably between **Light Mode** and **Dark Mode** without hardcoding colors on every screen. Flutter's `ThemeData` and `ColorScheme.fromSeed` automatically generate a cohesive color palette for your entire app.

Once your app looks great, the final step is **building a release binary** (like an Android `.apk` / `.aab`, iOS build, or Web bundle) to share or publish to app stores.

---

## 1. Configuring Light & Dark Themes with Material 3
Use `ColorScheme.fromSeed` in `MaterialApp` to generate harmonious colors for buttons, app bars, and cards automatically.

```dart
MaterialApp(
  title: 'Themed App',
  themeMode: ThemeMode.system, // Follows phone setting (or .light / .dark)
  theme: ThemeData(
    useMaterial3: true,
    colorScheme: ColorScheme.fromSeed(
      seedColor: Colors.indigo,
      brightness: Brightness.light,
    ),
  ),
  darkTheme: ThemeData(
    useMaterial3: true,
    colorScheme: ColorScheme.fromSeed(
      seedColor: Colors.indigo,
      brightness: Brightness.dark,
    ),
  ),
  home: const HomePage(),
)
```

---

## 2. Using Theme Colors Inside Widgets
Instead of writing `Colors.indigo` everywhere (which breaks in Dark Mode!), read colors from `Theme.of(context)`.

```dart
Container(
  padding: const EdgeInsets.all(16),
  decoration: BoxDecoration(
    // Automatically adapts between Light and Dark Mode!
    color: Theme.of(context).colorScheme.primaryContainer,
    borderRadius: BorderRadius.circular(12),
  ),
  child: Text(
    'Adaptive Card',
    style: Theme.of(context).textTheme.titleMedium?.copyWith(
          color: Theme.of(context).colorScheme.onPrimaryContainer,
        ),
  ),
)
```

---

## 3. Building Release Artifacts
Debug builds are large and slow because they include Hot Reload tools. Always build in **release** mode before sharing or publishing.

```bash
# Clean old build caches first (good practice before release)
flutter clean
flutter pub get

# Android APK (for direct testing/sharing)
flutter build apk --release
# Output: build/app/outputs/flutter-apk/app-release.apk

# Android App Bundle (required for Google Play Store)
flutter build appbundle --release

# Web build (static HTML/JS/CSS for hosting on Firebase, Vercel, GitHub Pages)
flutter build web --release

# iOS build (requires macOS + Xcode)
flutter build ios --release
```

---

## Quick Reference: Theming & Build Commands

| Command / Property | Purpose |
| :--- | :--- |
| `ThemeData(useMaterial3: true, ...)` | Configures app-wide Material 3 styling |
| `ThemeMode.system` / `.light` / `.dark` | Controls active theme mode |
| `Theme.of(context).colorScheme` | Accesses adaptive theme colors in any widget |
| `flutter build apk --release` | Builds installable Android APK |
| `flutter build appbundle --release` | Builds `.aab` for Google Play Store |
| `flutter build web --release` | Compiles web app into `build/web/` |

---

## Common Mistakes & Tips

> **Tip:** Avoid hardcoding `Colors.black` for text or `Colors.white` for backgrounds! If a user turns on Dark Mode, black text on a dark background becomes unreadable. Use `Theme.of(context).colorScheme` instead.

> **Tip:** Before publishing to Google Play or the App Store, update your app's `version:` in `pubspec.yaml` (e.g., `1.0.1+2`, where `1.0.1` is the version name and `2` is the build number).

> **Tip:** Test your `--release` APK on a real phone before distributing it—some bugs (like missing internet permissions or ProGuard issues) only show up in release mode, not debug mode!

---

## Mini Exercise
1. In your Todo App (or any Flutter project), add both `theme:` and `darkTheme:` using `ColorScheme.fromSeed(seedColor: Colors.teal, ...)`.
2. Add a `bool _isDark = false` state (or Provider) with a `Switch` in the `AppBar` to toggle `themeMode` between `ThemeMode.light` and `ThemeMode.dark`.
3. Update at least one `Text` or `Container` to use `Theme.of(context).colorScheme.primaryContainer`.
4. Run `flutter build web --release` (or `flutter build apk --release` if Android SDK is installed) and locate the generated output folder.
