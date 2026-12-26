# កម្រិតដំបូង ០១: មូលដ្ឋាន Dart និងការដំឡើង Flutter

## ពន្យល់ឱ្យងាយយល់
**Flutter** គឺជា UI toolkit របស់ Google ដែលអនុញ្ញាតឱ្យអ្នកបង្កើតកម្មវិធីសម្រាប់ **iOS, Android, Web និង Desktop** ពីកូដតែមួយ។ ជំនួសឱ្យការសរសេរកម្មវិធីដាច់ដោយឡែកជា Swift និង Kotlin អ្នកសរសេរអ្វីៗទាំងអស់ជា **Dart**—ជាភាសាសរសេរកម្មវិធីទំនើប និងងាយស្រួលរៀន។

មុខងារពិសេសមួយរបស់ Flutter គឺ **Hot Reload**៖ ពេលអ្នកកែកូដហើយ Save អ្នកនឹងឃើញលទ្ធផលលើអេក្រង់ភ្លាមៗក្នុងរយៈពេលមិនដល់ ១ វិនាទី ដោយមិនបាត់បង់ស្ថានភាពកម្មវិធីឡើយ។

---

## ១. មូលដ្ឋាន Dart រហ័ស៖ Variables, Lists និង Functions
គ្រប់កម្មវិធី Flutter ចាប់ផ្តើមពី `main()`។ ខាងក្រោមនេះជាគ្រឹះ Dart សំខាន់ៗដែលអ្នកនឹងប្រើប្រចាំថ្ងៃ។

```dart
void main() {
  // 'final' មិនអាចប្តូរតម្លៃម្តងទៀតបានទេបន្ទាប់ពីកំណត់រួច
  final String appName = 'My First App';

  // Variable ធម្មតាអាចផ្លាស់ប្តូរតម្លៃបាន
  int counter = 0;
  counter += 1;

  // List និង Map ដែលមាន Type ច្បាស់លាស់
  List<String> fruits = ['ប៉ោម', 'ចេក', 'ស្វាយ'];
  Map<String, int> prices = {'ប៉ោម': 2, 'ចេក': 1};

  // String interpolation ដោយប្រើ $variable ឬ ${expression}
  print('សូមស្វាគមន៍មកកាន់ $appName! ចំនួន: $counter');
  print('ផ្លែឈើដំបូង: ${fruits[0]} (\$${prices['ប៉ោម']})');
}
```

---

## ២. ការបង្កើត និងដំណើរការគម្រោង Flutter ដំបូង
ប្រើ Flutter CLI ក្នុង Terminal ដើម្បីពិនិត្យការដំឡើង បង្កើតគម្រោង និងដំណើរការវា។

```bash
# ជំហានទី ១៖ ពិនិត្យថា Flutter និងឧបករណ៍ Android/iOS/Chrome រួចរាល់
flutter doctor

# ជំហានទី ២៖ បង្កើតគម្រោង Flutter ថ្មី (ប្រើអក្សរតូច និងសញ្ញា _)
flutter create my_first_app

# ជំហានទី ៣៖ ចូលទៅក្នុង Folder គម្រោង
cd my_first_app

# ជំហានទី ៤៖ ដំណើរការកម្មវិធីលើ Simulator ទូរស័ព្ទ ឬ Chrome
flutter run
```

---

## ៣. កម្មវិធី `lib/main.dart` សាមញ្ញបំផុត
ក្នុង Flutter **អ្វីៗទាំងអស់គឺជា Widget**។ `MaterialApp` ផ្តល់ការរចនា Material Design របស់ Google ហើយ `Scaffold` ផ្តល់រចនាសម្ព័ន្ធអេក្រង់ស្តង់ដារដែលមាន `AppBar` និង `body`។

```dart
import 'package:flutter/material.dart';

void main() {
  // runApp() បង្ហាញ Root Widget នៅលើអេក្រង់
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false, // លាក់ស្លាក "DEBUG" ពណ៌ក្រហម
      home: Scaffold(
        appBar: AppBar(title: const Text('សួស្តី Flutter')),
        body: const Center(
          child: Text(
            'សូមស្វាគមន៍មកកាន់ Flutter!',
            style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
          ),
        ),
      ),
    );
  }
}
```

---

## តារាងសង្ខេប៖ Dart និង Flutter CLI សំខាន់ៗ

| ពាក្យ / ពាក្យបញ្ជា | អត្ថន័យ |
| :--- | :--- |
| `final` ធៀបនឹង `const` | `final` កំណត់ម្តងពេលដំណើរការ; `const` កំណត់ថេរពេល Compile |
| `flutter doctor` | ពិនិត្យថា Flutter SDK និងឧបករណ៍ Platform ត្រូវបានដំឡើងត្រឹមត្រូវ |
| `flutter create <name>` | បង្កើត Folder គម្រោង Flutter ថ្មី |
| `flutter run` | Build និងបើកកម្មវិធីលើឧបករណ៍ ឬ Emulator |
| `r` (ក្នុង Terminal) | **Hot Reload** — Update UI ភ្លាមៗដោយរក្សា State ដដែល |
| `R` (ក្នុង Terminal) | **Hot Restart** — ចាប់ផ្តើមកម្មវិធីឡើងវិញពី `main()` |
| `StatelessWidget` | Widget ដែល UI ពឹងផ្អែកតែលើទិន្នន័យចូល (មិនផ្លាស់ប្តូរដោយខ្លួនឯង) |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** ត្រូវដាក់ឈ្មោះគម្រោង Flutter ជា **អក្សរតូច និងសញ្ញា `_`** ជានិច្ច (ឧ. `todo_app` មិនមែន `TodoApp` ឬ `todo-app` ទេ)។ ឈ្មោះ Package របស់ Dart មិនទទួលយកអក្សរធំ ឬសញ្ញា `-` ឡើយ។

> **Tip:** ប្រើ `const` ពីមុខ Widget ដែលមិនផ្លាស់ប្តូរ (ដូចជា `const Text('Hello')`)។ វាជួយឱ្យកម្មវិធីដើរលឿន និងបំបាត់សញ្ញាព្រមានពណ៌ខៀវក្នុង VS Code។

> **Tip:** ប្រសិនបើ Hot Reload (`r`) មិនបង្ហាញការកែប្រែ (ដូចជាពេលកែ `main()` ឬបន្ថែម Package ថ្មី) សូមចុច `R` សម្រាប់ Hot Restart ឬបញ្ឈប់ហើយរត់ `flutter run` ម្តងទៀត។

---

## លំហាត់អនុវត្ត
១. រត់ `flutter doctor` ក្នុង Terminal ដើម្បីបញ្ជាក់ថាឧបករណ៍របស់អ្នករួចរាល់។
២. បង្កើតគម្រោងថ្មី៖ `flutter create hello_flutter` ហើយបើក `lib/main.dart`។
៣. ជំនួសកូដដែលមានស្រាប់ដោយកូដ `MyApp` សាមញ្ញខាងលើ។
៤. រត់ `flutter run` (ជ្រើសរើស Chrome ឬ Simulator ទូរស័ព្ទ)។
៥. ប្តូរ `'សូមស្វាគមន៍មកកាន់ Flutter!'` ទៅជាឈ្មោះរបស់អ្នក រួច Save ឯកសារ (ឬចុច `r` ក្នុង Terminal) ហើយមើល Hot Reload Update អេក្រង់ភ្លាមៗ។
