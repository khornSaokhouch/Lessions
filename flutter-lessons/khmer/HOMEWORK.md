# លំហាត់ Flutter (១០ លំហាត់)

អនុវត្តអ្វីដែលអ្នកបានរៀនពីមេរៀនទាំង ១០។ សូមសាកល្បងធ្វើដោយខ្លួនឯងជាមុន មុននឹងមើលចម្លើយនៅ [ANSWERS.md](./ANSWERS.md)។

---

## កម្រិតដំបូង (៤ លំហាត់)

### លំហាត់ទី ១ (មេរៀនទី ០១ — មូលដ្ឋាន Dart និងការដំឡើង Flutter)
**ភារកិច្ច៖** សរសេរកម្មវិធី Dart មួយដើម្បីគ្រប់គ្រងបញ្ជីទំនិញ និងគណនាតម្លៃសរុប។

**តម្រូវការ៖**
1. ក្នុង `main()` បង្កើត `final List<String> cart = ['Coffee', 'Sandwich', 'Juice']`។
2. បង្កើត `Map<String, double> prices` កំណត់តម្លៃ (`Coffee: 2.5`, `Sandwich: 4.0`, `Juice: 1.5`)។
3. សរសេរ Function `double calculateTotal(List<String> items, Map<String, double> prices)` ដើម្បីបូកសរុបតម្លៃ។
4. បោះពុម្ពទំនិញនីមួយៗជាមួយតម្លៃ និងតម្លៃសរុបជាទម្រង់ ២ ខ្ទង់ក្រោយក្បៀស។

**លទ្ធផលរំពឹងទុក៖**
```text
Coffee: $2.50
Sandwich: $4.00
Juice: $1.50
Total: $8.00
```

---

### លំហាត់ទី ២ (មេរៀនទី ០២ — Widgets និង Layouts)
**ភារកិច្ច៖** បង្កើត `ProfileCard` `StatelessWidget` ដោយប្រើ `Container`, `Column`, `Row`, `SizedBox` និង `Text`។

**តម្រូវការ៖**
1. បង្កើត Widget `ProfileCard` នៅក្នុង `Scaffold`។
2. ប្រើ `Container` ដែលមាន `padding: EdgeInsets.all(16)`, ផ្ទៃខាងក្រោយពណ៌ខៀវខ្ចី (`Colors.blue.shade50`) និងជ្រុងមូល (`BorderRadius.circular(12)`)។
3. ក្នុង `Column` (`crossAxisAlignment: CrossAxisAlignment.start`) បង្ហាញឈ្មោះ `"Sokha Dara"` (អក្សរដិត ទំហំ `20`) និងតួនាទី `"Flutter Developer"` (ពណ៌ប្រផេះ)។
4. ក្រោយ `SizedBox(height: 12)` បន្ថែម `Row` (`mainAxisAlignment: MainAxisAlignment.spaceBetween`) បង្ហាញ `"Posts: 24"` និង `"Followers: 1.2K"`។

**លទ្ធផលរំពឹងទុក៖**
- កាតជ្រុងមូលបង្ហាញឈ្មោះ តួនាទី និងស្ថិតិពីរទន្ទឹមគ្នាដោយគ្មាន Overflow។

---

### លំហាត់ទី ៣ (មេរៀនទី ០៣ — រូបភាព Icons និង Buttons)
**ភារកិច្ច៖** បង្កើត `ProductCard` Widget ដែលផ្សំរូបភាពពីអ៊ីនធឺណិត ប៊ូតុង Icon និង ElevatedButton។

**តម្រូវការ៖**
1. បង្ហាញរូបភាពជ្រុងមូល (`ClipRRect` ជាមួយ `BorderRadius.circular(12)` និង `Image.network`) កម្ពស់ `160` និង `BoxFit.cover`។
2. បង្ហាញ `Row` ដែលមានចំណងជើង `"Wireless Headphones"` និង `IconButton` ពណ៌ក្រហមប្រើ `Icons.favorite_border`។
3. បន្ថែម `ElevatedButton.icon` ជាមួយ `Icons.shopping_cart` និងអក្សរ `"Add to Cart"` ដែលបោះពុម្ព `"Added to cart!"` ពេលចុច។

**លទ្ធផលរំពឹងទុក៖**
- កាតបង្ហាញរូបភាពជ្រុងមូល ចំណងជើងជាមួយរូបបេះដូង និងប៊ូតុង "Add to Cart" ដែលដំណើរការពេលចុច។

---

### លំហាត់ទី ៤ (មេរៀនទី ០៤ — ListView និងការ Scroll)
**ភារកិច្ច៖** បង្កើតទំព័រ `ContactListPage` ដែលអាច Scroll បានដោយប្រើ `ListView.builder`។

