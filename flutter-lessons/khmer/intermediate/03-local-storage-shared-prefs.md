# កម្រិតមធ្យម ០៣: Local Storage (`shared_preferences`)

រក្សាទុកការកំណត់តូចៗ (ដូចជាឈ្មោះអ្នកប្រើ ឬ Dark Mode) លើទូរស័ព្ទ៖
```bash
flutter pub add shared_preferences
```
```dart
import 'package:shared_preferences/shared_preferences.dart';

// រក្សាទុក
final prefs = await SharedPreferences.getInstance();
await prefs.setString('username', 'Alex');

// អានមកវិញ
final name = prefs.getString('username') ?? 'ភ្ញៀវ';
```
