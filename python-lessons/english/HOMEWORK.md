# Python Homework (10 Problems)

Practice each of the **10 lessons** in this course by completing these 10 Python exercises. Each problem includes clear requirements and expected output.

> Compare your solutions with [ANSWERS.md](./ANSWERS.md) when you finish.

---

## Beginner (4 Problems)

### Problem 1 (Lesson 01 — Python Setup & Variables): Student Profile & Bill Calculator
Write a script `profile_calc.py` that:
1. Stores variables: `student_name` (`str`), `age` (`int`), `gpa` (`float`), and `is_enrolled` (`bool`).
2. Computes the total cost of `4` notebooks at `$2.75` each with a `10%` discount.
3. Prints a formatted summary using f-strings.

**Expected Output:**
```text
Student: Sokha | Age: 20 | GPA: 3.85 | Enrolled: True
Total after 10% discount: $9.90
```

---

### Problem 2 (Lesson 02 — Conditions & Loops): Grade Classifier & Even Sum
Write a script `grades.py` that:
1. Loops through a list of scores `[92, 78, 64, 45, 88]` and prints each score with its grade (`>= 90`: `"A"`, `>= 80`: `"B"`, `>= 70`: `"C"`, `>= 60`: `"D"`, else `"F"`).
2. Uses a `for` loop with `range(1, 21)` to calculate and print the sum of all **even** numbers from `1` to `20`.

**Expected Output:**
```text
92 -> A
78 -> C
64 -> D
45 -> F
88 -> B
Sum of even numbers (1-20): 110
```

---

### Problem 3 (Lesson 03 — Functions & Lists): Shopping Cart Helper
1. Write a function `calculate_total(prices: list)` that returns the sum of all prices in the list.
2. Write a function `filter_expensive(prices: list, min_price: float)` that returns a new list of prices `>= min_price`.
3. Test both functions with `cart = [4.5, 12.0, 25.5, 3.0, 18.0]` and `min_price = 10.0`.

**Expected Output:**
```text
Total: $63.00
Items >= $10: [12.0, 25.5, 18.0]
```

---

### Problem 4 (Lesson 04 — Dictionaries & Sets): Inventory & Unique Tags
1. Create a dictionary `inventory = {"laptop": 5, "mouse": 12, "keyboard": 8}`.
2. Update `"mouse"` to `15`, add `"monitor": 4`, and safely look up `"webcam"` using `.get()` with default `0`.
3. Given two lists `tags_a = ["python", "api", "sql"]` and `tags_b = ["sql", "fastapi", "python"]`, convert them to sets and print the **unique combined tags** and the **common tags**.

**Expected Output:**
```text
Webcam stock: 0
All unique tags: {'python', 'api', 'sql', 'fastapi'}
Common tags: {'python', 'sql'}
```

---

## Intermediate (3 Problems)

### Problem 5 (Lesson 01 — Files & Exceptions): Safe JSON Contact Saver
Write a script `contacts.py` that:
1. Saves a list of contact dicts `[{"name": "Dara", "phone": "012345678"}]` to `contacts.json` using `with open(...)` and `json.dump`.
2. Defines a function `load_contacts(filename)` that reads and returns the JSON data, catching `FileNotFoundError` (returns `[]`) and `json.JSONDecodeError` (prints a warning and returns `[]`).

**Expected Output:**
```text
Saved 1 contact(s).
Loaded: [{'name': 'Dara', 'phone': '012345678'}]
Missing file result: []
```

---

### Problem 6 (Lesson 02 — OOP: Classes & Objects): BankAccount Class
Create a `BankAccount` class with:
1. `__init__(self, owner: str, balance: float = 0.0)`
2. `deposit(self, amount: float)` — adds `amount` if `amount > 0`.
3. `withdraw(self, amount: float)` — subtracts `amount` if `0 < amount <= self.balance`; otherwise prints `"Insufficient funds"`.
4. `__str__(self)` — returns `"BankAccount(owner='...', balance=$...)"`.

**Expected Output:**
```text
BankAccount(owner='Sokha', balance=$150.00)
Insufficient funds
BankAccount(owner='Sokha', balance=$110.00)
```

---

### Problem 7 (Lesson 03 — `pip`, `venv` & `requests`): Public API Fetcher
Write a script `fetch_user.py` using `requests` (installed inside a `venv`):
1. Send a `GET` request to `https://jsonplaceholder.typicode.com/users/1` with `timeout=5`.
2. Check `response.status_code == 200`, parse the JSON, and print the user's `name`, `email`, and `company["name"]`.
3. Wrap the call in `try / except requests.RequestException` to handle network errors gracefully.

**Expected Output:**
```text
Name: Leanne Graham
Email: Sincere@april.biz
Company: Romaguera-Crona
```

---

## Advanced (3 Problems)

### Problem 8 (Lesson 01 — FastAPI Backend Basics): Products FastAPI Service
Create a FastAPI app in `main.py`:
1. Define a Pydantic model `ProductCreate(name: str, price: float, in_stock: bool = True)`.
2. `GET /` — returns `{"message": "Products API is running"}`.
3. `GET /products/{product_id}` — returns `{"product_id": product_id}` (validated as `int`).
4. `POST /products` — accepts `ProductCreate`, returns status `201` with `{"created": product}`.

**Expected Output (`POST /products` status `201`):**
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

### Problem 9 (Lesson 02 — Async Python & Type Hints): Concurrent Async Fetcher
Write an async script `async_tasks.py` with full type hints:
1. Define `async def fetch_item(name: str, delay: float) -> dict[str, str | float]` that `await asyncio.sleep(delay)` and returns `{"item": name, "delay": delay}`.
2. Define `async def main() -> None` that runs 3 `fetch_item` calls **concurrently** using `asyncio.gather(...)` and prints the results and total elapsed time.

**Expected Output (total time ~0.5s, not 1.2s):**
```text
Results: [{'item': 'users', 'delay': 0.5}, {'item': 'orders', 'delay': 0.4}, {'item': 'stats', 'delay': 0.3}]
Elapsed: ~0.50s
```

---

### Problem 10 (Lesson 03 — Final Project: Todo REST API): Complete Todo CRUD API
Build a FastAPI Todo API in `todo_api.py` using Pydantic models and `HTTPException`:
1. `TodoCreate(title: str, completed: bool = False)` and `Todo(id: int, title: str, completed: bool)`.
2. `GET /todos` — returns all todos.
3. `POST /todos` — creates a new todo with auto-incremented `id` and returns `201`.
4. `PUT /todos/{todo_id}` — updates `title` and `completed`, or raises `HTTPException(status_code=404, detail="Todo not found")`.
5. `DELETE /todos/{todo_id}` — deletes the todo, or raises `404` if not found.

**Expected Output (`POST /todos` status `201`):**
```json
{
  "id": 1,
  "title": "Finish Python Homework",
  "completed": false
}
```
