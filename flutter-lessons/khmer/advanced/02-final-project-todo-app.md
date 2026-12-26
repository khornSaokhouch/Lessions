# កម្រិតខ្ពស់ ០២: គម្រោងបញ្ចប់ — កម្មវិធី Todo ពេញលេញ

## ពន្យល់ឱ្យងាយយល់
ឥឡូវនេះដល់ពេលផ្សំអ្វីគ្រប់យ៉ាងដែលអ្នកបានរៀន—**Widgets**, **ListView.builder**, **StatefulWidget** (ឬ **Provider**), **Forms** និង **SharedPreferences**—ទៅជា **កម្មវិធី Todo** ពិតប្រាកដមួយ ដែលអនុញ្ញាតឱ្យអ្នកប្រើបន្ថែមកិច្ចការ គូសធីកពេលរួចរាល់ លុបចោល និងរក្សាទុកទិន្នន័យទោះបីបើកកម្មវិធីឡើងវិញក៏ដោយ!

---

## ១. ការបង្កើត Model `Todo` ឱ្យស្អាត
ការតំណាងកិច្ចការនីមួយៗជា Class ដែលមាន `toJson()` និង `fromJson()` ធ្វើឱ្យងាយស្រួលរក្សាទុក និងទាញពី `SharedPreferences`។

```dart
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
        id: json['id'],
        title: json['title'],
        isDone: json['isDone'] ?? false,
      );
}
```

---

## ២. ការគ្រប់គ្រង State និងការរក្សាទុកក្នុង `TodoPage`
ខាងក្រោមនេះជា Logic ស្នូលសម្រាប់ទាញ បន្ថែម គូសធីក និងលុប Todo ដោយរក្សាទុករាល់ការផ្លាស់ប្តូរក្នុងម៉ាស៊ីន។

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

class TodoPage extends StatefulWidget {
  const TodoPage({super.key});

  @override
  State<TodoPage> createState() => _TodoPageState();
}

class _TodoPageState extends State<TodoPage> {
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
    final raw = prefs.getString('todos');
    if (raw != null) {
      final list = jsonDecode(raw) as List;
      setState(() {
        _todos.addAll(list.map((e) => Todo.fromJson(e)));
      });
    }
  }

  Future<void> _saveTodos() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('todos', jsonEncode(_todos.map((e) => e.toJson()).toList()));
  }

  void _addTodo() {
    final text = _ctrl.text.trim();
    if (text.isEmpty) return;
    setState(() {
      _todos.insert(0, Todo(id: DateTime.now().toString(), title: text));
      _ctrl.clear();
    });
    _saveTodos();
  }
```

---

## ៣. ការសាងសង់ UI សម្រាប់បញ្ជី Todo
ការប្រើ `CheckboxListTile` និង `IconButton` ផ្តល់ឱ្យអ្នកនូវ Material UI ដ៏ស្អាតដោយសរសេរកូដតិច។

```dart
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('កិច្ចការរបស់ខ្ញុំ (${_todos.length})')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(12),
            child: Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: _ctrl,
                    decoration: const InputDecoration(
                      hintText: 'បន្ថែមកិច្ចការថ្មី...',
                      border: OutlineInputBorder(),
                    ),
                    onSubmitted: (_) => _addTodo(),
                  ),
                ),
                const SizedBox(width: 8),
                ElevatedButton(onPressed: _addTodo, child: const Text('បន្ថែម')),
              ],
            ),
          ),
          Expanded(
            child: _todos.isEmpty
                ? const Center(child: Text('មិនទាន់មានកិច្ចការទេ។ សូមបន្ថែមខាងលើ!'))
                : ListView.builder(
                    itemCount: _todos.length,
                    itemBuilder: (context, index) {
                      final todo = _todos[index];
                      return CheckboxListTile(
                        value: todo.isDone,
                        title: Text(
                          todo.title,
                          style: TextStyle(
                            decoration: todo.isDone ? TextDecoration.lineThrough : null,
                          ),
                        ),
                        onChanged: (val) {
                          setState(() => todo.isDone = val ?? false);
                          _saveTodos();
                        },
                        secondary: IconButton(
                          icon: const Icon(Icons.delete_outline, color: Colors.red),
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

---

## តារាងសង្ខេប៖ រចនាសម្ព័ន្ធគម្រោង

| ផ្នែក (Layer) | តួនាទី |
| :--- | :--- |
| **Model (`Todo`)** | កំណត់ទម្រង់ទិន្នន័យ + `toJson` / `fromJson` |
| **State (`_todos`)** | រក្សាបញ្ជីបច្ចុប្បន្ន និង Update UI តាម `setState` |
| **Persistence (`_saveTodos`)** | រក្សាទុកការផ្លាស់ប្តូរទៅ `SharedPreferences` |
| **UI (`ListView.builder`)** | បង្ហាញស្ថានភាពទទេ ឬជួរ `CheckboxListTile` |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** ត្រូវប្រើ `.trim()` លើអត្ថបទដែលអ្នកប្រើវាយជានិច្ច ដើម្បីកុំឱ្យអ្នកប្រើអាចបន្ថែមកិច្ចការទទេដែលមានតែដកឃ្លា។

> **Tip:** ការបង្ហាញសារពេលទទេ (`_todos.isEmpty ? Center(...) : ListView...`) ធ្វើឱ្យកម្មវិធីមើលទៅមានរបៀបរៀបរយ ជាជាងបង្ហាញអេក្រង់ពណ៌សទទេ។

> **Tip:** ដាក់ `Todo` ក្នុងឯកសារដាច់ដោយឡែក (`lib/models/todo.dart`) ពេលគម្រោងធំឡើង—ការបំបែក Model ចេញពី UI ធ្វើឱ្យកូដងាយស្រួលថែទាំ។

---

## លំហាត់អនុវត្ត
១. បង្កើតគម្រោង Flutter ថ្មី ហើយបន្ថែម `shared_preferences`។
២. ផ្គុំ `Todo` model និង `TodoPage` ចូលគ្នា ហើយដំណើរការកម្មវិធី។
៣. បន្ថែមកិច្ចការ ៣ គូសធីក ១ និងលុប ១។
៤. ធ្វើ Hot Restart (`R`) ហើយផ្ទៀងផ្ទាត់ថាកិច្ចការ ២ ដែលនៅសល់ (និងស្ថានភាពធីករបស់វា) នៅតែមានដដែល!
៥. សាកល្បងបន្ថែម៖ ដាក់ប៊ូតុង `"សម្អាតកិច្ចការរួច"` ក្នុង `AppBar` ដើម្បីលុបកិច្ចការទាំងអស់ដែល `todo.isDone == true`។
