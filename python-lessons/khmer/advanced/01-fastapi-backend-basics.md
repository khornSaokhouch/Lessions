# កម្រិតខ្ពស់ ០១: មូលដ្ឋានគ្រឹះ FastAPI Backend

## ពន្យល់ឱ្យងាយយល់
**FastAPI** គឺជា Python web framework ដ៏ទំនើប និងលឿនបំផុតសម្រាប់បង្កើត Backend APIs។ វាប្រើ Type Hints របស់ Python ដើម្បី៖
1. ផ្ទៀងផ្ទាត់ទិន្នន័យ JSON ដែលផ្ញើចូលដោយស្វ័យប្រវត្តិ។
2. បំប្លែង Python dictionaries/models ទៅជា JSON response។
3. បង្កើតទំព័រឯកសារ API អន្តរកម្ម (`/docs`) ដោយស្វ័យប្រវត្តិ!

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: ដំឡើង FastAPI និង Uvicorn
នៅក្នុង virtual environment (`.venv`)៖

```bash
pip install fastapi uvicorn
```

### ឧទាហរណ៍ទី ២: កម្មវិធី FastAPI ដំបូង (`main.py`)
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="My First API")

# កំណត់ទម្រង់ទិន្នន័យ JSON ចូលដោយប្រើ Pydantic
class Item(BaseModel):
    name: str
    price: float
    in_stock: bool = True

@app.get("/")
def read_root():
    return {"message": "សួស្តី FastAPI!"}

# Path parameter + Query parameter (ស្រេចចិត្ត)
@app.get("/items/{item_id}")
def get_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "query": q}

# POST endpoint ដែលផ្ទៀងផ្ទាត់ JSON តាម Item model
@app.post("/items", status_code=201)
def create_item(item: Item):
    return {"created": item}
```

### ឧទាហរណ៍ទី ៣: រត់ Server និងសាកល្បង Interactive Docs
```bash
# ចាប់ផ្តើម server ជាមួយ auto-reload
uvicorn main:app --reload

# បើក Browser ទៅកាន់៖
# http://127.0.0.1:8000/docs   (Swagger UI អន្តរកម្ម!)
```

## តារាងសង្ខេបគំនិតសំខាន់ៗ FastAPI

| មុខងារ | កូដ / អត្ថន័យ |
| :--- | :--- |
| `@app.get("/path")` | ទទួលសំណើ HTTP `GET` |
| `@app.post("/path")` | ទទួលសំណើ HTTP `POST` |
| `class Item(BaseModel):` | ផ្ទៀងផ្ទាត់ និងបំប្លែង JSON request body |
| `item_id: int` | ផ្ទៀងផ្ទាត់ប្រភេទទិន្នន័យក្នុង URL ស្វ័យប្រវត្តិ |
| `/docs` | ទំព័រ Swagger UI សម្រាប់តេស្ត API ផ្ទាល់ |
| `uvicorn main:app --reload` | រត់ ASGI server (`main` = ឈ្មោះឯកសារ, `app` = FastAPI instance) |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** បើអ្នកផ្ញើ `"abc"` ទៅ endpoint ដែលត្រូវការ `item_id: int` នោះ FastAPI នឹងឆ្លើយតបវិញដោយ `422 Unprocessable Entity` ជា JSON ដោយស្វ័យប្រវត្តិ—មិនបាច់សរសេរ `try/except` ដោយដៃទេ!

> **Tip:** ពេលរត់ FastAPI ក្នុង Docker container សូមប្រើ `uvicorn main:app --host 0.0.0.0 --port 8000` ដើម្បីឱ្យខាងក្រៅអាចភ្ជាប់មកបាន។

## លំហាត់អនុវត្ត
1. បង្កើត virtual environment ហើយដំឡើង `fastapi` និង `uvicorn`។
2. រក្សាទុកឧទាហរណ៍ទី ២ ជា `main.py` រួចរត់ `uvicorn main:app --reload`។
3. បើក `http://127.0.0.1:8000/docs` ក្នុង browser។
4. សាកល្បង `POST /items` ក្នុង Swagger UI ដោយបញ្ចូល `{"name": "Laptop", "price": 999.99}` ហើយពិនិត្យលទ្ធផល `201`!
