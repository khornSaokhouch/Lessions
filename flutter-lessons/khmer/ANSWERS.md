# ចម្លើយលំហាត់ Flutter (១០ លំហាត់)

ដំណោះស្រាយពេញលេញសម្រាប់លំហាត់ទាំង ១០ នៅក្នុង [HOMEWORK.md](./HOMEWORK.md)។

---

## កម្រិតដំបូង

### ចម្លើយទី ១ (មេរៀនទី ០១ — មូលដ្ឋាន Dart និងការដំឡើង Flutter)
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
**ការពន្យល់៖** `prices[item] ?? 0.0` ការពារករណីគ្មាន key ហើយ `toStringAsFixed(2)` បង្ហាញទសភាគ ២ ខ្ទង់។

---

### ចម្លើយទី ២ (មេរៀនទី ០២ — Widgets និង Layouts)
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
**ការពន្យល់៖** `mainAxisSize: MainAxisSize.min` ធ្វើឱ្យ `Column` រួមទំហំត្រឹមមាតិការបស់វា មិនលាតពេញកម្ពស់អេក្រង់ឡើយ។

---

### ចម្លើយទី ៣ (មេរៀនទី ០៣ — រូបភាព Icons និង Buttons)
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
**ការពន្យល់៖** `ClipRRect` កាត់ជ្រុងរូបភាព `Image.network` ឱ្យមូល ចំណែក `ElevatedButton.icon` ផ្សំ Icon និងអក្សរក្នុងប៊ូតុងតែមួយ។

---

### ចម្លើយទី ៤ (មេរៀនទី ០៤ — ListView និងការ Scroll)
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
**ការពន្យល់៖** `ListView.builder` បង្កើតតែ `ListTile` ដែលមើលឃើញលើអេក្រង់ ជួយឱ្យការ Scroll រលូនទោះបីបញ្ជីវែងក៏ដោយ។

---

## កម្រិតមធ្យម

### ចម្លើយទី ៥ (មេរៀនទី ០១ — StatefulWidget និង Navigation)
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
**ការពន្យល់៖** `setState()` គូរ UI ឡើងវិញពេល `_count` ប្តូរ។ `Navigator.push` បញ្ជូន `_count` ទៅ `SummaryPage` ហើយ `Navigator.pop` ត្រឡប់មកវិញ។

---

### ចម្លើយទី ៦ (មេរៀនទី ០២ — Forms, ការផ្ទៀងផ្ទាត់ និង HTTP APIs)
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
**ការពន្យល់៖** `_formKey.currentState!.validate()` ពិនិត្យ `validator` របស់ `TextFormField` ទាំងអស់។ `dispose()` សម្អាត controllers ដើម្បីកុំឱ្យស៊ី Memory។

---

### ចម្លើយទី ៧ (មេរៀនទី ០៣ — ការរក្សាទុកទិន្នន័យដោយ SharedPreferences)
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
**ការពន្យល់៖** `SharedPreferences.getInstance()` ទាញយកកន្លែងផ្ទុក Key-Value ក្នុងឧបករណ៍ ហើយ `??` ផ្តល់តម្លៃលំនាំដើមពេលបើកកម្មវិធីលើកដំបូង។

---

## កម្រិតខ្ពស់

### ចម្លើយទី ៨ (មេរៀនទី ០១ — ការគ្រប់គ្រង State ដោយ Provider)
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
**ការពន្យល់៖** `context.watch<CartProvider>()` គូរ `CartScreen` ឡើងវិញរាល់ពេលហៅ `notifyListeners()` ចំណែក `context.read<CartProvider>()` ហៅមុខងារក្នុងប៊ូតុងដោយមិនស្តាប់ការផ្លាស់ប្តូរ។

---

### ចម្លើយទី ៩ (មេរៀនទី ០២ — គម្រោងបញ្ចប់៖ កម្មវិធី Todo ពេញលេញ)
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
**ការពន្យល់៖** ការបំប្លែង `Todo` ទៅ/ពី JSON អនុញ្ញាតឱ្យរក្សាទុកបញ្ជីទាំងមូលជាអក្សរ JSON តែមួយនៅក្នុង `SharedPreferences`។

---

### ចម្លើយទី ១០ (មេរៀនទី ០៣ — Theme, Dark Mode និងការ Build សម្រាប់ Release)
កូដ Dart (`main.dart`):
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

ពាក្យបញ្ជា Build Release:
```bash
# Release Android APK
flutter build apk --release

# Release Android App Bundle (.aab សម្រាប់ Google Play)
flutter build appbundle --release

# Release Web build
flutter build web --release
```
**ការពន្យល់៖** `ColorScheme.fromSeed` បង្កើតក្ដារពណ៌ Material 3 ពេញលេញសម្រាប់ទាំង Light និង Dark mode ពីពណ៌គោលតែមួយ (`Colors.teal`) ហើយ `themeMode` ប្តូររវាងពួកវាដោយស្វ័យប្រវត្តិ។
