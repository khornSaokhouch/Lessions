# កម្រិតមធ្យម ០២: Forms, ការផ្ទៀងផ្ទាត់ និង HTTP APIs

## ពន្យល់ឱ្យងាយយល់
កម្មវិធីពិតប្រាកដមិនត្រឹមតែបង្ហាញអក្សរថេរទេ—វាប្រមូលទិន្នន័យពីអ្នកប្រើប្រាស់តាមរយៈ **Forms** (ដូចជា Login ឬ Signup) និងទាញទិន្នន័យផ្ទាល់ពី Server តាម **HTTP APIs** (JSON)។

ក្នុង Flutter អ្នកផ្ទៀងផ្ទាត់ទិន្នន័យបញ្ចូលដោយប្រើ `Form` + `TextFormField` ហើយទាញទិន្នន័យពីអ៊ីនធឺណិតដោយប្រើ `async` / `await` ជាមួយ Package **`http`**។

---

## ១. ការបង្កើត Form ដែលមានការផ្ទៀងផ្ទាត់ដោយ `TextFormField`
ប្រើ `GlobalKey<FormState>` ដើម្បីពិនិត្យគ្រប់ប្រអប់បញ្ចូលក្នុងពេលតែមួយ និង `TextEditingController` ដើម្បីអានអ្វីដែលអ្នកប្រើបានវាយ។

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
    _emailCtrl.dispose(); // ត្រូវ dispose controller ជានិច្ចដើម្បីកុំឱ្យលេចធ្លាយ Memory!
    super.dispose();
  }

  void _submit() {
    if (_formKey.currentState!.validate()) {
      print('អ៊ីមែលត្រឹមត្រូវ: ${_emailCtrl.text}');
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
            decoration: const InputDecoration(labelText: 'អ៊ីមែល'),
            validator: (value) {
              if (value == null || !value.contains('@')) {
                return 'សូមបញ្ចូលអ៊ីមែលឱ្យបានត្រឹមត្រូវ';
              }
              return null; // null មានន័យថាត្រឹមត្រូវ!
            },
          ),
          const SizedBox(height: 16),
          ElevatedButton(onPressed: _submit, child: const Text('ចូលគណនី')),
        ],
      ),
    );
  }
}
```

---

## ២. ការទាញទិន្នន័យ JSON ពី HTTP API
ដំបូង បន្ថែម Package `http` ចូលគម្រោង៖
```bash
flutter pub add http
```

បន្ទាប់មកប្រើ `http.get` ក្នុង Function `async` ហើយបំប្លែង JSON string ដោយ `jsonDecode` ពី `dart:convert`៖

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

Future<List<dynamic>> fetchPosts() async {
  final url = Uri.parse('https://jsonplaceholder.typicode.com/posts');
  final response = await http.get(url);

  if (response.statusCode == 200) {
    return jsonDecode(response.body) as List<dynamic>;
  } else {
    throw Exception('បរាជ័យក្នុងការទាញទិន្នន័យ (Status: ${response.statusCode})');
  }
}
```

---

## ៣. ការបង្ហាញទិន្នន័យ Async ដោយ `FutureBuilder`
`FutureBuilder` គ្រប់គ្រងស្ថានភាព **កំពុងផ្ទុក (loading)**, **កំហុស (error)** និង **ជោគជ័យ (data)** របស់ `Future` ដោយស្វ័យប្រវត្តិ!

```dart
FutureBuilder<List<dynamic>>(
  future: fetchPosts(),
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return const Center(child: CircularProgressIndicator());
    }
    if (snapshot.hasError) {
      return Center(child: Text('មានបញ្ហា: ${snapshot.error}'));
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

## តារាងសង្ខេប៖ Forms និង Networking

| ឧបករណ៍ / Class | តួនាទី |
| :--- | :--- |
| `GlobalKey<FormState>` | ហៅ `.validate()` និង `.save()` លើ `Form` |
| `TextEditingController` | អាន/សម្អាតអត្ថបទក្នុង `TextFormField` |
| `validator: (v) => ...` | ត្រឡប់សារកំហុស `String` បើខុស ឬ `null` បើត្រឹមត្រូវ |
| `http.get(Uri.parse(...))` | ផ្ញើសំណើ HTTP GET |
| `jsonDecode(response.body)` | បំប្លែង JSON string ទៅជា Dart `Map` ឬ `List` |
| `FutureBuilder` | បង្កើត UI តាមស្ថានភាព loading/error/data នៃ `Future` |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** កុំហៅ `fetchPosts()` ផ្ទាល់ក្នុង `FutureBuilder(future: fetchPosts(), ...)` ប្រសិនបើ Widget របស់អ្នក Rebuild ញឹកញាប់ (ឧ. តាម `setState`)—បើមិនដូច្នេះទេ វានឹងទាញ API ម្តងទៀតរាល់ពេល Rebuild! គួររក្សាទុក `Future` ក្នុង Variable នៅ `initState()`។

> **Tip:** ត្រូវហៅ `_controller.dispose()` ជានិច្ចក្នុង `State.dispose()` ដើម្បីកុំឱ្យ Text controller លេចធ្លាយ Memory ពេលបិទអេក្រង់។

> **Tip:** ពេលសាកល្បងលើ Android ត្រូវប្រាកដថា `AndroidManifest.xml` មាន `<uses-permission android:name="android.permission.INTERNET"/>` សម្រាប់ Release build។

---

## លំហាត់អនុវត្ត
១. រត់ `flutter pub add http` ក្នុងគម្រោង Flutter មួយ។
២. បង្កើតអេក្រង់ដែលប្រើ `FutureBuilder` ដើម្បីទាញ Post ពី `https://jsonplaceholder.typicode.com/posts`។
៣. បង្ហាញ `CircularProgressIndicator` ពេលកំពុងទាញ សារកំហុសពេលគ្មានអ៊ីនធឺណិត និង `ListView.builder` បង្ហាញ `title` នៃ Post នីមួយៗពេលទាញបាន។
៤. បន្ថែម៖ ដាក់ `TextFormField` ដែលមាន `validator` តម្រូវឱ្យវាយយ៉ាងតិច ៣ តួអក្សរមុនពេល Submit។
