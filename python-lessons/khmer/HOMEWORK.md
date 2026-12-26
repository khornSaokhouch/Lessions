# កិច្ចការផ្ទះ Python (១០ លំហាត់)

អនុវត្តមេរៀនទាំង **១០** ក្នុងវគ្គសិក្សានេះ ដោយធ្វើលំហាត់ Python ទាំង ១០ ខាងក្រោម។

> ផ្ទៀងផ្ទាត់ចម្លើយរបស់អ្នកជាមួយ [ANSWERS.md](./ANSWERS.md) ពេលអ្នកធ្វើរួច។

---

## កម្រិតដំបូង (៤ លំហាត់)

### លំហាត់ទី ១ (មេរៀន ០១ — ការដំឡើង និងអថេរ): ព័ត៌មានសិស្ស និងការគណនាវិក្កយបត្រ
បង្កើតឯកសារ `profile_calc.py` ដែល៖
1. រក្សាទុកអថេរ៖ `student_name` (`str`), `age` (`int`), `gpa` (`float`), និង `is_enrolled` (`bool`)។
2. គណនាតម្លៃសរុបនៃសៀវភៅកត់ត្រា `4` ក្បាល តម្លៃ `$2.75` ក្នុងមួយក្បាល បញ្ចុះតម្លៃ `10%`។
3. បោះពុម្ពលទ្ធផលដោយប្រើ f-strings។

**លទ្ធផលរំពឹងទុក:**
```text
Student: Sokha | Age: 20 | GPA: 3.85 | Enrolled: True
Total after 10% discount: $9.90
```

---

### លំហាត់ទី ២ (មេរៀន ០២ — លក្ខខណ្ឌ និង Loops): ចាត់ថ្នាក់ពិន្ទុ និងបូកលេខគូ
បង្កើតឯកសារ `grades.py` ដែល៖
1. ឆ្លងកាត់បញ្ជីពិន្ទុ `[92, 78, 64, 45, 88]` ហើយបោះពុម្ពនិទ្ទេស (`>= 90`: `"A"`, `>= 80`: `"B"`, `>= 70`: `"C"`, `>= 60`: `"D"`, ក្រៅពីនេះ `"F"`)។
2. ប្រើ `for` loop ជាមួយ `range(1, 21)` ដើម្បីគណនាផលបូកលេខ **គូ** ទាំងអស់ពី `1` ដល់ `20`។

**លទ្ធផលរំពឹងទុក:**
```text
92 -> A
78 -> C
64 -> D
45 -> F
88 -> B
Sum of even numbers (1-20): 110
```

---

### លំហាត់ទី ៣ (មេរៀន ០៣ — Functions & Lists): ជំនួយការកន្ត្រកទិញទំនិញ
1. សរសេរអនុគមន៍ `calculate_total(prices: list)` ដែលត្រឡប់ផលបូកតម្លៃទាំងអស់។
2. សរសេរអនុគមន៍ `filter_expensive(prices: list, min_price: float)` ដែលត្រឡប់បញ្ជីតម្លៃ `>= min_price`។
3. សាកល្បងជាមួយ `cart = [4.5, 12.0, 25.5, 3.0, 18.0]` និង `min_price = 10.0`។

**លទ្ធផលរំពឹងទុក:**
```text
Total: $63.00
Items >= $10: [12.0, 25.5, 18.0]
```

---

### លំហាត់ទី ៤ (មេរៀន ០៤ — Dictionaries & Sets): ស្តុកទំនិញ និង Tags
1. បង្កើត dictionary `inventory = {"laptop": 5, "mouse": 12, "keyboard": 8}`។
2. កែ `"mouse"` ទៅ `15`, បន្ថែម `"monitor": 4`, និងទាញយក `"webcam"` ដោយ `.get()` មានតម្លៃលំនាំដើម `0`។
3. បំប្លែង `tags_a = ["python", "api", "sql"]` និង `tags_b = ["sql", "fastapi", "python"]` ទៅជា sets រួចបង្ហាញ **tags រួមបញ្ចូលគ្នាគ្មានស្ទួន** និង **tags ដូចគ្នា**។

**លទ្ធផលរំពឹងទុក:**
```text
Webcam stock: 0
All unique tags: {'python', 'api', 'sql', 'fastapi'}
Common tags: {'python', 'sql'}
```

---

## កម្រិតមធ្យម (៣ លំហាត់)

### លំហាត់ទី ៥ (មេរៀន ០១ — Files & Exceptions): រក្សាទុកទំនាក់ទំនងក្នុង JSON
បង្កើត `contacts.py` ដែល៖
1. រក្សាទុក `[{"name": "Dara", "phone": "012345678"}]` ទៅ `contacts.json` ដោយប្រើ `with open(...)` និង `json.dump`។
2. បង្កើត `load_contacts(filename)` ដែលអាន JSON និងចាប់ `FileNotFoundError` (ត្រឡប់ `[]`) ព្រមទាំង `json.JSONDecodeError` (បង្ហាញការព្រមាន និងត្រឡប់ `[]`)។

