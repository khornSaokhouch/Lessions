# Beginner 03: Images, Icons & Buttons

## In Simple Words
Apps feel alive when users can see crisp **icons**, load **images**, and tap interactive **buttons**. Flutter comes with thousands of built-in Material Design icons (`Icons.*`), supports both internet images and local image files, and provides ready-to-use button widgets like `ElevatedButton`, `OutlinedButton`, and `TextButton`.

---

## 1. Using Built-in Icons & `IconButton`
Flutter includes Material Icons out of the box—no extra packages needed.

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.center,
  children: [
    // Static display icon
    const Icon(Icons.favorite, color: Colors.red, size: 32),
    const SizedBox(width: 16),

    // Tappable icon button with a tooltip
    IconButton(
      icon: const Icon(Icons.share),
      tooltip: 'Share this item',
      onPressed: () {
        print('Share button tapped!');
      },
    ),
  ],
)
```

---

## 2. Displaying Network & Local Asset Images
You can load images from a URL with `Image.network`, or bundle local images in your project using `pubspec.yaml` and `Image.asset`.

```dart
// Option A: Load an image from the internet
ClipRRect(
  borderRadius: BorderRadius.circular(12),
  child: Image.network(
    'https://picsum.photos/300/200',
    width: 300,
    height: 200,
    fit: BoxFit.cover, // Fills the box cleanly without stretching
  ),
)

// Option B: Load a local image (after declaring 'assets/images/' in pubspec.yaml)
// Image.asset('assets/images/logo.png', width: 120)
```

To use `Image.asset`, register the folder in `pubspec.yaml` (watch the 2-space indentation!):
```yaml
flutter:
  assets:
    - assets/images/
```

---

## 3. Button Types & Click Handlers
Every button takes an `onPressed` callback. If you pass `null` to `onPressed`, the button automatically appears disabled (greyed out).

```dart
Column(
  children: [
    // Primary action button (filled background)
    ElevatedButton(
      onPressed: () => print('Saved!'),
      child: const Text('Save Changes'),
    ),

    // Secondary action button (border outline)
    OutlinedButton.icon(
      onPressed: () => print('Cancelled'),
      icon: const Icon(Icons.close),
      label: const Text('Cancel'),
    ),

    // Low-emphasis text link button
    TextButton(
      onPressed: () => print('Forgot password tapped'),
      child: const Text('Forgot Password?'),
    ),
  ],
)
```

---

## Quick Reference: Media & Interactive Widgets

| Widget | Best Used For |
| :--- | :--- |
| `Icon(Icons.star)` | Displaying vector Material icons |
| `IconButton` | Tappable icon-only actions (e.g., in an `AppBar`) |
| `Image.network(url)` | Loading images from the web |
| `Image.asset(path)` | Loading bundled local images from `assets/` |
| `ElevatedButton` | Main call-to-action button (Submit, Save, Buy) |
| `OutlinedButton` | Secondary action (Cancel, Filter) |
| `TextButton` | Subtle inline action (Skip, Learn More) |

---

## Common Mistakes & Tips

> **Tip:** In `pubspec.yaml`, YAML indentation is **strict** (2 spaces). If `assets:` is indented incorrectly, `Image.asset` will throw an `"Unable to load asset"` error. Always run `flutter pub get` after editing `pubspec.yaml`.

> **Tip:** Use `fit: BoxFit.cover` on `Image.network` and `Image.asset` when setting fixed `width` and `height`—otherwise the image may look squished or leave empty gaps.

> **Tip:** For `Image.network`, add `errorBuilder` in production apps so your UI shows a friendly fallback icon instead of crashing if the user is offline.

---

## Mini Exercise
1. Create a `Card` or `Container` that displays a product preview.
2. Add a rounded `Image.network('https://picsum.photos/250/150')` using `ClipRRect` and `BoxFit.cover`.
3. Below the image, add a `Row` with a product title `Text` and a red `Icon(Icons.star, color: Colors.amber)`.
4. Add an `ElevatedButton.icon` labeled `'Add to Cart'` that prints `'Added to cart!'` to the debug console when tapped.
