# កម្រិតដំបូង ០២: Widgets និង Layouts

ក្នុង Flutter **អ្វីៗទាំងអស់គឺជា Widget** (Text, Button, Padding, Column, Row)។

## 1. `StatelessWidget` និង Layout មូលដ្ឋាន
```dart
import 'package:flutter/material.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('កម្មវិធី Flutter របស់ខ្ញុំ')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text('សូមស្វាគមន៍!', style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold)),
            const SizedBox(height: 12),
            Row(
              children: const [
                Icon(Icons.star, color: Colors.amber),
                SizedBox(width: 8),
                Text('កំពុងរៀន Flutter Layouts'),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

## លំហាត់អនុវត្ត
បន្ថែម `ElevatedButton` នៅក្រោម `Row` ដែល print `"Pressed!"` ក្នុង Console។