**លទ្ធផលរំពឹងទុក:**
```text
Saved 1 contact(s).
Loaded: [{'name': 'Dara', 'phone': '012345678'}]
Missing file result: []
```

---

### លំហាត់ទី ៦ (មេរៀន ០២ — OOP: Classes & Objects): Class `BankAccount`
បង្កើត class `BankAccount` ដែលមាន៖
1. `__init__(self, owner: str, balance: float = 0.0)`
2. `deposit(self, amount: float)` — បន្ថែមប្រាក់បើ `amount > 0`។
3. `withdraw(self, amount: float)` — ដកប្រាក់បើ `0 < amount <= self.balance` បើមិនដូច្នោះបោះពុម្ព `"Insufficient funds"`។
4. `__str__(self)` — ត្រឡប់ `"BankAccount(owner='...', balance=$...)"`។

**លទ្ធផលរំពឹងទុក:**
```text
BankAccount(owner='Sokha', balance=$150.00)
Insufficient funds
BankAccount(owner='Sokha', balance=$110.00)
```

---

### លំហាត់ទី ៧ (មេរៀន ០៣ — `pip`, `venv` & `requests`): ទាញទិន្នន័យពី Public API
បង្កើត `fetch_user.py` ដោយប្រើ `requests` (ដំឡើងក្នុង `venv`)៖
1. ផ្ញើ `GET` request ទៅ `https://jsonplaceholder.typicode.com/users/1` ជាមួយ `timeout=5`។
2. ពិនិត្យ `response.status_code == 200` រួចបង្ហាញ `name`, `email`, និង `company["name"]`។
3. ប្រើ `try / except requests.RequestException` ដើម្បីចាប់កំហុសបណ្តាញ។

**លទ្ធផលរំពឹងទុក:**
```text
Name: Leanne Graham
Email: Sincere@april.biz
Company: Romaguera-Crona
```

---

## កម្រិតខ្ពស់ (៣ លំហាត់)

### លំហាត់ទី ៨ (មេរៀន ០១ — FastAPI Basics): Products FastAPI Service
បង្កើត FastAPI app ក្នុង `main.py`៖
1. បង្កើត Pydantic model `ProductCreate(name: str, price: float, in_stock: bool = True)`។
2. `GET /` — ត្រឡប់ `{"message": "Products API is running"}`។
3. `GET /products/{product_id}` — ត្រឡប់ `{"product_id": product_id}` (ប្រភេទ `int`)។
4. `POST /products` — ទទួល `ProductCreate` ហើយត្រឡប់ status `201` ជាមួយ `{"created": product}`។

**លទ្ធផលរំពឹងទុក (`POST /products` status `201`):**
```json
{
  "created": {
    "name": "USB-C Hub",
    "price": 29.99,
    "in_stock": true
  }
}
```

---

### លំហាត់ទី ៩ (មេរៀន ០២ — Async Python & Type Hints): ទាញទិន្នន័យព្រមគ្នាដោយ Async
សរសេរ `async_tasks.py` ជាមួយ type hints ពេញលេញ៖
1. `async def fetch_item(name: str, delay: float) -> dict[str, str | float]` ដែល `await asyncio.sleep(delay)` ហើយត្រឡប់ `{"item": name, "delay": delay}`។
2. `async def main() -> None` ដែលដំណើរការ `fetch_item` ៣ ព្រមគ្នាដោយ `asyncio.gather(...)` រួចបង្ហាញលទ្ធផល និងរយៈពេលសរុប។

**លទ្ធផលរំពឹងទុក (រយៈពេលសរុប ~0.5s មិនមែន 1.2s):**
```text
Results: [{'item': 'users', 'delay': 0.5}, {'item': 'orders', 'delay': 0.4}, {'item': 'stats', 'delay': 0.3}]
Elapsed: ~0.50s
```

---

### លំហាត់ទី ១០ (មេរៀន ០៣ — គម្រោងចុងក្រោយ: Todo API): Todo CRUD API ពេញលេញ
បង្កើត FastAPI Todo API ក្នុង `todo_api.py` ដោយប្រើ Pydantic និង `HTTPException`៖
1. `TodoCreate(title: str, completed: bool = False)` និង `Todo(id: int, title: str, completed: bool)`។
2. `GET /todos` — ត្រឡប់ todos ទាំងអស់។
3. `POST /todos` — បង្កើត todo ថ្មីជាមួយ `id` កើនស្វ័យប្រវត្តិ និងត្រឡប់ `201`។
4. `PUT /todos/{todo_id}` — កែប្រែ `title` និង `completed` ឬបោះ `HTTPException(status_code=404, detail="Todo not found")`។
5. `DELETE /todos/{todo_id}` — លុប todo ឬបោះ `404` បើរកមិនឃើញ។

**លទ្ធផលរំពឹងទុក (`POST /todos` status `201`):**
```json
{
  "id": 1,
  "title": "Finish Python Homework",
  "completed": false
}
```
