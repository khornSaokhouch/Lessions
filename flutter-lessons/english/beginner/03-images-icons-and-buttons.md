# Beginner 03: Images, Icons & Buttons

```dart
Column(
  children: [
    const Icon(Icons.favorite, color: Colors.red, size: 36),
    Image.network('https://picsum.photos/200', width: 150, height: 150),
    ElevatedButton(
      onPressed: () => debugPrint('Button clicked!'),
      child: const Text('Click Me'),
    ),
  ],
)
```
