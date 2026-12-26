# Python Homework Answers (10 Solutions)

Complete working Python 3 solutions for all 10 exercises in [HOMEWORK.md](./HOMEWORK.md).

---

## Beginner Solutions

### Answer 1: Student Profile & Bill Calculator
```python
# profile_calc.py
student_name = "Sokha"
age = 20
gpa = 3.85
is_enrolled = True

subtotal = 4 * 2.75
total = subtotal * 0.90

print(f"Student: {student_name} | Age: {age} | GPA: {gpa} | Enrolled: {is_enrolled}")
print(f"Total after 10% discount: ${total:.2f}")
```
**Explanation:** Python infers variable types automatically. `:.2f` inside an f-string formats the float to 2 decimal places.

---

### Answer 2: Grade Classifier & Even Sum
```python
# grades.py
scores = [92, 78, 64, 45, 88]

for score in scores:
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"
    print(f"{score} -> {grade}")

even_sum = 0
for num in range(1, 21):
    if num % 2 == 0:
        even_sum += num

print(f"Sum of even numbers (1-20): {even_sum}")
```
**Explanation:** `range(1, 21)` generates numbers from `1` through `20` (the stop value `21` is exclusive). `num % 2 == 0` checks if a number is even.

---

### Answer 3: Shopping Cart Helper
```python
# cart.py
def calculate_total(prices: list) -> float:
    return sum(prices)


def filter_expensive(prices: list, min_price: float) -> list:
    return [p for p in prices if p >= min_price]


cart = [4.5, 12.0, 25.5, 3.0, 18.0]
print(f"Total: ${calculate_total(cart):.2f}")
print(f"Items >= $10: {filter_expensive(cart, 10.0)}")
```
**Explanation:** Built-in `sum()` totals a numeric list, and a list comprehension `[p for p in prices if p >= min_price]` cleanly builds the filtered list.

---

### Answer 4: Inventory & Unique Tags
```python
# inventory.py
inventory = {"laptop": 5, "mouse": 12, "keyboard": 8}
inventory["mouse"] = 15
inventory["monitor"] = 4

print(f"Webcam stock: {inventory.get('webcam', 0)}")

tags_a = {"python", "api", "sql"}
tags_b = {"sql", "fastapi", "python"}

print(f"All unique tags: {tags_a | tags_b}")
print(f"Common tags: {tags_a & tags_b}")
```
**Explanation:** `dict.get(key, default)` avoids a `KeyError` when a key is missing. Sets support `|` (union) and `&` (intersection).

---

## Intermediate Solutions

### Answer 5: Safe JSON Contact Saver
```python
# contacts.py
import json


def save_contacts(filename: str, contacts: list) -> None:
    with open(filename, "w", encoding="utf-8") as f:
        json.dump(contacts, f, indent=2)


def load_contacts(filename: str) -> list:
    try:
        with open(filename, "r", encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        return []
    except json.JSONDecodeError:
        print(f"Warning: {filename} contains invalid JSON.")
        return []


sample = [{"name": "Dara", "phone": "012345678"}]
save_contacts("contacts.json", sample)
print(f"Saved {len(sample)} contact(s).")
print(f"Loaded: {load_contacts('contacts.json')}")
print(f"Missing file result: {load_contacts('does_not_exist.json')}")
```
**Explanation:** Using `with open(...)` guarantees the file is closed automatically. Catching `FileNotFoundError` and `json.JSONDecodeError` prevents crashes.

---

### Answer 6: BankAccount Class
```python
# bank_account.py
class BankAccount:
    def __init__(self, owner: str, balance: float = 0.0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount: float) -> None:
        if amount > 0:
            self.balance += amount

    def withdraw(self, amount: float) -> None:
        if 0 < amount <= self.balance:
            self.balance -= amount
        else:
            print("Insufficient funds")

    def __str__(self) -> str:
        return f"BankAccount(owner='{self.owner}', balance=${self.balance:.2f})"


account = BankAccount("Sokha", 100.0)
account.deposit(50.0)
print(account)
account.withdraw(200.0)
account.withdraw(40.0)
print(account)
```
**Explanation:** `__init__` initializes instance attributes on `self`, and `__str__` defines how the object is formatted when passed to `print()`.

