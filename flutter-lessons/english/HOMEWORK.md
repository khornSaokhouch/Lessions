# Flutter Homework (10 Problems)

Practice what you learned across all 10 lessons. Try solving each problem on your own before checking [ANSWERS.md](./ANSWERS.md).

---

## Beginner (4 Problems)

### Problem 1 (Lesson 01 — Dart Basics & Flutter Setup)
**Task:** Write a standalone Dart program to manage a small shopping list and calculate its total price.

**Requirements:**
1. In `main()`, declare a `final List<String> cart = ['Coffee', 'Sandwich', 'Juice']`.
2. Declare a `Map<String, double> prices` mapping each item to a price (`Coffee: 2.5`, `Sandwich: 4.0`, `Juice: 1.5`).
3. Write a function `double calculateTotal(List<String> items, Map<String, double> prices)` that sums the prices.
4. Print each item with its price and print the final total formatted to 2 decimal places.

**Expected Output:**
```text
Coffee: $2.50
Sandwich: $4.00
Juice: $1.50
Total: $8.00
```

---

### Problem 2 (Lesson 02 — Widgets & Layouts)
**Task:** Build a `ProfileCard` `StatelessWidget` using `Container`, `Column`, `Row`, `SizedBox`, and `Text`.

**Requirements:**
1. Create a `ProfileCard` widget inside a `Scaffold`.
2. Use a `Container` with `padding: EdgeInsets.all(16)`, light blue background (`Colors.blue.shade50`), and rounded corners (`BorderRadius.circular(12)`).
3. Inside a `Column` (`crossAxisAlignment: CrossAxisAlignment.start`), display the name `"Sokha Dara"` (bold, size `20`) and role `"Flutter Developer"` (grey).
4. Below a `SizedBox(height: 12)`, add a `Row` with `mainAxisAlignment: MainAxisAlignment.spaceBetween` showing `"Posts: 24"` and `"Followers: 1.2K"`.

**Expected Output:**
- A rounded card displaying the user's name, role, and two side-by-side stats without overflow.

---

### Problem 3 (Lesson 03 — Images, Icons & Buttons)
**Task:** Build a `ProductCard` widget combining a network image, an icon button, and an elevated button.

**Requirements:**
1. Display a rounded network image (`ClipRRect` with `BorderRadius.circular(12)` and `Image.network`) of height `160` and `BoxFit.cover`.
2. Show a `Row` with the product title `"Wireless Headphones"` and a red `IconButton` using `Icons.favorite_border`.
3. Add an `ElevatedButton.icon` with `Icons.shopping_cart` and label `"Add to Cart"` that prints `"Added to cart!"` when pressed.

**Expected Output:**
- A card showing the rounded product image, title with a heart icon button, and a clickable "Add to Cart" button that logs to the console.

---

### Problem 4 (Lesson 04 — ListView & Scrolling)
**Task:** Build a scrollable `ContactListPage` using `ListView.builder`.

**Requirements:**
1. Generate a list of 15 contacts (`"Contact 1"` through `"Contact 15"`).
2. Use `ListView.builder` with `itemCount: contacts.length`.
3. Return a `ListTile` for each contact with:
   - `leading`: `CircleAvatar` displaying the contact number.
   - `title`: the contact name.
   - `subtitle`: `"Tap to call"`.
   - `trailing`: `Icon(Icons.phone, color: Colors.green)`.

**Expected Output:**
- A smooth, scrollable list of 15 contacts with avatars and green phone icons, with zero overflow errors.

---

## Intermediate (3 Problems)

### Problem 5 (Lesson 01 — StatefulWidget & Navigation)
**Task:** Build a `CounterPage` (`StatefulWidget`) that updates a count with `setState()` and passes it to a second screen.

**Requirements:**
1. `CounterPage` holds `int _count = 0` and has `"+"` (`_increment`) and `"Reset"` (`_reset`) buttons.
2. Add an `"View Summary"` button that navigates to `SummaryPage(count: _count)` using `Navigator.push`.
3. `SummaryPage` displays `"Final Count: $count"` and a `"Go Back"` button calling `Navigator.pop(context)`.

**Expected Output:**
- Tapping `"+"` updates the counter on screen; tapping `"View Summary"` opens the second screen showing the exact count, and `"Go Back"` returns to `CounterPage`.

