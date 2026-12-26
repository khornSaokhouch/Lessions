# Intermediate 02: Forms, Validation & HTTP APIs

## In Simple Words
Real apps don't just display hardcoded text—they collect user input through **Forms** (like login or signup) and fetch live data from servers over **HTTP APIs** (JSON).

In Flutter, you validate inputs using `Form` + `TextFormField`, and you fetch internet data asynchronously using `async` / `await` with the **`http`** package.

---

## 1. Building a Validated Form with `TextFormField`
Use a `GlobalKey<FormState>` to trigger validation on all fields at once, and `TextEditingController` to read what the user typed.

```dart
class LoginForm extends StatefulWidget {
  const LoginForm({super.key});

  @override
  State<LoginForm> createState() => _LoginFormState();
}

class _LoginFormState extends State<LoginForm> {
  final _formKey = GlobalKey<FormState>();
  final _emailCtrl = TextEditingController();

  @override
  void dispose() {
    _emailCtrl.dispose(); // Always dispose controllers to prevent memory leaks!
    super.dispose();
  }

  void _submit() {
    if (_formKey.currentState!.validate()) {
      print('Valid email: ${_emailCtrl.text}');
    }
  }

  @override
  Widget build(BuildContext context) {
    return Form(
      key: _formKey,
      child: Column(
        children: [
          TextFormField(
            controller: _emailCtrl,
            decoration: const InputDecoration(labelText: 'Email'),
            validator: (value) {
              if (value == null || !value.contains('@')) {
                return 'Please enter a valid email';
              }
              return null; // null means valid!
            },
          ),
          const SizedBox(height: 16),
          ElevatedButton(onPressed: _submit, child: const Text('Login')),
        ],
      ),
    );
  }
}
```

---

## 2. Fetching JSON Data from an HTTP API
First, add `http` to your project:
```bash
flutter pub add http
```

Then use `http.get` inside an `async` function and parse the JSON string with `jsonDecode` from `dart:convert`:

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

Future<List<dynamic>> fetchPosts() async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  final response = await http.get(url);

  if (response.statusCode == 200) {
    return jsonDecode(response.body) as List<dynamic>;
  } else {
    throw Exception('Failed to load posts (Status: ${response.statusCode})');
  }
}
```

---

## 3. Rendering Async Data with `FutureBuilder`
`FutureBuilder` automatically handles the **loading**, **error**, and **success** states of a `Future`!

```dart
FutureBuilder<List<dynamic>>(
  future: fetchPosts(),
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return const Center(child: CircularProgressIndicator());
    }
    if (snapshot.hasError) {
      return Center(child: Text('Error: ${snapshot.error}'));
    }
    final posts = snapshot.data ?? [];
    return ListView.builder(
      itemCount: posts.length,
      itemBuilder: (context, index) => ListTile(
        title: Text(posts[index]['title']),
      ),
    );
  },
)
```

---

## Quick Reference: Forms & Networking

| Tool / Class | Role |
| :--- | :--- |
| `GlobalKey<FormState>` | Triggers `.validate()` and `.save()` on a `Form` |
| `TextEditingController` | Reads/clears text inside a `TextFormField` |
| `validator: (v) => ...` | Returns an error `String` if invalid, or `null` if valid |
| `http.get(Uri.parse(...))` | Sends an HTTP GET request |
| `jsonDecode(response.body)` | Converts a JSON string into Dart `Map` or `List` |
| `FutureBuilder` | Builds UI based on a `Future`'s loading/error/data state |

---

## Common Mistakes & Tips

> **Tip:** Don't call `fetchPosts()` directly inside `FutureBuilder(future: fetchPosts(), ...)` if your widget rebuilds often (e.g., via `setState`), or it will re-fetch on every rebuild! Store the `Future` in a variable inside `initState()`.

> **Tip:** Always call `_controller.dispose()` inside `State.dispose()` so text controllers don't leak memory when the screen closes.

> **Tip:** When testing on Android, make sure `AndroidManifest.xml` includes `<uses-permission android:name="android.permission.INTERNET"/>` for release builds.

---

## Mini Exercise
1. Run `flutter pub add http` in a Flutter project.
2. Create a screen that uses `FutureBuilder` to fetch posts from `https://jsonplaceholder.typicode.com/posts`.
3. Show a `CircularProgressIndicator` while loading, an error message if offline, and a `ListView.builder` showing each post's `title` once loaded.
4. Bonus: Add a `TextFormField` above or on a separate tab with a validator that requires at least 3 characters before submitting.