---

### Answer 7: Public API Fetcher
```python
# fetch_user.py
import requests

url = "https://jsonplaceholder.typicode.com/users/1"

try:
    response = requests.get(url, timeout=5)
    if response.status_code == 200:
        data = response.json()
        print(f"Name: {data['name']}")
        print(f"Email: {data['email']}")
        print(f"Company: {data['company']['name']}")
    else:
        print(f"Request failed with status {response.status_code}")
except requests.RequestException as err:
    print(f"Network error: {err}")
```
**Explanation:** Always pass `timeout=...` to `requests.get()` so your script doesn't hang forever, and catch `requests.RequestException` for connection or timeout errors.

---

## Advanced Solutions

### Answer 8: Products FastAPI Service
```python
# main.py
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class ProductCreate(BaseModel):
    name: str
    price: float
    in_stock: bool = True


@app.get("/")
def root():
    return {"message": "Products API is running"}


@app.get("/products/{product_id}")
def get_product(product_id: int):
    return {"product_id": product_id}


@app.post("/products", status_code=201)
def create_product(product: ProductCreate):
    return {"created": product}
```
**Explanation:** FastAPI uses `ProductCreate` (a Pydantic `BaseModel`) to validate incoming JSON and automatically returns `422 Unprocessable Entity` if required fields or types are wrong.

---

### Answer 9: Concurrent Async Fetcher
```python
# async_tasks.py
import asyncio
import time


async def fetch_item(name: str, delay: float) -> dict[str, str | float]:
    await asyncio.sleep(delay)
    return {"item": name, "delay": delay}


async def main() -> None:
    start = time.perf_counter()
    results = await asyncio.gather(
        fetch_item("users", 0.5),
        fetch_item("orders", 0.4),
        fetch_item("stats", 0.3),
    )
    elapsed = time.perf_counter() - start
    print(f"Results: {results}")
    print(f"Elapsed: {elapsed:.2f}s")


asyncio.run(main())
```
**Explanation:** `asyncio.gather` runs all three coroutines concurrently, so the total runtime is limited by the slowest task (`~0.50s`) rather than the sum (`1.20s`).

---

### Answer 10: Complete Todo CRUD API
```python
# todo_api.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()


class TodoCreate(BaseModel):
    title: str
    completed: bool = False


class Todo(TodoCreate):
    id: int


todos: list[Todo] = []
next_id = 1


@app.get("/todos", response_model=list[Todo])
def list_todos():
    return todos


@app.post("/todos", response_model=Todo, status_code=201)
def create_todo(payload: TodoCreate):
    global next_id
    todo = Todo(id=next_id, **payload.model_dump())
    next_id += 1
    todos.append(todo)
    return todo


@app.put("/todos/{todo_id}", response_model=Todo)
def update_todo(todo_id: int, payload: TodoCreate):
    for index, todo in enumerate(todos):
        if todo.id == todo_id:
            updated = Todo(id=todo_id, **payload.model_dump())
            todos[index] = updated
            return updated
    raise HTTPException(status_code=404, detail="Todo not found")


@app.delete("/todos/{todo_id}")
def delete_todo(todo_id: int):
    for index, todo in enumerate(todos):
        if todo.id == todo_id:
            todos.pop(index)
            return {"deleted": todo_id}
    raise HTTPException(status_code=404, detail="Todo not found")
```
**Explanation:** `HTTPException(status_code=404, ...)` returns a clean JSON error response when a `todo_id` doesn't exist. `payload.model_dump()` unpacks the validated Pydantic fields into `Todo`.
