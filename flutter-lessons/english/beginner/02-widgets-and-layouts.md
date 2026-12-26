# Beginner 02: Widgets & Layouts

In Flutter, **everything is a Widget** (Text, Button, Padding, Column, Row).

## 1. `StatelessWidget` & Layout Basics
```dart
import 'package:flutter/material.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('My Flutter App')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text('Welcome!', style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold)),
            const SizedBox(height: 12),
            Row(
              children: const [
                Icon(Icons.star, color: Colors.amber),
                SizedBox(width: 8),
                Text('Learning Flutter Layouts'),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

## Mini Exercise
Add an `ElevatedButton` below the `Row` that prints `"Pressed!"` to the console.