**តម្រូវការ៖**
1. បង្កើតបញ្ជីឈ្មោះទំនាក់ទំនងចំនួន ១៥ (`"Contact 1"` ដល់ `"Contact 15"`)។
2. ប្រើ `ListView.builder` ជាមួយ `itemCount: contacts.length`។
3. ត្រឡប់ `ListTile` សម្រាប់ធាតុនីមួយៗ៖
   - `leading`: `CircleAvatar` បង្ហាញលេខរៀង។
   - `title`: ឈ្មោះទំនាក់ទំនង។
   - `subtitle`: `"Tap to call"`។
   - `trailing`: `Icon(Icons.phone, color: Colors.green)`។

**លទ្ធផលរំពឹងទុក៖**
- បញ្ជីទំនាក់ទំនង ១៥ ដែល Scroll រលូន និងគ្មានកំហុស Overflow។

---

## កម្រិតមធ្យម (៣ លំហាត់)

### លំហាត់ទី ៥ (មេរៀនទី ០១ — StatefulWidget និង Navigation)
**ភារកិច្ច៖** បង្កើត `CounterPage` (`StatefulWidget`) ដែលផ្លាស់ប្តូរលេខដោយ `setState()` និងបញ្ជូនតម្លៃទៅអេក្រង់ទី ២។

**តម្រូវការ៖**
1. `CounterPage` រក្សា `int _count = 0` និងមានប៊ូតុង `"+"` (`_increment`) និង `"Reset"` (`_reset`)។
2. បន្ថែមប៊ូតុង `"View Summary"` ដែលបើកទៅ `SummaryPage(count: _count)` តាមរយៈ `Navigator.push`។
3. `SummaryPage` បង្ហាញ `"Final Count: $count"` និងប៊ូតុង `"Go Back"` ហៅ `Navigator.pop(context)`។

**លទ្ធផលរំពឹងទុក៖**
- ចុច `"+"` បង្កើនលេខលើអេក្រង់ ចុច `"View Summary"` បើកអេក្រង់ទី ២ បង្ហាញលេខដដែល និង `"Go Back"` ត្រឡប់មកវិញ។

---

### លំហាត់ទី ៦ (មេរៀនទី ០២ — Forms, ការផ្ទៀងផ្ទាត់ និង HTTP APIs)
**ភារកិច្ច៖** បង្កើត Login Form ដែលមានការផ្ទៀងផ្ទាត់ និង Function `async` សម្រាប់ទាញ JSON ពី API។

**តម្រូវការ៖**
1. បង្កើត `LoginFormPage` ប្រើ `Form` ជាមួយ `GlobalKey<FormState>()`, ប្រអប់អ៊ីមែល `TextFormField` (ត្រូវមាន `'@'`) និងប្រអប់ពាក្យសម្ងាត់ (`obscureText: true`, យ៉ាងតិច ៦ តួអក្សរ)។
2. ពេលទិន្នន័យត្រឹមត្រូវ បោះពុម្ព `"Logging in..."`។
3. សរសេរ Function `Future<List<dynamic>> fetchPosts()` ដោយប្រើ `package:http/http.dart` ទៅកាន់ `https://jsonplaceholder.typicode.com/posts?_limit=5` បោះ `Exception` បើ `statusCode != 200` និងត្រឡប់ `jsonDecode(response.body)`។

**លទ្ធផលរំពឹងទុក៖**
- ទិន្នន័យខុសបង្ហាញសារកំហុសក្រោមប្រអប់; ទិន្នន័យត្រូវបោះពុម្ព `"Logging in..."`។
- `fetchPosts()` ត្រឡប់បញ្ជីទិន្នន័យ ៥ ធាតុពេល status គឺ `200`។

---

### លំហាត់ទី ៧ (មេរៀនទី ០៣ — ការរក្សាទុកទិន្នន័យដោយ SharedPreferences)
**ភារកិច្ច៖** រក្សាទុកចំនួនដងបើកកម្មវិធី និងការកំណត់ Dark Mode ក្នុងម៉ាស៊ីនដោយប្រើ `shared_preferences`។

**តម្រូវការ៖**
1. បង្កើត Class `StorageService` ដែលមាន៖
   - `Future<int> incrementLaunchCount()`: អាន `'launch_count'` (លំនាំដើម `0`) បូក `1` រក្សាទុកដោយ `setInt` និងត្រឡប់តម្លៃថ្មី។
   - `Future<void> saveDarkMode(bool value)` និង `Future<bool> loadDarkMode()` (លំនាំដើម `false`) ប្រើ key `'is_dark_mode'`។

