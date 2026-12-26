# Advanced 01: FastAPI Backend Basics

```bash
pip install fastapi uvicorn
```
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello from FastAPI!"}
```
Run: `uvicorn main:app --reload`
