# Flutter Homework — Answers & Solutions

Complete solutions for all 10 problems in [HOMEWORK.md](./HOMEWORK.md).

---

## Beginner

### Answer 1 (Lesson 01 — Dart Basics & Flutter Setup)
```dart
double calculateTotal(List<String> items, Map<String, double> prices) {
  double total = 0;
  for (final item in items) {
    total += prices[item] ?? 0.0;
  }
  return total;
}

void main() {
  final List<String> cart = ['Coffee', 'Sandwich', 'Juice'];
  final Map<String, double> prices = {
    'Coffee': 2.5,
    'Sandwich': 4.0,
    'Juice': 1.5,
  };

  for (final item in cart) {
    final price = prices[item] ?? 0.0;
    print('$item: \$${price.toStringAsFixed(2)}');
  }

  final total = calculateTotal(cart, prices);
  print('Total: \$${total.toStringAsFixed(2)}');
}
```
**Explanation:** `prices[item] ?? 0.0` safely handles missing keys, and `toStringAsFixed(2)` formats numbers to 2 decimal places.

---

### Answer 2 (Lesson 02 — Widgets & Layouts)
```dart
import 'package:flutter/material.dart';

class ProfileCard extends StatelessWidget {
  const ProfileCard({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Profile')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Container(
          padding: const EdgeInsets.all(16),
          decoration: BoxDecoration(
            color: Colors.blue.shade50,
            borderRadius: BorderRadius.circular(12),
          ),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              const Text(
                'Sokha Dara',
                style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
              ),
              const Text(
                'Flutter Developer',
                style: TextStyle(color: Colors.grey),
              ),
              const SizedBox(height: 12),
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceBetween,
                children: const [
                  Text('Posts: 24'),
                  Text('Followers: 1.2K'),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
**Explanation:** `mainAxisSize: MainAxisSize.min` keeps the `Column` wrapped tightly around its content instead of stretching to the full screen height.

---

### Answer 3 (Lesson 03 — Images, Icons & Buttons)
```dart
import 'package:flutter/material.dart';

class ProductCard extends StatelessWidget {
  const ProductCard({super.key});

  @override
  Widget build(BuildContext context) {
    return Card(
      margin: const EdgeInsets.all(16),
      child: Padding(
        padding: const EdgeInsets.all(12),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            ClipRRect(
              borderRadius: BorderRadius.circular(12),
              child: Image.network(
                'https://picsum.photos/400/200',
                height: 160,
                fit: BoxFit.cover,
              ),
            ),
            const SizedBox(height: 8),
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                const Text(
                  'Wireless Headphones',
                  style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
                ),
                IconButton(
                  icon: const Icon(Icons.favorite_border, color: Colors.red),
                  onPressed: () => print('Favorited!'),
                ),
              ],
            ),
            const SizedBox(height: 8),
            ElevatedButton.icon(
              icon: const Icon(Icons.shopping_cart),
              label: const Text('Add to Cart'),
              onPressed: () => print('Added to cart!'),
            ),
          ],
        ),
      ),
    );
  }
}
```
**Explanation:** `ClipRRect` clips the rectangular `Image.network` with rounded corners, while `ElevatedButton.icon` combines a Material icon and text label.

---

### Answer 4 (Lesson 04 — ListView & Scrolling)
```dart
import 'package:flutter/material.dart';

class ContactListPage extends StatelessWidget {
  ContactListPage({super.key});

  final List<String> contacts = List.generate(15, (i) => 'Contact ${i + 1}');

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Contacts')),
      body: ListView.builder(
        itemCount: contacts.length,
        itemBuilder: (context, index) {
          return ListTile(
            leading: CircleAvatar(child: Text('${index + 1}')),
            title: Text(contacts[index]),
            subtitle: const Text('Tap to call'),
            trailing: const Icon(Icons.phone, color: Colors.green),
          );
        },
      ),
    );
  }
}
```
**Explanation:** `ListView.builder` lazily renders only visible `ListTile` items, keeping scrolling smooth even for large lists.

---

## Intermediate

### Answer 5 (Lesson 01 — StatefulWidget & Navigation)
```dart
import 'package:flutter/material.dart';

class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int _count = 0;

  void _increment() => setState(() => _count++);
  void _reset() => setState(() => _count = 0);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Counter')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Count: $_count', style: const TextStyle(fontSize: 32)),
            const SizedBox(height: 16),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                ElevatedButton(onPressed: _increment, child: const Text('+')),
                const SizedBox(width: 12),
                OutlinedButton(onPressed: _reset, child: const Text('Reset')),
              ],
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(
                    builder: (_) => SummaryPage(count: _count),
                  ),
                );
              },
              child: const Text('View Summary'),
            ),
          ],
        ),
      ),
    );
  }
}

