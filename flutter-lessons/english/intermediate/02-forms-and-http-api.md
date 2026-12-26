# Intermediate 02: Forms & HTTP API Requests

## 1. Reading Text Input (`TextEditingController`)
```dart
final _controller = TextEditingController();

TextField(
  controller: _controller,
  decoration: const InputDecoration(
    labelText: 'Enter your name',
    border: OutlineInputBorder(),
  ),
);
```

## 2. Calling a REST API with `http`
Add `http` in `pubspec.yaml`:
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
  throw Exception('Failed to load posts');
}
```
Use `FutureBuilder` to display loading, error, and list data cleanly!
