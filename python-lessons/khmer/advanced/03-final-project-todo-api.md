# កម្រិតខ្ពស់ ០៣: គម្រោងចុងក្រោយ — Todo REST API

## ពន្យល់ឱ្យងាយយល់
នៅក្នុងគម្រោងចុងក្រោយនេះ អ្នកនឹងផ្សំ **Type Hints**, **Pydantic Models**, **HTTP Status Codes**, **ការដោះស្រាយកំហុស (`HTTPException`)**, និង **FastAPI** ដើម្បីបង្កើត **Todo REST API** ដែលមានមុខងារ **CRUD** (Create, Read, Update, Delete) ពេញលេញ។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: រៀបចំគម្រោង
```bash
mkdir todo-api && cd todo-api
python3 -m venv .venv
source .venv/bin/activate
pip install fastapi uvicorn
```

### ឧទាហរណ៍ទី ២: កូដ Todo API ពេញលេញ (`main.py`)
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI(title="Todo REST API")

class TodoCreate(BaseModel):
    title: str

class Todo(BaseModel):
    id: int
    title: str
    done: bool = False

# កន្លែងផ្ទុកទិន្នន័យបណ្តោះអាសន្នក្នុង memory (សម្រាប់រៀន)
todos: list[Todo] = []
next_id = 1

@app.get("/todos", response_model=list[Todo])
def list_todos():
    return todos

@app.post("/todos", response_model=Todo, status_code=201)
def create_todo(payload: TodoCreate):
    global next_id
    todo = Todo(id=next_id, title=payload.title)
    next_id += 1
    todos.append(todo)
    return todo

@app.patch("/todos/{todo_id}/toggle", response_model=Todo)
def toggle_todo(todo_id: int):
    for todo in todos:
        if todo.id == todo_id:
            todo.done = not todo.done
            return todo
    raise HTTPException(status_code=404, detail="រកមិនឃើញ Todo ទេ")

@app.delete("/todos/{todo_id}", status_code=204)
def delete_todo(todo_id: int):
    for index, todo in enumerate(todos):
        if todo.id == todo_id:
            todos.pop(index)
            return
    raise HTTPException(status_code=404, detail="រកមិនឃើញ Todo ទេ")
```

### ឧទាហរណ៍ទី ៣: រត់ និងតេស្តជាមួយ `curl` (ឬ `/docs`)
```bash
# ចាប់ផ្តើម API server
uvicorn main:app --reload
```

តេស្តពី terminal មួយទៀត៖

```bash
# 1. បង្កើត todo ថ្មី
curl -X POST http://127.0.0.1:8000/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "បញ្ចប់វគ្គសិក្សា Python"}'

# 2. មើលបញ្ជី todos ទាំងអស់
curl http://127.0.0.1:8000/todos

# 3. ប្តូរស្ថានភាព todo #1
curl -X PATCH http://127.0.0.1:8000/todos/1/toggle
```

## តារាងសង្ខេប REST Endpoints

| Method | Endpoint | មុខងារ | Status Code |
| :--- | :--- | :--- | :--- |
| `GET` | `/todos` | មើលបញ្ជី todos ទាំងអស់ | `200 OK` |
| `POST` | `/todos` | បង្កើត todo ថ្មី | `201 Created` |
| `PATCH` | `/todos/{id}/toggle` | ប្តូរស្ថានភាព `done` | `200 OK` / `404` |
| `DELETE` | `/todos/{id}` | លុប todo | `204 No Content` / `404` |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** តែងតែប្រើ `HTTPException(status_code=404, ...)` នៅពេលរកមិនឃើញ ID ជំនួសឱ្យការត្រឡប់ `None` ឬ `200 OK`។ កម្មវិធី Client ពឹងផ្អែកលើ HTTP status codes ត្រឹមត្រូវ!

> **Tip:** ទិន្នន័យ `todos` ក្នុង memory នឹងបាត់បង់ពេល server restart។ ជំហានបន្ទាប់ អ្នកអាចរក្សាទុកវាក្នុង JSON file ឬភ្ជាប់ PostgreSQL!

## លំហាត់អនុវត្ត
1. រត់ `todo-api` server ដោយ `uvicorn main:app --reload`។
2. បើក `http://127.0.0.1:8000/docs` ហើយបង្កើត todos ចំនួន ៣ ដោយប្រើ `POST /todos`។
3. ប្តូរស្ថានភាព todo មួយដោយ `PATCH /todos/1/toggle` ហើយពិនិត្យឃើញ `done` ក្លាយជា `true`។
4. សាកល្បងលុប ID `999` ដោយ `DELETE /todos/999` ហើយពិនិត្យឃើញលទ្ធផល `404 Not Found`។
5. បន្ថែម (Bonus)៖ សាកល្បងបន្ថែម endpoint `GET /todos/{todo_id}` ដើម្បីទាញយក todo តែមួយតាម ID!
