# កម្រិតមធ្យម ០១: ឯកសារ (Files) និងការដោះស្រាយកំហុស (Exceptions)

## ពន្យល់ឱ្យងាយយល់
1. **ការគ្រប់គ្រងឯកសារ (`with open(...)`)**: អនុញ្ញាតឱ្យកម្មវិធីរក្សាទុកទិន្នន័យលើថាសរឹង (ដូចជា `.txt` ឬ `.json`) និងអានមកវិញនៅពេលក្រោយ។
2. **ការដោះស្រាយកំហុស (`try / except`)**: ក្នុងការអនុវត្តជាក់ស្តែង កំហុសតែងកើតឡើង—ដូចជាបាត់ឯកសារ អ្នកប្រើវាយអក្សរជំនួសលេខ ឬដាច់អ៊ីនធឺណិត។ `try / except` ជួយចាប់កំហុសទាំងនោះដោយសុវត្ថិភាព កុំឱ្យកម្មវិធីគាំងភ្លាមៗ។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: អាន និងសរសេរឯកសារអត្ថបទដោយសុវត្ថិភាព
តែងតែប្រើ `with open(...)` ព្រោះវាបិទឯកសារដោយស្វ័យប្រវត្តិទោះមានកំហុសក៏ដោយ។

```python
# សរសេរអត្ថបទចូលឯកសារ ("w" សរសេរជាន់លើចាស់, "a" បន្ថែមខាងចុង)
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("ជួរទី ១: រៀន Python\n")
    f.write("ជួរទី ២: រៀន Docker\n")

# អានឯកសារមកវិញ ("r" = read mode)
with open("notes.txt", "r", encoding="utf-8") as f:
    content = f.read()
    print(content)
```

### ឧទាហរណ៍ទី ២: រក្សាទុក និងអានទិន្នន័យ JSON
JSON គឺជាទម្រង់ស្តង់ដារសម្រាប់ API និងឯកសារកំណត់រចនាសម្ព័ន្ធ។

```python
import json

user_data = {"name": "Vanna", "skills": ["Python", "FastAPI"], "active": True}

# រក្សាទុក dictionary ទៅជាឯកសារ JSON
with open("user.json", "w", encoding="utf-8") as f:
    json.dump(user_data, f, indent=2, ensure_ascii=False)

# អាន JSON ត្រឡប់មកជា Python dictionary
with open("user.json", "r", encoding="utf-8") as f:
    loaded = json.load(f)
    print("អ្នកប្រើប្រាស់:", loaded["name"])
```

### ឧទាហរណ៍ទី ៣: ចាប់កំហុសដោយ `try / except`
```python
try:
    num = int(input("បញ្ចូលលេខដើម្បីចែក 100: "))
    result = 100 / num
    print(f"លទ្ធផល: {result}")
except ValueError:
    print("សូមបញ្ចូលចំនួនគត់ឱ្យបានត្រឹមត្រូវ!")
except ZeroDivisionError:
    print("មិនអាចចែកនឹងសូន្យបានទេ!")
except FileNotFoundError as err:
    print(f"រកមិនឃើញឯកសារ: {err}")
```

## តារាងសង្ខេប File Modes និង Exception Blocks

| Mode / Keyword | មុខងារ |
| :--- | :--- |
| `"r"` | អាន (លំនាំដើម; error បើគ្មានឯកសារ) |
| `"w"` | សរសេរ (បង្កើតថ្មី ឬ **លុបទិន្នន័យចាស់ចោល**) |
| `"a"` | បន្ថែម (សរសេរបន្ថែមខាងចុងដោយរក្សាទុកទិន្នន័យចាស់) |
| `try:` | កូដដែលអាចបង្កកំហុស |
| `except SomeError:` | ដំណើរការតែពេលមានកំហុស `SomeError` |
| `finally:` | ដំណើរការ **ជានិច្ច** នៅចុងបញ្ចប់ ទោះមានឬគ្មានកំហុស |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** កុំប្រើ `except:` ទទេដោយគ្មានឈ្មោះកំហុស ព្រោះវាអាចលាក់បាំងកំហុសសំខាន់ៗ។ គួរចាប់កំហុសជាក់លាក់ដូចជា `ValueError`, `FileNotFoundError`, ឬ `Exception as e`។

> **Tip:** តែងតែដាក់ `encoding="utf-8"` ពេលបើកឯកសារអត្ថបទ ឬ JSON ដើម្បីកុំឱ្យអក្សរខ្មែរខូចទ្រង់ទ្រាយ។

## លំហាត់អនុវត្ត
1. បង្កើត `safe_reader.py`។
2. សរសេរ `try / except FileNotFoundError` ដែលព្យាយាមបើក `"missing.txt"` ក្នុង `"r"` mode។
3. ក្នុង `except` block បោះពុម្ព `"រកមិនឃើញឯកសារ កំពុងបង្កើតថ្មី..."` រួចបង្កើត `"missing.txt"` ដោយ `"w"` mode ជាមួយ `"Default content\n"`។
4. រត់ `python3 safe_reader.py` ពីរដង៖ លើកទី ១ បង្កើតឯកសារ លើកទី ២ អានឯកសារបានដោយជោគជ័យ!
