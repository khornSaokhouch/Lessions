# កម្រិតដំបូង ០៤: `ListView.builder` និងការ Scroll

ប្រើ `ListView.builder` ដើម្បីបង្ហាញបញ្ជីវែងៗបានរលូន៖
```dart
final items = ['មេរៀនទី ១', 'មេរៀនទី ២', 'មេរៀនទី ៣'];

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
