# កម្រិតមធ្យម ០១: `StatefulWidget` និង Navigation

## 1. ការកែ UI ដោយប្រើ `setState()`
```dart
class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('ចំនួន: $_count', style: const TextStyle(fontSize: 28)),
            ElevatedButton(
              onPressed: () => setState(() => _count++),
              child: const Text('បន្ថែម +1'),
            ),
          ],
        ),
      ),
    );
  }
}
```

## 2. ការផ្លាស់ប្តូរទំព័រ (Navigation)
```dart
// ទៅទំព័រទី ២
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => const DetailScreen()),
);

// ត្រឡប់ក្រោយ
Navigator.pop(context);
```
