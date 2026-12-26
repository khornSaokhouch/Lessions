# កម្រិតមធ្យម ០២: Forms និង HTTP API Requests

## 1. ការអានអក្សរពី Input (`TextEditingController`)
```dart
final _controller = TextEditingController();

TextField(
  controller: _controller,
  decoration: const InputDecoration(
    labelText: 'បញ្ចូលឈ្មោះរបស់អ្នក',
    border: OutlineInputBorder(),
  ),
);
```

## 2. ការហៅ REST API ដោយប្រើ `http`
ដំឡើង `http`៖
```bash
flutter pub add http
```

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

Future<List<dynamic>> fetchPosts() async {
  final res = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/posts'));
  if (res.statusCode == 200) {
    return jsonDecode(res.body);
  }
  throw Exception('ទាញទិន្នន័យមិនបានសម្រេច');
}
```
ប្រើ `FutureBuilder` ដើម្បីបង្ហាញ loading, error និងទិន្នន័យបញ្ជី!
