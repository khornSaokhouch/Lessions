# Advanced 03: Final Project — Todo REST API

## In Simple Words
In this final project, you will combine **Type Hints**, **Pydantic Models**, **HTTP Status Codes**, **Error Handling (`HTTPException`)**, and **FastAPI** to build a complete **CRUD** (Create, Read, Update, Delete) Todo REST API.

## Step-by-Step Examples

### Example 1: Project Setup
```bash
mkdir todo-api && cd todo-api
python3 -m venv .venv
source .venv/bin/activate
pip install fastapi uvicorn
```

### Example 2: Complete Todo API (`main.py`)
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

# Simple in-memory storage (for learning)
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
    raise HTTPException(status_code=404, detail="Todo not found")

@app.delete("/todos/{todo_id}", status_code=204)
def delete_todo(todo_id: int):
    for index, todo in enumerate(todos):
        if todo.id == todo_id:
            todos.pop(index)
            return
    raise HTTPException(status_code=404, detail="Todo not found")
```

### Example 3: Run & Test with `curl` (or `/docs`)
```bash
# Start the API server
uvicorn main:app --reload
```

Test from a second terminal:

```bash
# 1. Create a todo
curl -X POST http://127.0.0.1:8000/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Finish Python course"}'

# 2. List all todos
curl http://127.0.0.1:8000/todos

# 3. Toggle todo #1
curl -X PATCH http://127.0.0.1:8000/todos/1/toggle
```

## REST Endpoints Quick Reference

| Method | Endpoint | Action | Status Code |
| :--- | :--- | :--- | :--- |
| `GET` | `/todos` | List all todos | `200 OK` |
| `POST` | `/todos` | Create a new todo | `201 Created` |
| `PATCH` | `/todos/{id}/toggle` | Toggle `done` status | `200 OK` / `404` |
| `DELETE` | `/todos/{id}` | Delete a todo | `204 No Content` / `404` |

## Common Mistakes / Tips

> **Tip:** Always return `HTTPException(status_code=404, ...)` when a requested ID doesn't exist, instead of returning `None` or a `200 OK` with an error message. REST clients rely on proper HTTP status codes!

> **Tip:** Notice that in-memory `todos` resets whenever the server restarts. As a next step, you can persist them to a JSON file or connect PostgreSQL!

## Mini Exercise
1. Run the `todo-api` server with `uvicorn main:app --reload`.
2. Open `http://127.0.0.1:8000/docs` and create 3 todos using `POST /todos`.
3. Toggle one todo with `PATCH /todos/1/toggle` and verify `done` becomes `true`.
4. Try deleting ID `999` with `DELETE /todos/999` and verify you get a `404 Not Found` response.
5. Bonus: Add a `GET /todos/{todo_id}` endpoint to fetch a single todo by ID!
