# កម្រិតដំបូង ០៤: Dictionaries និង Sets

## ពន្យល់ឱ្យងាយយល់
- **Dictionary (`dict`)** រក្សាទុកទិន្នន័យជាគូ **key → value** ដូចជាវចនានុក្រម (ពាក្យ → អត្ថន័យ) ឬ JSON object។ ជំនួសឱ្យការរកតាមលេខរៀង (`0, 1, 2`) អ្នករកតាមឈ្មោះ key ដូចជា `"email"` ឬ `"price"`។
- **Set (`set`)** គឺជាបណ្តុំទិន្នន័យដែលគ្មានលំដាប់ និងផ្ទុកតែតម្លៃ **មិនស្ទួនគ្នា (unique)** ប៉ុណ្ណោះ។ បើអ្នកបញ្ចូលតម្លៃដូចគ្នា វានឹងលុបអាស្ទួនចោលដោយស្វ័យប្រវត្តិ!

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: ការបង្កើត និងកែប្រែ Dictionary
```python
user = {
    "name": "Sokha",
    "role": "developer",
    "level": 1
}

# ទាញយកតម្លៃដោយសុវត្ថិភាពតាម .get() (មិនងាយ error បើបាត់ key)
print(user["name"])
print(user.get("city", "Phnom Penh"))

# បន្ថែម ឬកែប្រែ key
user["level"] = 2
user["active"] = True

# រត់កាត់ keys និង values ទាំងអស់
for key, value in user.items():
    print(f"{key}: {value}")
```

### ឧទាហរណ៍ទី ២: លុបទិន្នន័យស្ទួនដោយប្រើ Set
```python
raw_tags = ["python", "docker", "python", "api", "docker"]

# បំប្លែង list -> set ដើម្បីរក្សាទុកតែតម្លៃមិនស្ទួន
unique_tags = set(raw_tags)
print("Unique tags:", unique_tags)

# ពិនិត្យមើលថាតើមានធាតុក្នុង set ឬអត់ (លឿនបំផុត!)
if "python" in unique_tags:
    print("មាន Python tag!")
```

### ឧទាហរណ៍ទី ៣: ប្រមាណវិធីលើ Set (Intersection & Union)
```python
team_a = {"Python", "Docker", "SQL"}
team_b = {"JavaScript", "Docker", "React"}

# ជំនាញដែលក្រុមទាំងពីរមានដូចគ្នា (intersection)
print("ជំនាញរួម:", team_a & team_b)

# ជំនាញទាំងអស់បញ្ចូលគ្នា (union)
print("ជំនាញសរុប:", team_a | team_b)
```

## តារាងប្រៀបធៀប List, Dictionary និង Set

| រចនាសម្ព័ន្ធ | រូបមន្ត | មានលំដាប់? | អាចស្ទួន? | សមស្របសម្រាប់ |
| :--- | :--- | :--- | :--- | :--- |
| **List** | `["a", "b"]` | បាទ/ចាស | បាទ/ចាស | បញ្ជីទិន្នន័យតាមលំដាប់ |
| **Dictionary** | `{"a": 1, "b": 2}` | បាទ/ចាស (3.7+) | Keys: ទេ | ទិន្នន័យ key-value, JSON |
| **Set** | `{"a", "b"}` | ទេ | ទេ | តម្លៃមិនស្ទួន និងការស្វែងរកលឿន |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** `{}` បង្កើត **dictionary ទទេ** មិនមែន set ទទេទេ! ដើម្បីបង្កើត set ទទេ ត្រូវសរសេរ `set()` ជានិច្ច។

> **Tip:** ការហៅ `user["missing_key"]` នឹងធ្វើឱ្យកម្មវិធីគាំងដោយ `KeyError` បើគ្មាន key នោះ។ គួរប្រើ `user.get("missing_key", "default")` ជំនួស។

## លំហាត់អនុវត្ត
1. បង្កើត `inventory.py`។
2. បង្កើត dictionary `stock = {"apples": 10, "bananas": 5}` កែប្រែ `"apples"` ទៅ `15` រួចបន្ថែម `"oranges": 8`។
3. បង្កើត list `orders = ["apples", "bananas", "apples", "oranges", "bananas"]` ហើយប្រើ `set(orders)` ដើម្បីបោះពុម្ពមុខទំនិញដែលមិនស្ទួន។
4. រត់ loop កាត់ `stock.items()` ដើម្បីបោះពុម្ពឈ្មោះទំនិញ និងចំនួននីមួយៗ។
