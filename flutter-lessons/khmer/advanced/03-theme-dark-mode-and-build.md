# កម្រិតខ្ពស់ ០៣: Theme, Dark Mode និងការ Build សម្រាប់ Release

## ពន្យល់ឱ្យងាយយល់
កម្មវិធីដែលមានគុណភាពល្អអនុញ្ញាតឱ្យអ្នកប្រើប្តូរយ៉ាងងាយស្រួលរវាង **Light Mode** និង **Dark Mode** ដោយមិនបាច់កំណត់ពណ៌ដោយដៃលើគ្រប់អេក្រង់ឡើយ។ `ThemeData` និង `ColorScheme.fromSeed` របស់ Flutter បង្កើតក្ដារពណ៌ស៊ីសង្វាក់គ្នាសម្រាប់កម្មវិធីទាំងមូលដោយស្វ័យប្រវត្តិ។

នៅពេលកម្មវិធីរបស់អ្នកស្អាត និងដំណើរការល្អហើយ ជំហានចុងក្រោយគឺ **ការ Build កំណែ Release** (ដូចជា Android `.apk` / `.aab`, iOS ឬ Web) ដើម្បីចែករំលែក ឬដាក់លើ App Store / Play Store។

---

## ១. ការកំណត់ Light & Dark Themes ជាមួយ Material 3
ប្រើ `ColorScheme.fromSeed` ក្នុង `MaterialApp` ដើម្បីបង្កើតពណ៌សម្រាប់ប៊ូតុង AppBar និង Card ដោយស្វ័យប្រវត្តិ។

```dart
MaterialApp(
  title: 'Themed App',
  themeMode: ThemeMode.system, // ដើរតាមការកំណត់ទូរស័ព្ទ (ឬ .light / .dark)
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

## ២. ការប្រើប្រាស់ពណ៌ Theme ក្នុង Widgets
ជំនួសឱ្យការសរសេរ `Colors.indigo` គ្រប់ទីកន្លែង (ដែលនឹងខូចក្នុង Dark Mode!) សូមអានពណ៌ពី `Theme.of(context)`។

```dart
Container(
  padding: const EdgeInsets.all(16),
  decoration: BoxDecoration(
    // ប្តូរពណ៌ដោយស្វ័យប្រវត្តិរវាង Light និង Dark Mode!
    color: Theme.of(context).colorScheme.primaryContainer,
    borderRadius: BorderRadius.circular(12),
  ),
  child: Text(
    'កាតសម្របតាម Theme',
    style: Theme.of(context).textTheme.titleMedium?.copyWith(
          color: Theme.of(context).colorScheme.onPrimaryContainer,
        ),
  ),
)
```

---

## ៣. ការ Build ឯកសារ Release
Debug build មានទំហំធំ និងយឺត ព្រោះវាភ្ជាប់ឧបករណ៍ Hot Reload។ ត្រូវ Build ជា **Release** mode ជានិច្ចមុនពេលចែករំលែក ឬបោះពុម្ព។

```bash
# សម្អាត Cache Build ចាស់ជាមុនសិន
flutter clean
flutter pub get

# Android APK (សម្រាប់តេស្ត ឬចែករំលែកផ្ទាល់)
flutter build apk --release
# ទីតាំងឯកសារ៖ build/app/outputs/flutter-apk/app-release.apk

# Android App Bundle (តម្រូវសម្រាប់ Google Play Store)
flutter build appbundle --release

# Web build (HTML/JS/CSS សម្រាប់ដាក់លើ Firebase, Vercel, GitHub Pages)
flutter build web --release

# iOS build (ត្រូវការ macOS + Xcode)
flutter build ios --release
```

---

## តារាងសង្ខេប៖ ពាក្យបញ្ជា Theming និង Build

| ពាក្យបញ្ជា / Property | មុខងារ |
| :--- | :--- |
| `ThemeData(useMaterial3: true, ...)` | កំណត់រចនាប័ទ្ម Material 3 ទូទាំងកម្មវិធី |
| `ThemeMode.system` / `.light` / `.dark` | គ្រប់គ្រង Mode Theme ដែលកំពុងប្រើ |
| `Theme.of(context).colorScheme` | ទាញពណ៌ Theme ដែលសម្របខ្លួនក្នុង Widget ណាមួយ |
| `flutter build apk --release` | Build Android APK ដែលអាចដំឡើងបាន |
| `flutter build appbundle --release` | Build `.aab` សម្រាប់ Google Play Store |
| `flutter build web --release` | Compile កម្មវិធី Web ចូលក្នុង `build/web/` |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** ជៀសវាងការកំណត់ `Colors.black` ថេរសម្រាប់អក្សរ ឬ `Colors.white` សម្រាប់ផ្ទៃ! ប្រសិនបើអ្នកប្រើបើក Dark Mode អក្សរខ្មៅលើផ្ទៃខ្មៅនឹងមើលមិនឃើញទេ។ សូមប្រើ `Theme.of(context).colorScheme` ជំនួសវិញ។

> **Tip:** មុនពេលបោះពុម្ពលើ Google Play ឬ App Store សូម Update `version:` ក្នុង `pubspec.yaml` (ឧ. `1.0.1+2` ដែល `1.0.1` ជាឈ្មោះកំណែ ហើយ `2` ជាលេខ Build)។

> **Tip:** សាកល្បង `--release` APK របស់អ្នកលើទូរស័ព្ទពិតមុនពេលចែកចាយ—Bug ខ្លះ (ដូចជាខ្វះ Permission អ៊ីនធឺណិត) បង្ហាញតែក្នុង Release mode មិនបង្ហាញក្នុង Debug mode ទេ!

---

## លំហាត់អនុវត្ត
១. នៅក្នុងកម្មវិធី Todo App (ឬគម្រោង Flutter ណាមួយ) បន្ថែមទាំង `theme:` និង `darkTheme:` ដោយប្រើ `ColorScheme.fromSeed(seedColor: Colors.teal, ...)`។
២. បន្ថែម State `bool _isDark = false` ជាមួយ `Switch` ក្នុង `AppBar` ដើម្បីបិទបើក `themeMode` រវាង `ThemeMode.light` និង `ThemeMode.dark`។
៣. កែប្រែ `Text` ឬ `Container` យ៉ាងតិចមួយឱ្យប្រើ `Theme.of(context).colorScheme.primaryContainer`។
៤. រត់ `flutter build web --release` (ឬ `flutter build apk --release` ប្រសិនបើមាន Android SDK) ហើយស្វែងរក Folder លទ្ធផលដែលបានបង្កើត។
