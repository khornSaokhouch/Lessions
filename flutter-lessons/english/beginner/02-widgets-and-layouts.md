# Beginner 02: Widgets & Layouts (Row, Column, Container)

## In Simple Words
Building a Flutter screen is just like stacking LEGO bricks. You combine small **widgets** (like `Text`, `Padding`, and `Container`) inside layout widgets (`Column` for vertical stacking, `Row` for horizontal side-by-side layout) to build any interface you can imagine.

Think of **`Column`** as a vertical shelf (top to bottom) and **`Row`** as a horizontal shelf (left to right).

---

## 1. Styling a Box with `Container` & `Padding`
`Container` is your all-purpose box for adding padding, background color, rounded corners, borders, and shadows.

```dart
Container(
  margin: const EdgeInsets.all(16),           // Space OUTSIDE the box
  padding: const EdgeInsets.symmetric(        // Space INSIDE the box
    horizontal: 20,
    vertical: 14,
  ),
  decoration: BoxDecoration(
    color: Colors.blue.shade50,
    borderRadius: BorderRadius.circular(12),
    border: Border.all(color: Colors.blue, width: 1.5),
  ),
  child: const Text(
    'Styled Container Card',
    style: TextStyle(fontSize: 16, fontWeight: FontWeight.w600),
  ),
)
```

---

## 2. Stacking Vertically (`Column`) & Horizontally (`Row`)
Use `mainAxisAlignment` to align items along the widget's main direction (vertical for `Column`, horizontal for `Row`), and `crossAxisAlignment` for the perpendicular direction.

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,      // Vertical center
  crossAxisAlignment: CrossAxisAlignment.start,   // Align children to left
  children: [
    const Text('Profile Summary', style: TextStyle(fontSize: 20)),
    const SizedBox(height: 12),                   // Vertical gap
    Row(
      mainAxisAlignment: MainAxisAlignment.spaceBetween,
      children: const [
        Text('Followers: 120'),
        Text('Following: 45'),
      ],
    ),
  ],
)
```

---

## 3. Sharing Space with `Expanded`
Inside a `Row` or `Column`, if a child is too wide (like a long `Text`), it causes a yellow-and-black **"RenderFlex overflow"** error. Wrapping it in `Expanded` tells it to take only the available remaining space.

```dart
Row(
  children: [
    const Icon(Icons.info, color: Colors.blue),
    const SizedBox(width: 8),
    Expanded(
      // Takes remaining horizontal space and wraps text cleanly
      child: Text(
        'This is a very long description that will wrap onto the next line instead of overflowing!',
      ),
    ),
  ],
)
```

---

## Quick Reference: Layout Widgets & Alignment

| Widget / Property | Purpose |
| :--- | :--- |
| `Column` | Arranges children vertically (top → bottom) |
| `Row` | Arranges children horizontally (left → right) |
| `Container` | Box with `padding`, `margin`, `color`, `decoration` |
| `SizedBox(height: 12)` | Adds fixed empty space between widgets |
| `Center` | Centers a single child horizontally and vertically |
| `Expanded` | Stretches a child to fill remaining space in `Row`/`Column` |
| `MainAxisAlignment` | Controls spacing along the main axis (`start`, `center`, `spaceBetween`) |

---

## Common Mistakes & Tips

> **Tip:** Never use an empty `Container()` just for spacing—use `const SizedBox(height: 16)` or `const SizedBox(width: 16)` instead. It is lighter and clearer to read.

> **Tip:** If you see yellow-and-black striped **"OVERFLOWED BY XX PIXELS"** bars on screen, wrap the overflowing child in `Expanded` (inside a `Row`/`Column`) or wrap the `Column` in a `SingleChildScrollView`.

> **Tip:** In `Container`, you cannot set both `color:` and `decoration:` at the same time—Flutter will throw an error. Put `color:` inside `BoxDecoration(color: ...)` when using `decoration`.

---

## Mini Exercise
1. Create a profile card using a `Container` with `padding: EdgeInsets.all(16)`, rounded corners (`BorderRadius.circular(12)`), and a light grey background (`Colors.grey.shade100`).
2. Inside the `Container`, place a `Column` with `crossAxisAlignment: CrossAxisAlignment.start`.
3. Add your name in bold (`fontSize: 20`), a `SizedBox(height: 8)`, and a `Row` containing two `Text` items (`"Role: Developer"` and `"Level: Beginner"`) spaced apart with `MainAxisAlignment.spaceBetween`.
4. Preview it with Hot Reload and verify there are no overflow warnings.
