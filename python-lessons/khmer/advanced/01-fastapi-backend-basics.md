# កម្រិតខ្ពស់ ០១: មូលដ្ឋាន FastAPI Backend

```bash
pip install fastapi uvicorn
```
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "សួស្តីពី FastAPI!"}
```
ដំណើរការ៖ `uvicorn main:app --reload`
