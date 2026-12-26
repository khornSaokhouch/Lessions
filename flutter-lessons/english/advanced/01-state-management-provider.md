# Advanced 01: State Management with Provider

When many screens share the same data (like a user profile or shopping cart), use **Provider**:
```bash
flutter pub add provider
```

## 1. Create a `ChangeNotifier`
```dart
import 'package:flutter/foundation.dart';

class CartModel extends ChangeNotifier {
  final List<String> items = [];

  void addItem(String item) {
    items.add(item);
    notifyListeners(); // Rebuilds widgets listening to CartModel
  }
}
```

## 2. Provide & Read It
```dart
// In main.dart
ChangeNotifierProvider(
  create: (_) => CartModel(),
  child: const MyApp(),
);

// Inside any widget
final cart = context.watch<CartModel>();
Text('Items in cart: ${cart.items.length}');
```
