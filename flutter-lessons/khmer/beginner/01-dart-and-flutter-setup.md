# កម្រិតដំបូង ០១: មូលដ្ឋាន Dart និងការដំឡើង Flutter

## 1. តើ Flutter ជាអ្វី?
**Flutter** គឺជា UI toolkit របស់ Google សម្រាប់បង្កើតកម្មវិធី **iOS, Android, Web និង Desktop** ពីកូដ **Dart** តែមួយ។

## 2. មូលដ្ឋាន Dart ខ្លីៗ
```dart
void main() {
  final String appName = "My App";
  int count = 1;
  List<String> items = ["ប៉ោម", "ចេក"];

  print("សូមស្វាគមន៍មកកាន់ $appName ($count)");
}
```

## 3. បង្កើត និងដំណើរការកម្មវិធីដំបូង
```bash
flutter doctor                  # ពិនិត្យការដំឡើង SDK
flutter create my_first_app      # បង្កើតគម្រោង
cd my_first_app
flutter run                     # ដំណើរការលើ Simulator/ទូរស័ព្ទ/Chrome
```

## លំហាត់អនុវត្ត
បើក `lib/main.dart`, ប្តូរ `Text` ទៅ `"សួស្តី Flutter!"`, រួចចុច `r` ក្នុង Terminal សម្រាប់ Hot Reload។
