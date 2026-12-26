# កម្រិតមធ្យម ០១: StatefulWidget និង Navigation

## ពន្យល់ឱ្យងាយយល់
កន្លងមក អេក្រង់របស់យើងសុទ្ធតែជា Static (`StatelessWidget`)។ នៅពេលអេក្រង់របស់អ្នកត្រូវ **ចងចាំ និងផ្លាស់ប្តូរទិន្នន័យ**—ដូចជាលេខរាប់ ប៊ូតុងបិទបើក ឬរូបបេះដូង Like—អ្នកត្រូវប្រើ **`StatefulWidget`** ហើយហៅ **`setState()`** ដើម្បីប្រាប់ Flutter ឱ្យគូរអេក្រង់ឡើងវិញជាមួយតម្លៃថ្មី។

ដើម្បីផ្លាស់ទីរវាងអេក្រង់ច្រើន (ដូចជា Home → Details → Back) Flutter ប្រើ **`Navigator.push`** (ទៅមុខ) និង **`Navigator.pop`** (ត្រឡប់ក្រោយ) ដូចការដាក់ និងដកសន្លឹកបៀរអ៊ីចឹង។

---

## ១. ការ Update UI ដោយ `StatefulWidget` និង `setState()`
`StatefulWidget` មាន Class ពីរ៖ Widget ខ្លួនឯង និង Class `State` ដែលជាកន្លែងរក្សាទុក Variable ដែលអាចផ្លាស់ប្តូរបាន។

```dart
class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int _count = 0; // Variable State ដែលអាចផ្លាស់ប្តូរ

  void _increment() {
    setState(() {
      // អ្វីដែលផ្លាស់ប្តូរក្នុង setState() នឹងធ្វើឱ្យ build() រត់ម្តងទៀត
      _count++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('កម្មវិធីរាប់លេខ')),
      body: Center(
        child: Text('ចំនួន: $_count', style: const TextStyle(fontSize: 28)),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _increment,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

---

## ២. ការផ្លាស់ទីរវាងអេក្រង់ និងបញ្ជូនទិន្នន័យ
ប្រើ `Navigator.push` ជាមួយ `MaterialPageRoute` ដើម្បីបើកអេក្រង់ថ្មី ហើយបញ្ជូនទិន្នន័យតាម Constructor របស់ Widget គោលដៅ។

```dart
// នៅលើអេក្រង់ទី ១៖ បើក DetailsScreen និងបញ្ជូនចំណងជើង
ElevatedButton(
  onPressed: () {
    Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => const DetailsScreen(itemTitle: 'សៀវភៅ Flutter'),
      ),
    );
  },
  child: const Text('បើកព័ត៌មានលម្អិត'),
)

// អេក្រង់ទី ២៖ ទទួលទិន្នន័យ និងមានប៊ូតុងត្រឡប់ក្រោយ
class DetailsScreen extends StatelessWidget {
  final String itemTitle;
  const DetailsScreen({super.key, required this.itemTitle});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(itemTitle)), // AppBar បន្ថែមសញ្ញាព្រួញ Back ដោយស្វ័យប្រវត្តិ!
      body: Center(
        child: ElevatedButton(
          onPressed: () => Navigator.pop(context), // ត្រឡប់ទៅអេក្រង់ទី ១
          child: const Text('ត្រឡប់ក្រោយ'),
        ),
      ),
    );
  }
}
```

---

## ៣. ការទទួលលទ្ធផលត្រឡប់មកវិញពី `Navigator.pop`
អ្នកអាច `await Navigator.push(...)` ដើម្បីទទួលតម្លៃត្រឡប់មកវិញពេលអេក្រង់ទី ២ បិទ។

```dart
// នៅលើអេក្រង់ទី ១៖
final result = await Navigator.push<String>(
  context,
  MaterialPageRoute(builder: (_) => const PickerScreen()),
);
if (result != null) {
  print('អ្នកប្រើបានជ្រើសរើស: $result');
}

// នៅលើ PickerScreen៖
Navigator.pop(context, 'ខៀវ'); // បញ្ជូន 'ខៀវ' ត្រឡប់ទៅអេក្រង់ទី ១
```

---

## តារាងសង្ខេប៖ State និង Navigation

| គោលគំនិត / Method | មុខងារ |
| :--- | :--- |
| `StatefulWidget` | Widget ដែលរក្សាទុក State ដែលអាចផ្លាស់ប្តូរបាន |
| `setState(() { ... })` | Update State ហើយប្រាប់ Flutter ឱ្យគូរ UI ឡើងវិញ |
| `initState()` | រត់ម្តងគត់ពេល Widget ត្រូវបានបង្កើតដំបូង |
| `dispose()` | រត់ពេល Widget ត្រូវបានលុប (សម្អាត Controller នៅទីនេះ) |
| `Navigator.push(context, route)` | បើកអេក្រង់ថ្មីដាក់ពីលើ Navigation Stack |
| `Navigator.pop(context, [result])` | បិទអេក្រង់បច្ចុប្បន្ន ហើយអាចបញ្ជូនទិន្នន័យត្រឡប់ទៅវិញ |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** កុំហៅ `setState()` ផ្ទាល់នៅក្នុង `build()` ឱ្យសោះ—វានឹងបង្កើត Infinite loop ហើយធ្វើឱ្យកម្មវិធីគាំង! ហៅ `setState()` តែក្នុង Callback (ដូចជា `onPressed`) ឬពេល Async បញ្ចប់ប៉ុណ្ណោះ។

> **Tip:** ប្រសិនបើអ្នក `await` អ្វីមួយ (ដូចជា `Navigator.push` ឬ API call) ក្នុង `StatefulWidget` សូមពិនិត្យ `if (!mounted) return;` មុនពេលហៅ `setState()` ក្រែងអ្នកប្រើប្រាស់ចាកចេញពីអេក្រង់បាត់ហើយ។

> **Tip:** រក្សាប្លុក `setState()` ឱ្យខ្លី—Update តែ Variable ក្នុង `setState()` ហើយជៀសវាងការងារធ្ងន់ ឬ `await` នៅខាងក្នុង `setState(() { ... })`។

---

## លំហាត់អនុវត្ត
១. បង្កើត `StatefulWidget` ឈ្មោះ `HomeScreen` ដែលមាន `String _selectedColor = 'គ្មាន'`។
២. បង្ហាញ `_selectedColor` នៅចំកណ្តាលអេក្រង់។
៣. បន្ថែមប៊ូតុង `"ជ្រើសរើសពណ៌"` ដែលបើកអេក្រង់ទី ២ (`ColorPickerScreen`)។
៤. នៅលើ `ColorPickerScreen` បន្ថែមប៊ូតុង ៣ (`ក្រហម`, `បៃតង`, `ខៀវ`) ដែលនីមួយៗហៅ `Navigator.pop(context, 'ក្រហម')` (ជាដើម)។
៥. ត្រឡប់មក `HomeScreen` `await` លទ្ធផល ហើយហៅ `setState()` ដើម្បីបង្ហាញពណ៌ដែលបានជ្រើស!
