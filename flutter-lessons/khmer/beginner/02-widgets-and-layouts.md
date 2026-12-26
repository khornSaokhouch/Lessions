# កម្រិតដំបូង ០២: Widgets និង Layouts (Row, Column, Container)

## ពន្យល់ឱ្យងាយយល់
ការរចនាអេក្រង់ Flutter គឺដូចជាការតម្រៀបដុំ LEGO។ អ្នកផ្សំ **Widget** តូចៗ (ដូចជា `Text`, `Padding` និង `Container`) នៅក្នុង Layout Widget (`Column` សម្រាប់តម្រៀបបញ្ឈរ, `Row` សម្រាប់តម្រៀបផ្ដេក) ដើម្បីបង្កើតជា UI អ្វីក៏បាន។

គិតថា **`Column`** ដូចជាធ្នើរបញ្ឈរ (ពីលើចុះក្រោម) ហើយ **`Row`** ដូចជាធ្នើរផ្ដេក (ពីឆ្វេងទៅស្តាំ)។

---

## ១. ការតុបតែងប្រអប់ដោយ `Container` និង `Padding`
`Container` គឺជាប្រអប់ពហុមុខងារសម្រាប់បន្ថែម Padding, ពណ៌ផ្ទៃខាងក្រោយ, ជ្រុងមូល, ស៊ុម និងស្រមោល។

```dart
Container(
  margin: const EdgeInsets.all(16),           // គម្លាតខាងក្រៅប្រអប់
  padding: const EdgeInsets.symmetric(        // គម្លាតខាងក្នុងប្រអប់
    horizontal: 20,
    vertical: 14,
  ),
  decoration: BoxDecoration(
    color: Colors.blue.shade50,
    borderRadius: BorderRadius.circular(12),
    border: Border.all(color: Colors.blue, width: 1.5),
  ),
  child: const Text(
    'កាត Container ដែលបានតុបតែង',
    style: TextStyle(fontSize: 16, fontWeight: FontWeight.w600),
  ),
)
```

---

## ២. ការតម្រៀបបញ្ឈរ (`Column`) និងផ្ដេក (`Row`)
ប្រើ `mainAxisAlignment` ដើម្បីតម្រឹមតាមទិសដៅមេ (បញ្ឈរសម្រាប់ `Column`, ផ្ដេកសម្រាប់ `Row`) និង `crossAxisAlignment` សម្រាប់ទិសដៅកាត់។

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,      // កណ្តាលតាមបញ្ឈរ
  crossAxisAlignment: CrossAxisAlignment.start,   // តម្រឹមទៅខាងឆ្វេង
  children: [
    const Text('សង្ខេបប្រវត្តិរូប', style: TextStyle(fontSize: 20)),
    const SizedBox(height: 12),                   // គម្លាតបញ្ឈរ
    Row(
      mainAxisAlignment: MainAxisAlignment.spaceBetween,
      children: const [
        Text('អ្នកតាមដាន: 120'),
        Text('កំពុងតាមដាន: 45'),
      ],
    ),
  ],
)
```

---

## ៣. ការចែករំលែកទំហំដោយ `Expanded`
នៅក្នុង `Row` ឬ `Column` ប្រសិនបើធាតុមួយវែងពេក (ដូចជា `Text` វែង) វានឹងបង្កឱ្យមានកំហុស **"RenderFlex overflow"** ពណ៌លឿងខ្មៅ។ ការរុំវាក្នុង `Expanded` ប្រាប់វាឱ្យយកតែទំហំដែលនៅសល់ប៉ុណ្ណោះ។

```dart
Row(
  children: [
    const Icon(Icons.info, color: Colors.blue),
    const SizedBox(width: 8),
    Expanded(
      // យកទំហំផ្ដេកដែលនៅសល់ ហើយបត់អក្សរចុះជួរយ៉ាងស្អាត
      child: Text(
        'នេះគឺជាការពិពណ៌នាវែងមួយដែលនឹងបត់ចុះជួរបន្ទាប់ដោយស្វ័យប្រវត្តិ ជំនួសឱ្យការលៀនចេញក្រៅអេក្រង់!',
      ),
    ),
  ],
)
```

---

## តារាងសង្ខេប៖ Layout Widgets និងការតម្រឹម

| Widget / Property | មុខងារ |
| :--- | :--- |
| `Column` | តម្រៀបកូនៗបញ្ឈរ (លើ → ក្រោម) |
| `Row` | តម្រៀបកូនៗផ្ដេក (ឆ្វេង → ស្តាំ) |
| `Container` | ប្រអប់ដែលមាន `padding`, `margin`, `color`, `decoration` |
| `SizedBox(height: 12)` | បន្ថែមចន្លោះទទេថេររវាង Widget |
| `Center` | ដាក់កូនមួយនៅចំកណ្តាលទាំងផ្ដេក និងបញ្ឈរ |
| `Expanded` | ពង្រីកកូនឱ្យពេញទំហំដែលនៅសល់ក្នុង `Row`/`Column` |
| `MainAxisAlignment` | គ្រប់គ្រងគម្លាតតាមអ័ក្សមេ (`start`, `center`, `spaceBetween`) |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** កុំប្រើ `Container()` ទទេគ្រាន់តែដើម្បីដកឃ្លា—ប្រើ `const SizedBox(height: 16)` ឬ `const SizedBox(width: 16)` ជំនួសវិញ។ វាស្រាលជាង និងងាយអានជាង។

> **Tip:** ប្រសិនបើអ្នកឃើញរបារឆ្នូតពណ៌លឿងខ្មៅ **"OVERFLOWED BY XX PIXELS"** លើអេក្រង់ សូមរុំធាតុដែលលៀននោះក្នុង `Expanded` (ក្នុង `Row`/`Column`) ឬរុំ `Column` ក្នុង `SingleChildScrollView`។

> **Tip:** នៅក្នុង `Container` អ្នកមិនអាចកំណត់ទាំង `color:` និង `decoration:` ក្នុងពេលតែមួយបានទេ—Flutter នឹងបោះ Error។ សូមដាក់ `color:` នៅខាងក្នុង `BoxDecoration(color: ...)` ពេលប្រើ `decoration`។

---

## លំហាត់អនុវត្ត
១. បង្កើតកាតប្រវត្តិរូបដោយប្រើ `Container` ដែលមាន `padding: EdgeInsets.all(16)`, ជ្រុងមូល (`BorderRadius.circular(12)`) និងពណ៌ផ្ទៃប្រផេះស្រាល (`Colors.grey.shade100`)។
២. នៅក្នុង `Container` ដាក់ `Column` ដែលមាន `crossAxisAlignment: CrossAxisAlignment.start`។
៣. បន្ថែមឈ្មោះរបស់អ្នកជាអក្សរដិត (`fontSize: 20`), `SizedBox(height: 8)` និង `Row` ដែលមាន `Text` ពីរ (`"តួនាទី: Developer"` និង `"កម្រិត: ដំបូង"`) ដោយដកឃ្លាពីគ្នាជាមួយ `MainAxisAlignment.spaceBetween`។
៤. មើលលទ្ធផលជាមួយ Hot Reload ហើយពិនិត្យថាគ្មានការព្រមាន Overflow ទេ។
