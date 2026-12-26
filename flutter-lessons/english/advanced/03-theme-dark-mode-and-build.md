# Advanced 03: App Themes, Dark Mode & Building APK/IPA

## 1. Light & Dark Theme in `MaterialApp`
```dart
MaterialApp(
  theme: ThemeData.light(useMaterial3: true),
  darkTheme: ThemeData.dark(useMaterial3: true),
  themeMode: ThemeMode.system,
  home: const HomeScreen(),
)
```

## 2. Build for Release
```bash
flutter build apk --release   # Android APK
flutter build ios --release   # iOS (on Mac with Xcode)
```
