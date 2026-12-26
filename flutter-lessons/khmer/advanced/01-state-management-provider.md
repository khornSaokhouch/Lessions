# កម្រិតខ្ពស់ ០១: ការគ្រប់គ្រង State ដោយ Provider

## ពន្យល់ឱ្យងាយយល់
ការបញ្ជូនទិន្នន័យឆ្លងកាត់ Constructor ៥ ជាន់ ("prop drilling") ធ្វើឱ្យកូដរញ៉េរញ៉ៃណាស់។ **Provider** ដោះស្រាយបញ្ហានេះដោយដាក់ State រួមរបស់អ្នក (ដូចជាកន្ត្រកទំនិញ គណនីអ្នកប្រើ ឬ Theme) នៅកន្លែងកណ្តាលខាងលើ Widget ទាំងអស់ ដើម្បីឱ្យអេក្រង់ណាក៏អាចអាន ឬកែប្រែវាបានដោយផ្ទាល់។

គិតថា Provider ដូចជាបង្គោលវិទ្យុ៖ `ChangeNotifier` របស់អ្នកផ្សាយការផ្លាស់ប្តូរដោយ `notifyListeners()` ហើយ Widget ណាដែលស្តាប់ដោយ `context.watch<T>()` នឹង Update ដោយស្វ័យប្រវត្តិ!

---

## ១. ការដំឡើង និងបង្កើត `ChangeNotifier`
ដំឡើង Provider៖
```bash
flutter pub add provider
```

បង្កើត State Class ដែល Inherit ពី `ChangeNotifier`៖
```dart
import 'package:flutter/foundation.dart';

class CartModel extends ChangeNotifier {
  final List<String> _items = [];

  // បង្ហាញ List ដែលមិនអាចកែផ្ទាល់ពីខាងក្រៅបាន
  List<String> get items => List.unmodifiable(_items);

  void addItem(String item) {
    _items.add(item);
    notifyListeners(); // ប្រាប់ Widget ដែលកំពុងស្តាប់ទាំងអស់ឱ្យ Rebuild
  }

  void clearCart() {
    _items.clear();
    notifyListeners();
  }
}
```

---

## ២. ការផ្តល់ State នៅកំពូលនៃកម្មវិធី
រុំ `MyApp` របស់អ្នកក្នុង `ChangeNotifierProvider` (ឬ `MultiProvider` ប្រសិនបើមាន Model ច្រើន)។

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => CartModel(),
      child: const MyApp(),
    ),
  );
}
```

---

## ៣. ការអាន និង Update State៖ `watch` ធៀបនឹង `read`
ប្រើ **`context.watch<T>()`** ក្នុង `build()` ពេលអ្នកចង់ឱ្យ Widget Rebuild ពេលទិន្នន័យប្តូរ។ ប្រើ **`context.read<T>()`** ក្នុង Callback (`onPressed`) ពេលអ្នកគ្រាន់តែចង់ហៅ Method ដោយមិនបាច់ស្តាប់ការប្តូរ។

```dart
class CartScreen extends StatelessWidget {
  const CartScreen({super.key});

  @override
  Widget build(BuildContext context) {
    // Rebuild រាល់ពេល CartModel ហៅ notifyListeners()
    final cart = context.watch<CartModel>();

    return Scaffold(
      appBar: AppBar(title: Text('កន្ត្រក (${cart.items.length})')),
      body: ListView.builder(
        itemCount: cart.items.length,
        itemBuilder: (_, i) => ListTile(title: Text(cart.items[i])),
      ),
      floatingActionButton: FloatingActionButton(
        // ប្រើ context.read ក្នុង Callback!
        onPressed: () => context.read<CartModel>().addItem('កាហ្វេ'),
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

---

## តារាងសង្ខេប៖ Provider សំខាន់ៗ

| API | កន្លែងត្រូវប្រើ | Rebuild Widget ទេ? |
| :--- | :--- | :--- |
| `ChangeNotifier` | Class សម្រាប់ State / Logic របស់អ្នក | N/A |
| `notifyListeners()` | ក្នុង `ChangeNotifier` បន្ទាប់ពីកែ State | ដាស់អ្នកស្តាប់ |
| `ChangeNotifierProvider` | ខាងលើ Widget ដែលត្រូវការប្រើ State | N/A |
| `context.watch<T>()` | ក្នុង `build()` | **បាទ/ចាស** |
| `context.read<T>()` | ក្នុង `onPressed` / Callbacks | **ទេ** |
| `Consumer<T>` | រុំតែផ្នែកតូចមួយដើម្បីកំណត់ការ Rebuild | **បាទ/ចាស** (តែផ្នែកនោះ) |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** កុំហៅ `context.watch<T>()` ក្នុង `onPressed` ឬ `initState()` ឱ្យសោះ—Provider នឹងបោះ Error។ ត្រូវប្រើ `context.read<T>()` ជានិច្ចក្នុង Event callbacks។

> **Tip:** ដើម្បីឱ្យអេក្រង់ធំៗដើរលឿន សូមរុំតែ Widget ដែលផ្លាស់ប្តូរ (ឧ. លេខ Badge) ក្នុង `Consumer<CartModel>` ជំនួសឱ្យការហៅ `context.watch` នៅកំពូល `Scaffold`។

> **Tip:** ប្រសិនបើអ្នកមាន Provider ច្រើន (ឧ. `AuthModel` និង `CartModel`) សូមប្រើ `MultiProvider(providers: [...], child: const MyApp())` ជំនួសឱ្យការដាក់ Provider ត្រួតគ្នាច្រើនជាន់។

---

## លំហាត់អនុវត្ត
១. បន្ថែម `provider` ចូលគម្រោង Flutter (`flutter pub add provider`)។
២. បង្កើត Class `CounterProvider` ដែល Inherit ពី `ChangeNotifier` និងមាន `int count = 0`, `increment()` និង `reset()`។
៣. ផ្តល់វាក្នុង `main.dart` ដោយ `ChangeNotifierProvider`។
៤. បង្កើតអេក្រង់ពីរ៖ `HomeScreen` (បង្ហាញ `count` និងប៊ូតុង `+`) និង `SummaryScreen` (បង្ហាញ `count` និងប៊ូតុង `"Reset"`)។
៥. ផ្ទៀងផ្ទាត់ថាការចុច `"Reset"` លើ `SummaryScreen` Update តម្លៃលើ `HomeScreen` ភ្លាមៗដែរ!
