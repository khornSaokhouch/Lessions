# Intermediate 03: Local Storage (`shared_preferences`)

Save small user settings (like username or dark mode) on the device:
```bash
flutter pub add shared_preferences
```
```dart
import 'package:shared_preferences/shared_preferences.dart';

// Save
final prefs = await SharedPreferences.getInstance();
await prefs.setString('username', 'Alex');

// Read
final name = prefs.getString('username') ?? 'Guest';
```
