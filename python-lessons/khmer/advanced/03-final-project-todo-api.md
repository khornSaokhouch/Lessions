# កម្រិតខ្ពស់ ០៣: គម្រោងចុងក្រោយ — FastAPI Todo API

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
ដំណើរការ `uvicorn main:app --reload` ហើយបើក `http://localhost:8000/docs` ដើម្បីមើល API docs ដោយស្វ័យប្រវត្តិ!
