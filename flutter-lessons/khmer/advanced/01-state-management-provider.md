# កម្រិតខ្ពស់ ០១: State Management ជាមួយ Provider

ពេលទំព័រជាច្រើនប្រើទិន្នន័យរួមគ្នា (ដូចជា User Profile ឬ Shopping Cart) សូមប្រើ **Provider**៖
```bash
flutter pub add provider
```

## 1. បង្កើត `ChangeNotifier`
```dart
import 'package:flutter/foundation.dart';

class CartModel extends ChangeNotifier {
  final List<String> items = [];

  void addItem(String item) {
    items.add(item);
    notifyListeners(); // គូរ UI ឡើងវិញដោយស្វ័យប្រវត្តិ
  }
}
```

## 2. ផ្តល់ និងអានទិន្នន័យ
```dart
// ក្នុង main.dart
ChangeNotifierProvider(
  create: (_) => CartModel(),
  child: const MyApp(),
);

// ក្នុង Widget ណាមួយ
final cart = context.watch<CartModel>();
Text('ទំនិញក្នុងកន្ត្រក: ${cart.items.length}');
```
