# Advanced 01: State Management with Provider

## In Simple Words
Passing data through 5 layers of widget constructors ("prop drilling") gets messy fast. **Provider** solves this by placing your shared state (like a shopping cart, user session, or theme) in a central store above your widgets, so any screen can read or update it directly.

Think of Provider like a radio tower: your `ChangeNotifier` broadcasts changes with `notifyListeners()`, and any widget listening with `context.watch<T>()` automatically updates!

---

## 1. Setup & Creating a `ChangeNotifier`
Install Provider:
```bash
flutter pub add provider
```

Create a state class extending `ChangeNotifier`:
```dart
import 'package:flutter/foundation.dart';

class CartModel extends ChangeNotifier {
  final List<String> _items = [];

  // Expose an unmodifiable view so widgets can't mutate _items directly
  List<String> get items => List.unmodifiable(_items);

  void addItem(String item) {
    _items.add(item);
    notifyListeners(); // Tells all listening widgets to rebuild
  }

  void clearCart() {
    _items.clear();
    notifyListeners();
  }
}
```

---

## 2. Providing State at the Top of the App
Wrap your root `MyApp` in `ChangeNotifierProvider` (or `MultiProvider` if you have multiple models).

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

## 3. Reading & Updating State: `watch` vs `read`
Use **`context.watch<T>()`** inside `build()` when you want the widget to rebuild when data changes. Use **`context.read<T>()`** inside button callbacks (`onPressed`) when you only want to call a method without listening.

```dart
class CartScreen extends StatelessWidget {
  const CartScreen({super.key});

  @override
  Widget build(BuildContext context) {
    // Rebuilds whenever CartModel calls notifyListeners()
    final cart = context.watch<CartModel>();

    return Scaffold(
      appBar: AppBar(title: Text('Cart (${cart.items.length})')),
      body: ListView.builder(
        itemCount: cart.items.length,
        itemBuilder: (_, i) => ListTile(title: Text(cart.items[i])),
      ),
      floatingActionButton: FloatingActionButton(
        // Use context.read inside callbacks!
        onPressed: () => context.read<CartModel>().addItem('Coffee'),
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

---

## Quick Reference: Provider Essentials

| API | Where to Use | Rebuilds Widget? |
| :--- | :--- | :--- |
| `ChangeNotifier` | Your state/logic class | N/A |
| `notifyListeners()` | Inside `ChangeNotifier` after mutating state | Triggers listeners |
| `ChangeNotifierProvider` | Above widgets that need access | N/A |
| `context.watch<T>()` | Inside `build()` | **Yes** |
| `context.read<T>()` | Inside `onPressed` / callbacks | **No** |
| `Consumer<T>` | Wraps only a small subtree to limit rebuilds | **Yes** (subtree only) |

---

## Common Mistakes & Tips

> **Tip:** Never call `context.watch<T>()` inside `onPressed` or `initState()`—Provider will throw an assertion error. Always use `context.read<T>()` inside event callbacks.

> **Tip:** For better performance on large screens, wrap only the changing widget (e.g., the badge number) in `Consumer<CartModel>` instead of calling `context.watch` at the top of a huge `Scaffold`.

> **Tip:** If you have more than one provider (e.g., `AuthModel` and `CartModel`), use `MultiProvider(providers: [...], child: const MyApp())` instead of nesting providers manually.

---

## Mini Exercise
1. Add `provider` to a Flutter project (`flutter pub add provider`).
2. Create a `CounterProvider` class extending `ChangeNotifier` with `int count = 0`, `increment()`, and `reset()`.
3. Provide it in `main.dart` with `ChangeNotifierProvider`.
4. Build two screens: `HomeScreen` (displays `count` and has an `+` button) and `SummaryScreen` (displays `count` and a `"Reset"` button).
5. Verify that tapping `"Reset"` on `SummaryScreen` immediately updates `HomeScreen` too!
