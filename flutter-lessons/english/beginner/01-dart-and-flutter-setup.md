# Beginner 01: Dart Basics & Flutter Setup

## In Simple Words
**Flutter** is Google's UI toolkit that lets you build apps for **iOS, Android, Web, and Desktop** from a single codebase. Instead of writing separate apps in Swift and Kotlin, you write everything in **Dart**—a clean, modern programming language that is easy to learn if you have ever seen JavaScript, Java, or Python.

One of Flutter's best features is **Hot Reload**: when you edit your code and save, you see the changes on your screen in less than a second without losing your app's current state.

---

## 1. Dart Quick-Start: Variables, Lists & Functions
Every Flutter app starts in `main()`. Here are the essential Dart building blocks you will use every day.

```dart
void main() {
  // 'final' cannot be reassigned after it is set once
  final String appName = 'My First App';

  // Regular variables can change value
  int counter = 0;
  counter += 1;

  // Type-safe lists and maps
  List<String> fruits = ['Apple', 'Banana', 'Mango'];
  Map<String, int> prices = {'Apple': 2, 'Banana': 1};

  // String interpolation using $variable or ${expression}
  print('Welcome to $appName! Count: $counter');
  print('First fruit: ${fruits[0]} (\$${prices['Apple']})');
}
```

---

## 2. Creating & Running Your First Flutter Project
Use the Flutter CLI in your terminal to verify your setup, scaffold a project, and launch it.

```bash
# Step 1: Check that Flutter, Android/iOS tools, and Chrome are ready
flutter doctor

# Step 2: Create a new Flutter project (use lowercase_with_underscores)
flutter create my_first_app

# Step 3: Move into the project folder
cd my_first_app

# Step 4: Run the app on a connected simulator, phone, or Chrome
flutter run
```

---

## 3. A Minimal `lib/main.dart` App
In Flutter, **everything is a widget**. `MaterialApp` provides Google's Material Design styling, and `Scaffold` gives you a standard screen structure with an `AppBar` and `body`.

```dart
import 'package:flutter/material.dart';

void main() {
  // runApp() inflates the root widget and draws it on screen
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false, // Hides the red "DEBUG" ribbon
      home: Scaffold(
        appBar: AppBar(title: const Text('Hello Flutter')),
        body: const Center(
          child: Text(
            'Welcome to Flutter!',
            style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
          ),
        ),
      ),
    );
  }
}
```

---

## Quick Reference: Essential Dart & Flutter CLI

| Term / Command | Meaning |
| :--- | :--- |
| `final` vs `const` | `final` is set once at runtime; `const` is fixed at compile time |
| `flutter doctor` | Checks if Flutter SDK and platform tools are installed properly |
| `flutter create <name>` | Generates a new Flutter project folder |
| `flutter run` | Builds and launches the app on a device or emulator |
| `r` (in terminal) | **Hot Reload** — updates UI instantly while keeping app state |
| `R` (in terminal) | **Hot Restart** — restarts the app from `main()` |
| `StatelessWidget` | A widget whose UI depends only on its inputs (never changes on its own) |

---

## Common Mistakes & Tips

> **Tip:** Always name your Flutter project with **lowercase letters and underscores** (e.g., `todo_app`, not `TodoApp` or `todo-app`). Dart package names reject uppercase letters and hyphens.

> **Tip:** Use `const` before widgets that never change (like `const Text('Hello')`). It improves performance and removes blue squiggly linter warnings in VS Code.

> **Tip:** If Hot Reload (`r`) doesn't pick up a change (such as editing `main()` or adding new packages), press `R` for a full Hot Restart, or stop and re-run `flutter run`.

---

## Mini Exercise
1. Run `flutter doctor` in your terminal to confirm your environment is ready.
2. Create a new project: `flutter create hello_flutter` and open `lib/main.dart`.
3. Replace the generated code with the minimal `MyApp` example above.
4. Run `flutter run` (choose Chrome or a mobile simulator).
5. Change `'Welcome to Flutter!'` to your own name, save the file (or press `r` in the terminal), and watch Hot Reload update the screen immediately.