**លទ្ធផលរំពឹងទុក៖**
- រាល់ពេលហៅ `incrementLaunchCount()` បន្ទាប់ពីបិទបើកកម្មវិធី លេខកើនឡើង (`1`, `2`, `3`, ...)។
- `loadDarkMode()` ត្រឡប់តម្លៃ boolean ចុងក្រោយដែលបានរក្សាទុក។

---

## កម្រិតខ្ពស់ (៣ លំហាត់)

### លំហាត់ទី ៨ (មេរៀនទី ០១ — ការគ្រប់គ្រង State ដោយ Provider)
**ភារកិច្ច៖** គ្រប់គ្រងកន្ត្រកទំនិញទូទាំងកម្មវិធីដោយប្រើ `ChangeNotifier` និង `Provider`។

**តម្រូវការ៖**
1. បង្កើត `CartProvider extends ChangeNotifier` ដែលមានបញ្ជី `_items`, getter `items` (unmodifiable), `int get count`, `addItem(String item)`, `removeItem(String item)` និង `clearCart()` (ហៅ `notifyListeners()`)។
2. រុំ `MaterialApp` ក្នុង `ChangeNotifierProvider(create: (_) => CartProvider(), ...)`។
3. បង្កើត `CartScreen` ដែលប្រើ `context.watch<CartProvider>()` បង្ហាញចំនួនក្នុង `AppBar` រាយធាតុក្នុង `ListView.builder` ជាមួយប៊ូតុងលុប (`context.read<CartProvider>().removeItem(...)`) និង `FloatingActionButton` ដើម្បីបន្ថែម `"Item #..."`។

**លទ្ធផលរំពឹងទុក៖**
- ការបន្ថែម ឬលុបទំនិញធ្វើឱ្យទាំងចំនួនលើ `AppBar` និងបញ្ជី Update ភ្លាមៗដោយមិនបាច់ប្រើ `setState()`។

---

### លំហាត់ទី ៩ (មេរៀនទី ០២ — គម្រោងបញ្ចប់៖ កម្មវិធី Todo ពេញលេញ)
**ភារកិច្ច៖** បង្កើតកម្មវិធី Todo ដែលរក្សាទុកទិន្នន័យជាប់លាប់ដោយផ្សំ `Todo` model, `CheckboxListTile` និង `SharedPreferences`។

**តម្រូវការ៖**
1. បង្កើត Class `Todo` (`id`, `title`, `isDone`, `toJson()`, និង `factory Todo.fromJson(...)`)។
2. ក្នុង `TodoPage` (`StatefulWidget`) ទាញទិន្នន័យពី `SharedPreferences` (`jsonDecode`) ក្នុង `initState()`។
3. អនុញ្ញាតឱ្យបន្ថែមកិច្ចការតាម `TextField` + ប៊ូតុង `"Add"` គូសធីកដោយ `CheckboxListTile` និងលុបដោយ `IconButton(Icons.delete)`។
4. រក្សាទុកបញ្ជីថ្មី (`jsonEncode`) រាល់ពេលបន្ថែម គូសធីក ឬលុប។

**លទ្ធផលរំពឹងទុក៖**
- អាចបន្ថែម គូសធីក និងលុបកិច្ចការបាន ហើយទិន្នន័យនៅតែរក្សាទុកទោះបីបើកកម្មវិធីឡើងវិញក៏ដោយ។

---

### លំហាត់ទី ១០ (មេរៀនទី ០៣ — Theme, Dark Mode និងការ Build សម្រាប់ Release)
**ភារកិច្ច៖** កំណត់ Material 3 Light/Dark themes ជាមួយប៊ូតុងប្តូរ និងសរសេរពាក្យបញ្ជា Build Release។

**តម្រូវការ៖**
1. កំណត់ `MaterialApp` ជាមួយ `useMaterial3: true` និង `ColorScheme.fromSeed(seedColor: Colors.teal)` សម្រាប់ទាំង `theme` (`Brightness.light`) និង `darkTheme` (`Brightness.dark`)។
2. គ្រប់គ្រង `themeMode` ដោយ boolean `_isDark` ដែលប្តូរតាម `SwitchListTile` ដាក់ឈ្មោះ `"Dark Mode"`។
3. សរសេរពាក្យបញ្ជា Flutter CLI ត្រឹមត្រូវដើម្បី Build៖
   - Release Android APK
   - Release Android App Bundle (`.aab`)
   - Release Web build

**លទ្ធផលរំពឹងទុក៖**
- ការបើក/បិទ Switch ប្តូរ Theme កម្មវិធីទាំងមូលរវាង Light និង Dark។
- ពាក្យបញ្ជា Build ទាំង ៣ ត្រឹមត្រូវពេញលេញ។