class SummaryPage extends StatelessWidget {
  final int count;
  const SummaryPage({super.key, required this.count});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Summary')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Final Count: $count', style: const TextStyle(fontSize: 28)),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: () => Navigator.pop(context),
              child: const Text('Go Back'),
            ),
          ],
        ),
      ),
    );
  }
}
```
**Explanation:** `setState()` triggers a rebuild when `_count` changes. `Navigator.push` passes `_count` to `SummaryPage`, and `Navigator.pop` returns to `CounterPage`.

---

### Answer 6 (Lesson 02 — Forms, Validation & HTTP APIs)
```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

Future<List<dynamic>> fetchPosts() async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts?_limit=5');
  final response = await http.get(url);

  if (response.statusCode == 200) {
    return jsonDecode(response.body) as List<dynamic>;
  } else {
    throw Exception('Failed to load posts (status ${response.statusCode})');
  }
}

class LoginFormPage extends StatefulWidget {
  const LoginFormPage({super.key});

  @override
  State<LoginFormPage> createState() => _LoginFormPageState();
}

class _LoginFormPageState extends State<LoginFormPage> {
  final _formKey = GlobalKey<FormState>();
  final _emailCtrl = TextEditingController();
  final _passwordCtrl = TextEditingController();

  @override
  void dispose() {
    _emailCtrl.dispose();
    _passwordCtrl.dispose();
    super.dispose();
  }

  void _submit() {
    if (_formKey.currentState!.validate()) {
      print('Logging in...');
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Login')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Form(
          key: _formKey,
          child: Column(
            children: [
              TextFormField(
                controller: _emailCtrl,
                decoration: const InputDecoration(labelText: 'Email'),
                validator: (v) =>
                    (v == null || !v.contains('@')) ? 'Enter a valid email' : null,
              ),
              const SizedBox(height: 12),
              TextFormField(
                controller: _passwordCtrl,
                obscureText: true,
                decoration: const InputDecoration(labelText: 'Password'),
                validator: (v) =>
                    (v == null || v.length < 6) ? 'Min 6 characters' : null,
              ),
              const SizedBox(height: 20),
              ElevatedButton(onPressed: _submit, child: const Text('Login')),
            ],
          ),
        ),
      ),
    );
  }
}
```
**Explanation:** `_formKey.currentState!.validate()` runs every `TextFormField`'s `validator`. `dispose()` cleans up controllers to prevent memory leaks.

---

### Answer 7 (Lesson 03 — Local Storage with SharedPreferences)
```dart
import 'package:shared_preferences/shared_preferences.dart';

class StorageService {
  static const _launchKey = 'launch_count';
  static const _darkModeKey = 'is_dark_mode';

  Future<int> incrementLaunchCount() async {
    final prefs = await SharedPreferences.getInstance();
    final current = prefs.getInt(_launchKey) ?? 0;
    final updated = current + 1;
    await prefs.setInt(_launchKey, updated);
    return updated;
  }

  Future<void> saveDarkMode(bool value) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setBool(_darkModeKey, value);
  }

  Future<bool> loadDarkMode() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getBool(_darkModeKey) ?? false;
  }
}
```
**Explanation:** `SharedPreferences.getInstance()` loads the device's persistent key-value store. Using `??` provides safe defaults on the very first app launch.

---

## Advanced

### Answer 8 (Lesson 01 — State Management with Provider)
```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

class CartProvider extends ChangeNotifier {
  final List<String> _items = [];

  List<String> get items => List.unmodifiable(_items);
  int get count => _items.length;

  void addItem(String item) {
    _items.add(item);
    notifyListeners();
  }

  void removeItem(String item) {
    _items.remove(item);
    notifyListeners();
  }

  void clearCart() {
    _items.clear();
    notifyListeners();
  }
}

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => CartProvider(),
      child: const MaterialApp(home: CartScreen()),
    ),
  );
}

class CartScreen extends StatelessWidget {
  const CartScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final cart = context.watch<CartProvider>();

    return Scaffold(
      appBar: AppBar(title: Text('Cart (${cart.count})')),
      body: ListView.builder(
        itemCount: cart.items.length,
        itemBuilder: (context, index) {
          final item = cart.items[index];
          return ListTile(
            title: Text(item),
            trailing: IconButton(
              icon: const Icon(Icons.delete),
              onPressed: () => context.read<CartProvider>().removeItem(item),
            ),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          final next = cart.count + 1;
          context.read<CartProvider>().addItem('Item #$next');
        },
        child: const Icon(Icons.add),
      ),
    );
  }
}
```
**Explanation:** `context.watch<CartProvider>()` rebuilds `CartScreen` whenever `notifyListeners()` is called, while `context.read<CartProvider>()` triggers actions inside button callbacks without listening.

---

### Answer 9 (Lesson 02 — Final Project: Complete Todo App)
```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

