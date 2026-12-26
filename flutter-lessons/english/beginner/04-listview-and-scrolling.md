# Beginner 04: ListView & Scrolling

## In Simple Words
A `Column` is great for 3 or 4 items, but if you put 50 items inside a `Column`, they will overflow off the bottom of the screen. For scrollable content, Flutter gives you **`ListView`**.

When you have a dynamic or long list of items (like chat messages, products, or contacts), **`ListView.builder`** is the smartest choice because it only builds the items currently visible on screen—keeping your app fast and memory-friendly.

---

## 1. Scrolling a Long Page with `SingleChildScrollView`
If you have a fixed form or article that might be taller than small phone screens, wrap your `Column` in `SingleChildScrollView`.

```dart
SingleChildScrollView(
  padding: const EdgeInsets.all(16),
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.start,
    children: const [
      Text('Terms of Service', style: TextStyle(fontSize: 22)),
      SizedBox(height: 12),
      Text('Very long content goes here...'),
    ],
  ),
)
```

---

## 2. Dynamic Lists with `ListView.builder` & `ListTile`
`ListView.builder` loops over a `List` of data using `itemCount` and `itemBuilder`. `ListTile` is a convenient built-in widget for standard list rows (leading icon, title, subtitle, trailing icon).

```dart
class FruitListScreen extends StatelessWidget {
  FruitListScreen({super.key});

  final List<String> fruits = ['Apple', 'Banana', 'Mango', 'Orange', 'Papaya'];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Fruits')),
      body: ListView.builder(
        itemCount: fruits.length,
        itemBuilder: (context, index) {
          final fruit = fruits[index];
          return ListTile(
            leading: CircleAvatar(child: Text(fruit[0])),
            title: Text(fruit),
            subtitle: Text('Item #${index + 1}'),
            trailing: const Icon(Icons.chevron_right),
            onTap: () => print('Tapped $fruit'),
          );
        },
      ),
    );
  }
}
```

---

## 3. Adding Dividers with `ListView.separated`
Want a clean horizontal line between every row? Use `ListView.separated` instead of manually adding `Divider()` inside your item widget.

```dart
ListView.separated(
  itemCount: 20,
  separatorBuilder: (context, index) => const Divider(height: 1),
  itemBuilder: (context, index) {
    return ListTile(
      title: Text('Notification ${index + 1}'),
      subtitle: const Text('Tap to mark as read'),
    );
  },
)
```

---

## Quick Reference: Scrolling Widgets

| Widget | When to Use |
| :--- | :--- |
| `SingleChildScrollView` | Making a single `Column` or form scrollable |
| `ListView` | Small, fixed list of different static widgets |
| `ListView.builder` | Long or dynamic lists (lazy-loaded for performance) |
| `ListView.separated` | Dynamic list with dividers/spacers between items |
| `ListTile` | Standard row layout (`leading`, `title`, `subtitle`, `trailing`) |

---

## Common Mistakes & Tips

> **Tip:** If you put a `ListView` **inside** a `Column`, Flutter will throw an `"unbounded height"` error because `ListView` tries to expand infinitely. Fix it by wrapping the `ListView` in `Expanded(child: ListView.builder(...))`!

> **Tip:** Always pass `itemCount: myList.length` to `ListView.builder`. If you omit `itemCount`, the list will scroll infinitely and crash with a `RangeError` when `index` goes past your list length.

> **Tip:** Use `ListView.builder` instead of `Column(children: items.map(...).toList())` whenever your list could grow large—`ListView.builder` recycles off-screen widgets automatically.

---

## Mini Exercise
1. Create a list of 15 contact names in a `List<String>`.
2. Display them using `ListView.separated` with `const Divider()` between rows.
3. For each row, use `ListTile` with a `CircleAvatar` showing the first letter of the name, `title` showing the name, and an `onTap` callback that prints `"Calling <name>..."` to the console.
4. Scroll up and down to verify smooth scrolling.
