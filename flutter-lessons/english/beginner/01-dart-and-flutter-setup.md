# Beginner 01: Dart Basics & Flutter Setup

## 1. What is Flutter?
**Flutter** is Google's UI toolkit for building **iOS, Android, Web, and Desktop** apps from a single **Dart** codebase.

## 2. Dart Quick Cheat Sheet
```dart
void main() {
  final String appName = "My App";
  int count = 1;
  List<String> items = ["Apple", "Banana"];

  print("Welcome to $appName ($count)");
}
```

## 3. Create & Run Your First Flutter App
```bash
flutter doctor                  # Check SDK setup
flutter create my_first_app      # Create project
cd my_first_app
flutter run                     # Run on simulator/device/Chrome
```

## Mini Exercise
Open `lib/main.dart`, change the `Text` widget to `"Hello Flutter!"`, and press `r` in the terminal for Hot Reload.
