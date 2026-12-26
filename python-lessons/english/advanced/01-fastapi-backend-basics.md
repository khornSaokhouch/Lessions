# Advanced 01: FastAPI Backend Basics

## In Simple Words
**FastAPI** is a modern, super-fast Python web framework for building backend APIs. It uses standard Python type hints to:
1. Validate incoming JSON requests automatically.
2. Convert Python dictionaries/models to JSON responses.
3. Generate interactive API documentation (`/docs`) for free!

## Step-by-Step Examples

### Example 1: Install FastAPI & Uvicorn
Inside an active virtual environment (`.venv`):

```bash
pip install fastapi uvicorn
```

### Example 2: Your First FastAPI App (`main.py`)
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="My First API")

# Define a request body schema with Pydantic
class Item(BaseModel):
    name: str
    price: float
    in_stock: bool = True

@app.get("/")
def read_root():
    return {"message": "Welcome to FastAPI!"}

# Path parameter + optional query parameter
@app.get("/items/{item_id}")
def get_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "query": q}

# POST endpoint that validates JSON using the Item model
@app.post("/items", status_code=201)
def create_item(item: Item):
    return {"created": item}
```

### Example 3: Run the Server & Test Interactive Docs
```bash
# Start the development server with auto-reload
uvicorn main:app --reload

# Open your browser at:
# http://127.0.0.1:8000/docs   (Interactive Swagger UI!)
```

## Key FastAPI Concepts Quick Reference

| Feature | Syntax / Purpose |
| :--- | :--- |
| `@app.get("/path")` | Handle HTTP `GET` requests |
| `@app.post("/path")` | Handle HTTP `POST` requests |
| `class Item(BaseModel):` | Validate & parse JSON request bodies |
| `item_id: int` | Automatic path/query type validation |
| `/docs` | Built-in interactive Swagger UI |
| `uvicorn main:app --reload` | Run ASGI server (`main` = filename, `app` = FastAPI instance) |

## Common Mistakes / Tips

> **Tip:** If you send `"abc"` to an endpoint expecting `item_id: int`, FastAPI automatically returns a clean `422 Unprocessable Entity` JSON error—no manual `try/except` needed!

> **Tip:** Use `uvicorn main:app --host 0.0.0.0 --port 8000` when running FastAPI inside a Docker container so it accepts external connections.

## Mini Exercise
1. Create a virtual environment and install `fastapi` and `uvicorn`.
2. Save Example 2 as `main.py` and run `uvicorn main:app --reload`.
3. Open `http://127.0.0.1:8000/docs` in your browser.
4. Test `POST /items` in the Swagger UI with `{"name": "Laptop", "price": 999.99}` and observe the `201` response!
