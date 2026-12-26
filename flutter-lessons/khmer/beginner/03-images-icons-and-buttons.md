# កម្រិតដំបូង ០៣: រូបភាព, Icons និងប៊ូតុង

## ពន្យល់ឱ្យងាយយល់
កម្មវិធីមើលទៅរស់រវើកនៅពេលអ្នកប្រើប្រាស់ឃើញ **Icons** ច្បាស់ៗ, ផ្ទុក **រូបភាព** និងអាចចុច **ប៊ូតុង** អន្តរកម្មបាន។ Flutter ភ្ជាប់មកជាមួយ Material Design Icons រាប់ពាន់ (`Icons.*`), គាំទ្រទាំងរូបភាពពីអ៊ីនធឺណិត និងឯកសាររូបភាពក្នុងគម្រោង ព្រមទាំងមានប៊ូតុងស្រាប់ៗដូចជា `ElevatedButton`, `OutlinedButton` និង `TextButton`។

---

## ១. ការប្រើប្រាស់ Icons និង `IconButton`
Flutter មាន Material Icons ស្រាប់ដោយមិនបាច់ដំឡើង Package បន្ថែមទេ។

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.center,
  children: [
    // Icon សម្រាប់បង្ហាញធម្មតា
    const Icon(Icons.favorite, color: Colors.red, size: 32),
    const SizedBox(width: 16),

    // IconButton ដែលអាចចុចបាន និងមាន Tooltip
    IconButton(
      icon: const Icon(Icons.share),
      tooltip: 'ចែករំលែក',
      onPressed: () {
        print('បានចុចប៊ូតុងចែករំលែក!');
      },
    ),
  ],
)
```

---

## ២. ការបង្ហាញរូបភាពពី Network និង Local Asset
អ្នកអាចផ្ទុករូបភាពពី URL ដោយ `Image.network` ឬប្រើរូបភាពក្នុងគម្រោងដោយកំណត់ក្នុង `pubspec.yaml` និងប្រើ `Image.asset`។

```dart
// ជម្រើសទី ១៖ ផ្ទុករូបភាពពីអ៊ីនធឺណិត
ClipRRect(
  borderRadius: BorderRadius.circular(12),
  child: Image.network(
    'https://picsum.photos/300/200',
    width: 300,
    height: 200,
    fit: BoxFit.cover, // បំពេញប្រអប់យ៉ាងស្អាតដោយមិនទាញខូចទ្រង់ទ្រាយ
  ),
)

// ជម្រើសទី ២៖ ផ្ទុករូបភាពក្នុងកុំព្យូទ័រ (បន្ទាប់ពីប្រកាស 'assets/images/' ក្នុង pubspec.yaml)
// Image.asset('assets/images/logo.png', width: 120)
```

ដើម្បីប្រើ `Image.asset` សូមចុះឈ្មោះ Folder ក្នុង `pubspec.yaml` (ប្រយ័ត្នដកឃ្លា ២ spaces!)៖
```yaml
flutter:
  assets:
    - assets/images/
```

---

## ៣. ប្រភេទប៊ូតុង និងការចាប់ Event ចុច
គ្រប់ប៊ូតុងទទួលយក `onPressed` callback។ ប្រសិនបើអ្នកដាក់ `null` ឱ្យ `onPressed` ប៊ូតុងនឹងបង្ហាញជាស្ថានភាពបិទ (ពណ៌ប្រផេះ) ដោយស្វ័យប្រវត្តិ។

```dart
Column(
  children: [
    // ប៊ូតុងសកម្មភាពចម្បង (មានផ្ទៃពណ៌ពេញ)
    ElevatedButton(
      onPressed: () => print('បានរក្សាទុក!'),
      child: const Text('រក្សាទុក'),
    ),

    // ប៊ូតុងសកម្មភាពបន្ទាប់បន្សំ (មានតែស៊ុម)
    OutlinedButton.icon(
      onPressed: () => print('បានបោះបង់'),
      icon: const Icon(Icons.close),
      label: const Text('បោះបង់'),
    ),

    // ប៊ូតុងអក្សរសាមញ្ញ
    TextButton(
      onPressed: () => print('ភ្លេចពាក្យសម្ងាត់'),
      child: const Text('ភ្លេចពាក្យសម្ងាត់?'),
    ),
  ],
)
```

---

## តារាងសង្ខេប៖ Media និង Interactive Widgets

| Widget | ប្រើសម្រាប់ |
| :--- | :--- |
| `Icon(Icons.star)` | បង្ហាញ Material vector icons |
| `IconButton` | សកម្មភាពចុចដែលមានតែ Icon (ឧ. ក្នុង `AppBar`) |
| `Image.network(url)` | ផ្ទុករូបភាពពីគេហទំព័រ |
| `Image.asset(path)` | ផ្ទុករូបភាពដែលដាក់ក្នុង Folder `assets/` នៃគម្រោង |
| `ElevatedButton` | ប៊ូតុងសកម្មភាពសំខាន់ (Submit, Save, ទិញ) |
| `OutlinedButton` | ប៊ូតុងសកម្មភាពបន្ទាប់បន្សំ (Cancel, Filter) |
| `TextButton` | សកម្មភាពស្រាលៗ (Skip, អានបន្ថែម) |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** នៅក្នុង `pubspec.yaml` ការដកឃ្លា YAML គឺ **តឹងរ៉ឹងណាស់** (២ spaces)។ ប្រសិនបើ `assets:` ដកឃ្លាខុស `Image.asset` នឹងបោះ Error `"Unable to load asset"`។ ត្រូវរត់ `flutter pub get` ជានិច្ចបន្ទាប់ពីកែ `pubspec.yaml`។

> **Tip:** ប្រើ `fit: BoxFit.cover` លើ `Image.network` និង `Image.asset` ពេលកំណត់ `width` និង `height` ថេរ—បើមិនដូច្នេះទេ រូបភាពអាចមើលទៅរួញ ឬសល់ចន្លោះទទេ។

> **Tip:** សម្រាប់ `Image.network` គួរថែម `errorBuilder` ក្នុងកម្មវិធីពិត ដើម្បីបង្ហាញ Icon ជំនួសប្រសិនបើអ្នកប្រើប្រាស់គ្មានអ៊ីនធឺណិត។

---

## លំហាត់អនុវត្ត
១. បង្កើត `Card` ឬ `Container` ដែលបង្ហាញគំរូផលិតផលមួយ។
២. បន្ថែម `Image.network('https://picsum.photos/250/150')` ដែលមានជ្រុងមូលដោយប្រើ `ClipRRect` និង `BoxFit.cover`។
៣. នៅក្រោមរូបភាព បន្ថែម `Row` ដែលមានចំណងជើងផលិតផល `Text` និង `Icon(Icons.star, color: Colors.amber)`។
៤. បន្ថែម `ElevatedButton.icon` ដែលមានអក្សរ `'ដាក់ចូលកន្ត្រក'` ហើយ Print `'Added to cart!'` ពេលចុច។
