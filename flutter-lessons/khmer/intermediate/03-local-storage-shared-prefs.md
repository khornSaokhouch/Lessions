# កម្រិតមធ្យម ០៣: ការរក្សាទុកទិន្នន័យក្នុងម៉ាស៊ីនដោយ SharedPreferences

## ពន្យល់ឱ្យងាយយល់
ពេលអ្នកប្រើប្រាស់បិទកម្មវិធីរបស់អ្នក ហើយបើកម្តងទៀតនៅពេលក្រោយ Variable ធម្មតាក្នុង Memory នឹងត្រូវលុបបាត់អស់។ ដើម្បីចងចាំការកំណត់សាមញ្ញៗ—ដូចជា **Dark Mode**, **ឈ្មោះអ្នកប្រើ**, **ភាសា** ឬ **Login token**—អ្នកត្រូវការកន្លែងផ្ទុកក្នុងឧបករណ៍។

**`shared_preferences`** គឺជា Plugin រក្សាទុកទិន្នន័យ Key-Value ដ៏សាមញ្ញបំផុតរបស់ Flutter (ស្រដៀងនឹង `localStorage` លើវេបសាយ)។

---

## ១. ការដំឡើង `shared_preferences`
បន្ថែម Package ចូលគម្រោងរបស់អ្នកដោយប្រើ Flutter CLI៖

```bash
flutter pub add shared_preferences
```

---

## ២. ការរក្សាទុក និងអានតម្លៃសាមញ្ញ
`SharedPreferences.getInstance()` ដំណើរការជា Asynchronous ដូច្នេះត្រូវប្រើ `async` និង `await`។

```dart
import 'package:shared_preferences/shared_preferences.dart';

// រក្សាទុកតម្លៃក្នុងឧបករណ៍
Future<void> saveUserSettings(String name, bool isDark) async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('username', name);
  await prefs.setBool('dark_mode', isDark);
  await prefs.setInt('launch_count', 1);
}

// អានតម្លៃមកវិញ (ផ្តល់តម្លៃលំនាំដើមដោយប្រើ ??)
Future<void> loadUserSettings() async {
  final prefs = await SharedPreferences.getInstance();
  final String username = prefs.getString('username') ?? 'ភ្ញៀវ';
  final bool isDark = prefs.getBool('dark_mode') ?? false;
  print('អ្នកប្រើ: $username, Dark Mode: $isDark');
}
```

---

## ៣. ការរក្សាទុកបញ្ជី Objects (JSON Encoding)
`SharedPreferences` រក្សាទុកតែប្រភេទទិន្នន័យមូលដ្ឋាន (`String`, `int`, `double`, `bool`, `List<String>`)។ ដើម្បីរក្សាទុកបញ្ជី Object (ដូចជាបញ្ជី Todo) សូមបំប្លែងវាទៅជា JSON string ដោយប្រើ `jsonEncode` / `jsonDecode`។

```dart
import 'dart:convert';
import 'package:shared_preferences/shared_preferences.dart';

// រក្សាទុក List of Maps ជា JSON string តែមួយ
Future<void> saveTodos(List<Map<String, dynamic>> todos) async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('todos_json', jsonEncode(todos));
}

// ទាញ និងបំប្លែង JSON string ត្រឡប់ទៅជា List វិញ
Future<List<Map<String, dynamic>>> loadTodos() async {
  final prefs = await SharedPreferences.getInstance();
  final raw = prefs.getString('todos_json');
  if (raw == null) return [];
  return List<Map<String, dynamic>>.from(jsonDecode(raw));
}
```

---

## តារាងសង្ខេប៖ Methods របស់ `SharedPreferences`

| Method | ប្រភេទទិន្នន័យ |
| :--- | :--- |
| `prefs.setString(key, val)` / `prefs.getString(key)` | `String` |
| `prefs.setBool(key, val)` / `prefs.getBool(key)` | `bool` |
| `prefs.setInt(key, val)` / `prefs.getInt(key)` | `int` |
| `prefs.setDouble(key, val)` / `prefs.getDouble(key)` | `double` |
| `prefs.setStringList(key, val)` / `prefs.getStringList(key)` | `List<String>` |
| `prefs.remove(key)` | លុប Key មួយ |
| `prefs.clear()` | លុប Key ដែលបានរក្សាទុក **ទាំងអស់** |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** កុំរក្សាទុកព័ត៌មានសម្ងាត់ដូចជាពាក្យសម្ងាត់ ឬលេខកាតធនាគារក្នុង `SharedPreferences`—វាត្រូវបានរក្សាទុកជាអត្ថបទធម្មតា។ សូមប្រើ `flutter_secure_storage` សម្រាប់ទិន្នន័យសម្ងាត់។

> **Tip:** ត្រូវដោះស្រាយតម្លៃ `null` ជានិច្ចពេលអានដោយប្រើ `prefs.getString(...) ?? 'default'` ព្រោះ Key នោះមិនទាន់មានទេនៅពេលអ្នកប្រើបើកកម្មវិធីលើកដំបូង។

> **Tip:** `SharedPreferences` សម្រាប់ទិន្នន័យ **តូចៗ** (ការកំណត់, Flag, បញ្ជីតូច)។ សម្រាប់ទិន្នន័យធំ ឬការ Query ស្មុគស្មាញ គួរប្រើ Database ដូចជា **SQLite (`sqflite`)** ឬ **Isar/Hive**។

---

## លំហាត់អនុវត្ត
១. បន្ថែម `shared_preferences` ចូលគម្រោងដោយ `flutter pub add shared_preferences`។
២. បង្កើត `StatefulWidget` សាមញ្ញដែលមាន `TextField` សម្រាប់ឈ្មោះអ្នកប្រើ និងប៊ូតុង `"រក្សាទុកឈ្មោះ"`។
៣. ពេលចុច `"រក្សាទុកឈ្មោះ"` សូមរក្សាទុកឈ្មោះក្រោម Key `'saved_name'` ហើយ Update UI។
៤. ក្នុង `initState()` ទាញ `'saved_name'` ពី `SharedPreferences` ហើយបង្ហាញ `"សូមស្វាគមន៍ត្រឡប់មកវិញ, <name>!"`។
៥. ធ្វើ Hot Restart (`R`) ហើយផ្ទៀងផ្ទាត់ថាឈ្មោះដែលបានរក្សាទុកនៅតែបង្ហាញដដែល!