---

### Problem 6 (Lesson 02 — Forms, Validation & HTTP APIs)
**Task:** Create a validated login form and a helper function that fetches JSON posts from an API.

**Requirements:**
1. Build a `LoginFormPage` using `Form` with `GlobalKey<FormState>()`, an email `TextFormField` (must contain `'@'`), and a password `TextFormField` (`obscureText: true`, minimum 6 characters).
2. On valid submit, print `"Logging in..."`.
3. Write an `async` function `Future<List<dynamic>> fetchPosts()` using `package:http/http.dart` to `GET` `https://jsonplaceholder.typicode.com/posts?_limit=5`, throwing an `Exception` if `statusCode != 200`, and returning `jsonDecode(response.body)`.

**Expected Output:**
- Invalid inputs show red error messages below the fields; valid submission prints `"Logging in..."`.
- `fetchPosts()` returns a list of 5 decoded post maps when status is `200`.

---

### Problem 7 (Lesson 03 — Local Storage with SharedPreferences)
**Task:** Persist a launch counter and a dark-mode preference locally using `shared_preferences`.

**Requirements:**
1. Create a `StorageService` class with:
   - `Future<int> incrementLaunchCount()`: reads `'launch_count'` (default `0`), adds `1`, saves it with `setInt`, and returns the new count.
   - `Future<void> saveDarkMode(bool value)` and `Future<bool> loadDarkMode()` (default `false`) using key `'is_dark_mode'`.

**Expected Output:**
- Every time `incrementLaunchCount()` is called across app restarts, the returned number increases (`1`, `2`, `3`, ...).
- `loadDarkMode()` returns the last saved boolean.

---

## Advanced (3 Problems)

### Problem 8 (Lesson 01 — State Management with Provider)
**Task:** Manage a shopping cart globally using `ChangeNotifier` and `Provider`.

**Requirements:**
1. Create `CartProvider extends ChangeNotifier` with a private `_items` list, an unmodifiable `items` getter, `int get count`, `addItem(String item)`, `removeItem(String item)`, and `clearCart()` (each calling `notifyListeners()`).
2. Wrap `MaterialApp` in `ChangeNotifierProvider(create: (_) => CartProvider(), ...)`.
3. Build `CartScreen` that reads `context.watch<CartProvider>()` to display the item count in the `AppBar`, lists items in a `ListView.builder` with a delete icon (`context.read<CartProvider>().removeItem(...)`), and has a `FloatingActionButton` to add `"Item #..."`.

**Expected Output:**
- Adding or removing items updates both the `AppBar` count and the list immediately without `setState()`.

---

### Problem 9 (Lesson 02 — Final Project: Complete Todo App)
**Task:** Build a persistent Todo App combining a `Todo` model, `CheckboxListTile`, and `SharedPreferences`.

**Requirements:**
1. Create a `Todo` class with `id`, `title`, `isDone`, `toJson()`, and `factory Todo.fromJson(...)`.
2. In `TodoPage` (`StatefulWidget`), load saved todos from `SharedPreferences` (`jsonDecode`) in `initState()`.
3. Allow adding a new todo via a `TextField` + `"Add"` button, toggling `isDone` via `CheckboxListTile`, and deleting via a trailing `IconButton(Icons.delete)`.
4. Save the updated list (`jsonEncode`) after every add, toggle, or delete.

**Expected Output:**
- Tasks can be added, checked/unchecked, and deleted, and they remain saved after restarting the app.

---

### Problem 10 (Lesson 03 — App Theme, Dark Mode & Building for Release)
**Task:** Configure Light/Dark Material 3 themes with a toggle switch, and write the release build commands.

**Requirements:**
1. Configure `MaterialApp` with `useMaterial3: true` and `ColorScheme.fromSeed(seedColor: Colors.teal)` for both `theme` (`Brightness.light`) and `darkTheme` (`Brightness.dark`).
2. Control `themeMode` with a boolean `_isDark` toggled by a `SwitchListTile` labeled `"Dark Mode"`.
3. Write the exact Flutter CLI commands to build:
   - A release Android APK
   - A release Android App Bundle (`.aab`)
   - A release Web build

**Expected Output:**
- Toggling the switch switches the entire app between Light and Dark themes.
- All three release build commands are accurate.
