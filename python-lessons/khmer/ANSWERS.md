# ចម្លើយកិច្ចការផ្ទះ Python (១០ ដំណោះស្រាយ)

ដំណោះស្រាយ Python 3 ពេញលេញសម្រាប់លំហាត់ទាំង ១០ ក្នុង [HOMEWORK.md](./HOMEWORK.md)។

---

## ដំណោះស្រាយកម្រិតដំបូង

### ចម្លើយទី ១: ព័ត៌មានសិស្ស និងការគណនាវិក្កយបត្រ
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
**ការពន្យល់:** Python កំណត់ប្រភេទទិន្នន័យស្វ័យប្រវត្តិ ហើយ `:.2f` ក្នុង f-string បង្ហាញលេខទសភាគ ២ ខ្ទង់។

---

### ចម្លើយទី ២: ចាត់ថ្នាក់ពិន្ទុ និងបូកលេខគូ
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
**ការពន្យល់:** `range(1, 21)` បង្កើតលេខពី `1` ដល់ `20` ហើយ `num % 2 == 0` ពិនិត្យលេខគូ។

---

### ចម្លើយទី ៣: ជំនួយការកន្ត្រកទិញទំនិញ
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
**ការពន្យល់:** `sum()` បូកលេខក្នុង list ហើយ list comprehension `[p for p in prices if p >= min_price]` ត្រងតម្លៃតាមលក្ខខណ្ឌ។

---

### ចម្លើយទី ៤: ស្តុកទំនិញ និង Tags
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
**ការពន្យល់:** `.get(key, default)` ការពារកំហុស `KeyError` ហើយ set ប្រើ `|` (union) និង `&` (intersection)។

---

## ដំណោះស្រាយកម្រិតមធ្យម

### ចម្លើយទី ៥: រក្សាទុកទំនាក់ទំនងក្នុង JSON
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
**ការពន្យល់:** `with open(...)` បិទឯកសារដោយស្វ័យប្រវត្តិ ហើយ `try / except` ការពារកម្មវិធីកុំឱ្យគាំងពេលបាត់ឯកសារ ឬ JSON ខូច។

---

### ចម្លើយទី ៦: Class `BankAccount`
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
**ការពន្យល់:** `__init__` កំណត់តម្លៃដំបូងលើ `self` ហើយ `__str__` កំណត់ទម្រង់អត្ថបទពេល `print(account)`។

---

### ចម្លើយទី ៧: ទាញទិន្នន័យពី Public API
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
**ការពន្យល់:** ការដាក់ `timeout=5` ការពារកុំឱ្យកម្មវិធីរង់ចាំគ្មានកំណត់ ហើយ `requests.RequestException` ចាប់កំហុសបណ្តាញ។

---

## ដំណោះស្រាយកម្រិតខ្ពស់

### ចម្លើយទី ៨: Products FastAPI Service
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
**ការពន្យល់:** FastAPI ប្រើ Pydantic `BaseModel` ដើម្បីផ្ទៀងផ្ទាត់ JSON ដោយស្វ័យប្រវត្តិ និងត្រឡប់ `422` បើទិន្នន័យខុសប្រភេទ។

---

### ចម្លើយទី ៩: ទាញទិន្នន័យព្រមគ្នាដោយ Async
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
**ការពន្យល់:** `asyncio.gather` ដំណើរការ coroutines ទាំង ៣ ព្រមគ្នា ដូច្នេះរយៈពេលសរុបប្រហែល `0.50s` ប៉ុណ្ណោះ។

---

### ចម្លើយទី ១០: Todo CRUD API ពេញលេញ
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
**ការពន្យល់:** `HTTPException(status_code=404, ...)` ត្រឡប់កំហុស JSON ស្អាតពេលរក `todo_id` មិនឃើញ។
