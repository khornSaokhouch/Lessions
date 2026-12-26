# Beginner 04: `ListView.builder` & Scrolling

Use `ListView.builder` to display long lists smoothly:
```dart
final items = ['Lesson 1', 'Lesson 2', 'Lesson 3'];

ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    return Card(
      child: ListTile(
        leading: const Icon(Icons.book),
        title: Text(items[index]),
      ),
    );
  },
)
```
