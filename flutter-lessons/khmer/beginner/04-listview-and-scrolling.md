# កម្រិតដំបូង ០៤: ListView និងការ Scroll

## ពន្យល់ឱ្យងាយយល់
`Column` ល្អសម្រាប់ធាតុ ៣ ឬ ៤ ប៉ុន្តែប្រសិនបើអ្នកដាក់ ៥០ ធាតុក្នុង `Column` ពួកវានឹងលៀនចេញផុតបាតអេក្រង់។ សម្រាប់មាតិកាដែលអាច Scroll បាន Flutter ផ្តល់ជូន **`ListView`**។

នៅពេលអ្នកមានបញ្ជីទិន្នន័យវែង ឬផ្លាស់ប្តូរតាមទិន្នន័យ (ដូចជាសារ Chat, ផលិតផល ឬបញ្ជីឈ្មោះ) **`ListView.builder`** គឺជាជម្រើសឆ្លាតវៃបំផុត ព្រោះវាបង្កើតតែធាតុដែលមើលឃើញលើអេក្រង់ប៉ុណ្ណោះ—ធ្វើឱ្យកម្មវិធីលឿន និងសន្សំសំចៃ Memory។

---

## ១. ការធ្វើឱ្យទំព័រវែង Scroll បានដោយ `SingleChildScrollView`
ប្រសិនបើអ្នកមាន Form ឬអត្ថបទថេរដែលអាចវែងជាងអេក្រង់ទូរស័ព្ទតូចៗ សូមរុំ `Column` របស់អ្នកក្នុង `SingleChildScrollView`។

```dart
SingleChildScrollView(
  padding: const EdgeInsets.all(16),
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.start,
    children: const [
      Text('លក្ខខណ្ឌប្រើប្រាស់', style: TextStyle(fontSize: 22)),
      SizedBox(height: 12),
      Text('អត្ថបទវែងដាក់នៅទីនេះ...'),
    ],
  ),
)
```

---

## ២. បញ្ជី Dynamic ដោយ `ListView.builder` និង `ListTile`
`ListView.builder` រត់ Loop លើ `List` ទិន្នន័យដោយប្រើ `itemCount` និង `itemBuilder`។ `ListTile` គឺជា Widget ស្រាប់ងាយស្រួលប្រើសម្រាប់ជួរ List ស្តង់ដារ (Icon ខាងមុខ, ចំណងជើង, ចំណងជើងរង, Icon ខាងចុង)។

```dart
class FruitListScreen extends StatelessWidget {
  FruitListScreen({super.key});

  final List<String> fruits = ['ប៉ោម', 'ចេក', 'ស្វាយ', 'ក្រូច', 'ល្ហុង'];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('ផ្លែឈើ')),
      body: ListView.builder(
        itemCount: fruits.length,
        itemBuilder: (context, index) {
          final fruit = fruits[index];
          return ListTile(
            leading: CircleAvatar(child: Text('${index + 1}')),
            title: Text(fruit),
            subtitle: Text('ធាតុទី ${index + 1}'),
            trailing: const Icon(Icons.chevron_right),
            onTap: () => print('បានចុចលើ $fruit'),
          );
        },
      ),
    );
  }
}
```

---

## ៣. ការបន្ថែមបន្ទាត់ខណ្ឌចែកដោយ `ListView.separated`
ចង់បានបន្ទាត់ផ្ដេកស្អាតនៅចន្លោះជួរនីមួយៗមែនទេ? ប្រើ `ListView.separated` ជំនួសឱ្យការដាក់ `Divider()` ដោយដៃក្នុង Widget ធាតុ។

```dart
ListView.separated(
  itemCount: 20,
  separatorBuilder: (context, index) => const Divider(height: 1),
  itemBuilder: (context, index) {
    return ListTile(
      title: Text('ការជូនដំណឹងទី ${index + 1}'),
      subtitle: const Text('ចុចដើម្បីសម្គាល់ថាបានអាន'),
    );
  },
)
```

---

## តារាងសង្ខេប៖ Scrolling Widgets

| Widget | ពេលណាត្រូវប្រើ |
| :--- | :--- |
| `SingleChildScrollView` | ធ្វើឱ្យ `Column` ឬ Form មួយអាច Scroll បាន |
| `ListView` | បញ្ជីតូចថេរនៃ Widget ខុសៗគ្នា |
| `ListView.builder` | បញ្ជីវែង ឬ Dynamic (បង្កើតតាមតម្រូវការដើម្បីល្បឿន) |
| `ListView.separated` | បញ្ជី Dynamic ដែលមានបន្ទាត់ខណ្ឌចែករវាងធាតុ |
| `ListTile` | ទម្រង់ជួរ List ស្តង់ដារ (`leading`, `title`, `subtitle`, `trailing`) |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** ប្រសិនបើអ្នកដាក់ `ListView` **នៅខាងក្នុង** `Column` នោះ Flutter នឹងបោះ Error `"unbounded height"` ព្រោះ `ListView` ព្យាយាមពង្រីកគ្មានដែនកំណត់។ ដោះស្រាយដោយរុំ `ListView` ក្នុង `Expanded(child: ListView.builder(...))`!

> **Tip:** ត្រូវផ្តល់ `itemCount: myList.length` ជានិច្ចដល់ `ListView.builder`។ បើអ្នកភ្លេចដាក់ `itemCount` បញ្ជីនឹង Scroll គ្មានទីបញ្ចប់ ហើយ Crash ដោយសារ `RangeError`។

> **Tip:** ប្រើ `ListView.builder` ជំនួសឱ្យ `Column(children: items.map(...).toList())` រាល់ពេលដែលបញ្ជីអាចធំ—`ListView.builder` កែច្នៃ Widget ដែលនៅក្រៅអេក្រង់ឡើងវិញដោយស្វ័យប្រវត្តិ។

---

## លំហាត់អនុវត្ត
១. បង្កើតបញ្ជីឈ្មោះទំនាក់ទំនង ១៥ នាក់ក្នុង `List<String>`។
២. បង្ហាញពួកវាដោយប្រើ `ListView.separated` ដែលមាន `const Divider()` រវាងជួរ។
៣. សម្រាប់ជួរនីមួយៗ ប្រើ `ListTile` ដែលមាន `CircleAvatar`, `title` បង្ហាញឈ្មោះ និង `onTap` ដែល Print `"Calling <name>..."` ទៅ Console។
៤. Scroll ឡើងចុះដើម្បីពិនិត្យភាពរលូន។
