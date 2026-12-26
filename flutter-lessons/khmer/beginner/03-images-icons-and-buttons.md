# កម្រិតដំបូង ០៣: រូបភាព (Images), Icons និងប៊ូតុង

```dart
Column(
  children: [
    const Icon(Icons.favorite, color: Colors.red, size: 36),
    Image.network('https://picsum.photos/200', width: 150, height: 150),
    ElevatedButton(
      onPressed: () => debugPrint('បានចុចប៊ូតុង!'),
      child: const Text('ចុចទីនេះ'),
    ),
  ],
)
```
