# Intermediate 01: StatefulWidget & Navigation

## In Simple Words
So far, our screens have been static (`StatelessWidget`). When your screen needs to **remember and change data**—like a counter, a toggle switch, or a liked heart icon—you use a **`StatefulWidget`** and call **`setState()`** to tell Flutter to redraw the screen with the new value.

To move between multiple screens (like Home → Details → Back), Flutter uses **`Navigator.push`** (go forward) and **`Navigator.pop`** (go back), just like stacking and removing cards.

---

## 1. Updating UI with `StatefulWidget` & `setState()`
A `StatefulWidget` has two classes: the widget itself, and its `State` class where mutable variables live.

```dart
class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int _count = 0; // Mutable state variable

  void _increment() {
    setState(() {
      // Anything changed inside setState() triggers build() to re-run
      _count++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Counter')),
      body: Center(
        child: Text('Count: $_count', style: const TextStyle(fontSize: 28)),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _increment,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

---

## 2. Navigating Between Screens & Passing Data
Use `Navigator.push` with `MaterialPageRoute` to open a new screen, and pass data via the destination widget's constructor.

```dart
// On Screen 1: Navigate to DetailsScreen and pass a title
ElevatedButton(
  onPressed: () {
    Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => const DetailsScreen(itemTitle: 'Flutter Book'),
      ),
    );
  },
  child: const Text('Open Details'),
)

// Screen 2: Receives data and has a Back button
class DetailsScreen extends StatelessWidget {
  final String itemTitle;
  const DetailsScreen({super.key, required this.itemTitle});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(itemTitle)), // AppBar adds Back arrow automatically!
      body: Center(
        child: ElevatedButton(
          onPressed: () => Navigator.pop(context), // Return to Screen 1
          child: const Text('Go Back'),
        ),
      ),
    );
  }
}
```

---

## 3. Receiving a Result Back from `Navigator.pop`
You can `await Navigator.push(...)` to get a value back when the second screen closes.

```dart
// On Screen 1:
final result = await Navigator.push<String>(
  context,
  MaterialPageRoute(builder: (_) => const PickerScreen()),
);
if (result != null) {
  print('User picked: $result');
}

// On PickerScreen:
Navigator.pop(context, 'Blue'); // Sends 'Blue' back to Screen 1
```

---

## Quick Reference: State & Navigation

| Concept / Method | Purpose |
| :--- | :--- |
| `StatefulWidget` | Widget that holds mutable state across rebuilds |
| `setState(() { ... })` | Updates state and schedules a UI rebuild |
| `initState()` | Runs once when the widget is first inserted into the tree |
| `dispose()` | Runs when widget is removed (clean up controllers here) |
| `Navigator.push(context, route)` | Pushes a new screen onto the navigation stack |
| `Navigator.pop(context, [result])` | Closes the current screen and optionally returns data |

---

## Common Mistakes & Tips

> **Tip:** Never call `setState()` directly inside `build()`—that creates an infinite rebuild loop and freezes your app! Only call `setState()` inside event callbacks (like `onPressed`) or async completions.

> **Tip:** If you `await` something (like `Navigator.push` or an API call) inside a `StatefulWidget`, check `if (!mounted) return;` before calling `setState()` afterward, in case the user already left the screen.

> **Tip:** Keep `setState()` blocks small—update the variables inside `setState()`, and avoid doing heavy work or `await` calls inside `setState(() { ... })`.

---

## Mini Exercise
1. Create a `StatefulWidget` called `HomeScreen` with a `String _selectedColor = 'None'`.
2. Display `_selectedColor` in the center of the screen.
3. Add a button `"Choose Color"` that navigates to a second screen (`ColorPickerScreen`).
4. On `ColorPickerScreen`, add 3 buttons (`Red`, `Green`, `Blue`) that each call `Navigator.pop(context, 'Red')` (etc.).
5. Back on `HomeScreen`, `await` the result and call `setState()` to display the chosen color!