class Todo {
  final String id;
  final String title;
  bool isDone;

  Todo({required this.id, required this.title, this.isDone = false});

  Map<String, dynamic> toJson() => {
        'id': id,
        'title': title,
        'isDone': isDone,
      };

  factory Todo.fromJson(Map<String, dynamic> json) => Todo(
        id: json['id'] as String,
        title: json['title'] as String,
        isDone: json['isDone'] as bool,
      );
}

class TodoPage extends StatefulWidget {
  const TodoPage({super.key});

  @override
  State<TodoPage> createState() => _TodoPageState();
}

class _TodoPageState extends State<TodoPage> {
  static const _storageKey = 'todos_data';
  final List<Todo> _todos = [];
  final _ctrl = TextEditingController();

  @override
  void initState() {
    super.initState();
    _loadTodos();
  }

  @override
  void dispose() {
    _ctrl.dispose();
    super.dispose();
  }

  Future<void> _loadTodos() async {
    final prefs = await SharedPreferences.getInstance();
    final raw = prefs.getString(_storageKey);
    if (raw != null) {
      final decoded = jsonDecode(raw) as List<dynamic>;
      setState(() {
        _todos.addAll(decoded.map((e) => Todo.fromJson(e)));
      });
    }
  }

  Future<void> _saveTodos() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString(
      _storageKey,
      jsonEncode(_todos.map((t) => t.toJson()).toList()),
    );
  }

  void _addTodo() {
    final text = _ctrl.text.trim();
    if (text.isEmpty) return;
    setState(() {
      _todos.add(Todo(id: DateTime.now().toIso8601String(), title: text));
      _ctrl.clear();
    });
    _saveTodos();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Todo App')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(12),
            child: Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: _ctrl,
                    decoration: const InputDecoration(hintText: 'New task...'),
                  ),
                ),
                const SizedBox(width: 8),
                ElevatedButton(onPressed: _addTodo, child: const Text('Add')),
              ],
            ),
          ),
          Expanded(
            child: ListView.builder(
              itemCount: _todos.length,
              itemBuilder: (context, index) {
                final todo = _todos[index];
                return CheckboxListTile(
                  value: todo.isDone,
                  title: Text(
                    todo.title,
                    style: TextStyle(
                      decoration:
                          todo.isDone ? TextDecoration.lineThrough : null,
                    ),
                  ),
                  onChanged: (val) {
                    setState(() => todo.isDone = val ?? false);
                    _saveTodos();
                  },
                  secondary: IconButton(
                    icon: const Icon(Icons.delete, color: Colors.red),
                    onPressed: () {
                      setState(() => _todos.removeAt(index));
                      _saveTodos();
                    },
                  ),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```
**Explanation:** Converting each `Todo` to/from JSON allows storing the entire list as a single JSON string under `'todos_data'` in `SharedPreferences`.

---

### Answer 10 (Lesson 03 — App Theme, Dark Mode & Building for Release)
Dart code (`main.dart`):
```dart
import 'package:flutter/material.dart';

void main() => runApp(const ThemedApp());

class ThemedApp extends StatefulWidget {
  const ThemedApp({super.key});

  @override
  State<ThemedApp> createState() => _ThemedAppState();
}

class _ThemedAppState extends State<ThemedApp> {
  bool _isDark = false;

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Themed App',
      themeMode: _isDark ? ThemeMode.dark : ThemeMode.light,
      theme: ThemeData(
        useMaterial3: true,
        colorScheme: ColorScheme.fromSeed(
          seedColor: Colors.teal,
          brightness: Brightness.light,
        ),
      ),
      darkTheme: ThemeData(
        useMaterial3: true,
        colorScheme: ColorScheme.fromSeed(
          seedColor: Colors.teal,
          brightness: Brightness.dark,
        ),
      ),
      home: Scaffold(
        appBar: AppBar(title: const Text('Theme Settings')),
        body: SwitchListTile(
          title: const Text('Dark Mode'),
          value: _isDark,
          onChanged: (val) => setState(() => _isDark = val),
        ),
      ),
    );
  }
}
```

Release build commands:
```bash
# Release Android APK
flutter build apk --release

# Release Android App Bundle (.aab for Google Play)
flutter build appbundle --release

# Release Web build
flutter build web --release
```
**Explanation:** `ColorScheme.fromSeed` generates a full Material 3 palette for both light and dark modes from a single seed color (`Colors.teal`), and `themeMode` switches between them dynamically.
