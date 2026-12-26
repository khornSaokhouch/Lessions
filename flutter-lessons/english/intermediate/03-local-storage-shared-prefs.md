# Intermediate 03: Local Storage with SharedPreferences

## In Simple Words
When a user closes your app and reopens it later, normal variables in memory are wiped clean. To remember simple settings—like **Dark Mode**, **username**, **selected language**, or a **login token**—you need local storage on the device.

**`shared_preferences`** is Flutter's simplest key-value storage plugin (similar to `localStorage` on the web).

---

## 1. Installing `shared_preferences`
Add the package to your project using the Flutter CLI:

```bash
flutter pub add shared_preferences
```

---

## 2. Saving & Reading Simple Values
`SharedPreferences.getInstance()` is asynchronous, so use `async` and `await`.

```dart
import 'package:shared_preferences/shared_preferences.dart';

// Save values to device storage
Future<void> saveUserSettings(String name, bool isDark) async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('username', name);
  await prefs.setBool('dark_mode', isDark);
  await prefs.setInt('launch_count', 1);
}

// Read values back (provide default fallback with ??)
Future<void> loadUserSettings() async {
  final prefs = await SharedPreferences.getInstance();
  final String username = prefs.getString('username') ?? 'Guest';
  final bool isDark = prefs.getBool('dark_mode') ?? false;
  print('User: $username, Dark Mode: $isDark');
}
```

---

## 3. Saving a List of Objects (JSON Encoding)
`SharedPreferences` only stores primitives (`String`, `int`, `double`, `bool`, `List<String>`). To save a list of custom objects (like Todo items), convert it to a JSON string using `jsonEncode` / `jsonDecode`.

```dart
import 'dart:convert';
import 'package:shared_preferences/shared_preferences.dart';

// Save a list of maps as a single JSON string
Future<void> saveTodos(List<Map<String, dynamic>> todos) async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('todos_json', jsonEncode(todos));
}

// Load and decode the JSON string back into a List
Future<List<Map<String, dynamic>>> loadTodos() async {
  final prefs = await SharedPreferences.getInstance();
  final raw = prefs.getString('todos_json');
  if (raw == null) return [];
  return List<Map<String, dynamic>>.from(jsonDecode(raw));
}
```

---

## Quick Reference: `SharedPreferences` Methods

| Method | Data Type |
| :--- | :--- |
| `prefs.setString(key, val)` / `prefs.getString(key)` | `String` |
| `prefs.setBool(key, val)` / `prefs.getBool(key)` | `bool` |
| `prefs.setInt(key, val)` / `prefs.getInt(key)` | `int` |
| `prefs.setDouble(key, val)` / `prefs.getDouble(key)` | `double` |
| `prefs.setStringList(key, val)` / `prefs.getStringList(key)` | `List<String>` |
| `prefs.remove(key)` | Deletes one key |
| `prefs.clear()` | Deletes **all** saved keys |

---

## Common Mistakes & Tips

> **Tip:** Never store sensitive secrets like passwords or credit card numbers in `SharedPreferences`—it is stored as plain text on the device. Use `flutter_secure_storage` for sensitive tokens.

> **Tip:** Always handle `null` when reading with `prefs.getString(...) ?? 'default'`, because the key won't exist the very first time the user opens your app.

> **Tip:** `SharedPreferences` is meant for **small** data (settings, flags, small lists). For large datasets or complex queries, use a local database like **SQLite (`sqflite`)** or **Isar/Hive**.

---

## Mini Exercise
1. Add `shared_preferences` to your project with `flutter pub add shared_preferences`.
2. Build a simple `StatefulWidget` with a `TextField` for the user's name and a `"Save Name"` button.
3. When `"Save Name"` is pressed, save the name under the key `'saved_name'` and update the UI.
4. In `initState()`, load `'saved_name'` from `SharedPreferences` and display `"Welcome back, <name>!"`.
5. Hot Restart (`R`) the app and verify your saved name is still displayed!
