# Advanced 02: Final Project — Complete Todo App

## In Simple Words
Now it's time to combine everything you have learned—**Widgets**, **ListView.builder**, **StatefulWidget** (or **Provider**), **Forms**, and **SharedPreferences**—into a clean, real-world **Todo App** that lets users add tasks, mark them complete, delete them, and keep them saved after restarting the app!

---

## 1. Defining a Clean `Todo` Model
Representing each task as a class with `toJson()` and `fromJson()` makes it easy to save and load from `SharedPreferences`.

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

## 2. Managing State & Persistence in `TodoPage`
Here is the core logic for loading, adding, toggling, and deleting todos while saving every change locally.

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

## 3. Building the Todo List UI
Using `CheckboxListTile` and `IconButton` gives you a polished Material UI with minimal code.

```dart
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('My Todos (${_todos.length})')),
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
                      hintText: 'Add a new task...',
                      border: OutlineInputBorder(),
                    ),
                    onSubmitted: (_) => _addTodo(),
                  ),
                ),
                const SizedBox(width: 8),
                ElevatedButton(onPressed: _addTodo, child: const Text('Add')),
              ],
            ),
          ),
          Expanded(
            child: _todos.isEmpty
                ? const Center(child: Text('No tasks yet. Add one above!'))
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

## Quick Reference: Project Architecture Checklist

| Layer | Responsibility |
| :--- | :--- |
| **Model (`Todo`)** | Defines data structure + `toJson` / `fromJson` |
| **State (`_todos`)** | Holds the current list and updates UI via `setState` |
| **Persistence (`_saveTodos`)** | Syncs changes to `SharedPreferences` |
| **UI (`ListView.builder`)** | Renders empty state or interactive `CheckboxListTile` rows |

---

## Common Mistakes & Tips

> **Tip:** Always `.trim()` user input before adding a task so users cannot accidentally add blank whitespace tasks.

> **Tip:** Showing a friendly empty state (`_todos.isEmpty ? Center(...) : ListView...`) makes your app feel finished and intentional rather than showing a blank white screen.

> **Tip:** Keep `Todo` in its own file (`lib/models/todo.dart`) as your project grows—separating models from UI widgets makes code much easier to maintain.

---

## Mini Exercise
1. Create a new Flutter project (or use an existing one) and add `shared_preferences`.
2. Put the `Todo` model and `TodoPage` together and run the app.
3. Add 3 tasks, check off 1 task, and delete 1 task.
4. Hot Restart (`R`) the app and verify the remaining 2 tasks (and their checked state) are still there!
5. Challenge: Add a `"Clear Completed"` button in the `AppBar` that removes all tasks where `todo.isDone == true`.
