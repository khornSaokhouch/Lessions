# Advanced 03: Final Project — FastAPI Todo API

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()
todos = []

class TodoIn(BaseModel):
    title: str

@app.get("/todos")
def get_todos():
    return todos

@app.post("/todos", status_code=201)
def create_todo(item: TodoIn):
    todo = {"id": len(todos) + 1, "title": item.title, "done": False}
    todos.append(todo)
    return todo
```
Run `uvicorn main:app --reload` and open `http://localhost:8000/docs` for automatic interactive API docs!
