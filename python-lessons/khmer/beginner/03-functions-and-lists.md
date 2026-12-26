# កម្រិតដំបូង ០៣: អនុគមន៍ (Functions) និងបញ្ជី (Lists)

## ពន្យល់ឱ្យងាយយល់
- **អនុគមន៍ (`def`)** គឺជាកម្មវិធីតូចមួយដែលមានឈ្មោះ និងអាចប្រើឡើងវិញបាន។ អ្នកផ្តល់ទិន្នន័យចូល (parameters) វាធ្វើការគណនា ហើយអាច `return` លទ្ធផលមកវិញ។
- **បញ្ជី (`[...]`)** គឺជាបណ្តុំទិន្នន័យដែលមានលំដាប់ ដូចជាបញ្ជីទិញទំនិញ។ អ្នកអាចបន្ថែម លុប និងទាញយកធាតុតាមលេខរៀង (index) ដែលចាប់ផ្តើមពី `0`។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: ការបង្កើត និងហៅប្រើ Function
```python
# បង្កើត function ដែលមាន parameter និងតម្លៃលំនាំដើម
def greet(name, greeting="សួស្តី"):
    return f"{greeting}, {name}!"

# ហៅប្រើ function ហើយរក្សាទុកលទ្ធផល
msg1 = greet("សុភា")
msg2 = greet("តារា", greeting="ស្វាគមន៍")

print(msg1)  # សួស្តី, សុភា!
print(msg2)  # ស្វាគមន៍, តារា!
```

### ឧទាហរណ៍ទី ២: ការប្រើប្រាស់ List
```python
tasks = ["រៀន Python", "ដំឡើង Docker"]

# បន្ថែមធាតុទៅខាងចុង
tasks.append("បង្កើត API")

# ទាញយកតាម index (0 = ធាតុទីមួយ, -1 = ធាតុចុងក្រោយ)
print("ការងារដំបូង:", tasks[0])
print("ការងារចុងក្រោយ:", tasks[-1])

# លុបធាតុជាក់លាក់
tasks.remove("ដំឡើង Docker")

print("ការងារនៅសល់:", tasks)
print("ចំនួនសរុប:", len(tasks))
```

### ឧទាហរណ៍ទី ៣: ផ្សំ Function, Loop និង List ចូលគ្នា
```python
def calculate_average(scores):
    if not scores:
        return 0
    total = sum(scores)
    return total / len(scores)

my_scores = [80, 92, 78, 90]
avg = calculate_average(my_scores)
print(f"ពិន្ទុមធ្យម: {avg:.1f}")
```

## តារាងសង្ខេប List Methods និង Functions

| កូដ | មុខងារ |
| :--- | :--- |
| `def my_func(x):` | បង្កើត function ឈ្មោះ `my_func` |
| `return value` | បញ្ជូនលទ្ធផលត្រឡប់ទៅអ្នកហៅ |
| `items[0]` / `items[-1]` | ធាតុទីមួយ / ធាតុចុងក្រោយក្នុង list |
| `items.append(x)` | បន្ថែម `x` ទៅខាងចុង list |
| `items.pop()` | លុប និងទាញយកធាតុចុងក្រោយ |
| `len(items)` | រាប់ចំនួនធាតុក្នុង list |
| `items[1:3]` | កាត់យកធាតុពី index `1` ដល់មុន `3` |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** `print()` គ្រាន់តែបង្ហាញអក្សរលើអេក្រង់ ចំណែក `return` បញ្ជូនតម្លៃត្រឡប់ទៅកូដវិញ ដើម្បីទុកក្នុងអថេរ ឬប្រើបន្ត។ Function ដែលគ្មាន `return` នឹងត្រឡប់ `None`។

> **Tip:** ចងចាំថា index របស់ list ចាប់ផ្តើមពី **`0`** មិនមែន `1` ទេ។ ការហៅ `items[10]` លើ list ដែលមានតែ 3 ធាតុ នឹងចេញ `IndexError`។

## លំហាត់អនុវត្ត
1. បង្កើត `shopping.py`។
2. សរសេរ function `add_item(cart, item)` ដែលបន្ថែម `item` ទៅក្នុង `cart` រួចបោះពុម្ព `f"បានបន្ថែម {item}"`។
3. បង្កើត list ទទេ `my_cart = []` បន្ថែមទំនិញ ៣ មុខដោយប្រើ function របស់អ្នក រួចបោះពុម្ព list ចុងក្រោយ និង `len()` របស់វា។
4. រត់ `python3 shopping.py` ដើម្បីសាកល្បង។
