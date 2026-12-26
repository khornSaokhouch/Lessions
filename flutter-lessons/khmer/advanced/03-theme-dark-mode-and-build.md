# កម្រិតខ្ពស់ ០៣: App Themes, Dark Mode និង Build APK/IPA

## 1. Light & Dark Theme ក្នុង `MaterialApp`
```dart
MaterialApp(
  theme: ThemeData.light(useMaterial3: true),
  darkTheme: ThemeData.dark(useMaterial3: true),
  themeMode: ThemeMode.system,
  home: const HomeScreen(),
)
```

## 2. Build កម្មវិធីសម្រាប់ចេញផ្សាយ
```bash
flutter build apk --release   # Android APK
flutter build ios --release   # iOS (លើ Mac ជាមួយ Xcode)
```
