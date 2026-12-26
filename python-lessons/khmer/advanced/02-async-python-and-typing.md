# កម្រិតខ្ពស់ ០២: Async Python និង Type Hints

## ពន្យល់ឱ្យងាយយល់
1. **Type Hints (`name: str`, `-> int`)**: ស្លាកប្រភេទទិន្នន័យដែលអ្នកដាក់លើអថេរ និង function ដើម្បីឱ្យ editor (VS Code) និង framework (FastAPI) ចាប់កំហុសបានមុនពេលរត់កូដ។
2. **Async Python (`async` / `await`)**: ស្រមៃដល់អ្នករត់តុក្នុងភោជនីយដ្ឋាន។ អ្នករត់តុ **Synchronous** ទទួលការកម្ម៉ង់តុទី ១ រួចឈររង់ចាំនៅផ្ទះបាយរហូតម្ហូបឆ្អិន ទើបទៅតុទី ២។ ចំណែកអ្នករត់តុ **Asynchronous (`async`)** បញ្ជូនការកម្ម៉ង់តុទី ១ ទៅផ្ទះបាយ ហើយខណៈកំពុងរង់ចាំ (`await`) គាត់ទៅទទួលការកម្ម៉ង់តុទី ២ និងទី ៣ ភ្លាម! វិធីនេះធ្វើឱ្យកម្មវិធី API ឬការហៅបណ្តាញលឿនជាងមុនច្រើន។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: Type Hints ស្អាតៗក្នុង Python 3.10+
```python
def calculate_discount(price: float, percent: int = 10) -> float:
    return price * (1 - percent / 100)

def find_user(user_id: int, users: dict[int, str]) -> str | None:
    return users.get(user_id)

print(calculate_discount(100.0, 20))           # 80.0
print(find_user(1, {1: "Sokha", 2: "Dara"}))   # Sokha
```

### ឧទាហរណ៍ទី ២: ដំណើរការកិច្ចការព្រមគ្នាដោយ `asyncio`
```python
import asyncio
import time

async def fetch_data(source: str, delay: float) -> str:
    print(f"ចាប់ផ្តើមទាញយក {source}...")
    await asyncio.sleep(delay)  # រង់ចាំដោយមិនបិទកិច្ចការផ្សេង
    print(f"រួចរាល់ {source}!")
    return f"ទិន្នន័យពី {source}"

async def main():
    start = time.perf_counter()

    # រត់កិច្ចការទាំងពីរព្រមគ្នា ជំនួសឱ្យការរត់ម្តងមួយ
    results = await asyncio.gather(
        fetch_data("Database", 2.0),
        fetch_data("External API", 2.0),
    )

    elapsed = time.perf_counter() - start
    print(f"លទ្ធផល: {results}")
    print(f"រយៈពេលសរុប: {elapsed:.2f}s")  # ~2.00s ជំនួសឱ្យ 4.00s!

asyncio.run(main())
```

### ឧទាហរណ៍ទី ៣: Async Endpoint ក្នុង FastAPI
```python
import asyncio
from fastapi import FastAPI

app = FastAPI()

@app.get("/slow-check")
async def slow_check() -> dict[str, str]:
    await asyncio.sleep(1)  # មិនរារាំងសំណើរបស់អ្នកប្រើផ្សេងទៀតទេ
    return {"status": "ok"}
```

## តារាងសង្ខេប Keywords និង Annotations

| កូដ | អត្ថន័យ |
| :--- | :--- |
| `x: int = 5` | Type hint សម្រាប់អថេរ |
| `def fn(a: str) -> bool:` | Parameter `a` ជា `str`, ត្រឡប់ `bool` |
| `str \| None` | អាចជា `str` ឬ `None` (Python 3.10+) |
| `async def fn():` | បង្កើត async function (coroutine) |
| `await expr` | ផ្អាកកិច្ចការនេះរហូត `expr` ចប់ ដោយទុកឱ្យកិច្ចការផ្សេងរត់ |
| `asyncio.gather(a(), b())` | រត់ async functions ច្រើនព្រមគ្នា |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** កុំហៅ function ដែលបិទដំណើរការ (blocking) ដូចជា `time.sleep(5)` ឬ `requests.get(...)` នៅក្នុង `async def` ព្រោះវាធ្វើឱ្យប្រព័ន្ធទាំងមូលជាប់គាំង! ត្រូវប្រើ `await asyncio.sleep(5)` ឬ `httpx.AsyncClient` ជំនួស។

> **Tip:** Python មិនបង្ខំ type hints ពេលរត់កូដទេ (ប៉ុន្តែ FastAPI/Pydantic ផ្ទៀងផ្ទាត់វា)។ ការប្រើ type hints ជួយឱ្យ VS Code ផ្តល់ការណែនាំកូដបានល្អប្រសើរ។

## លំហាត់អនុវត្ត
1. បង្កើត `async_demo.py`។
2. សរសេរ `async def download_file(name: str, seconds: float) -> str` ដែលប្រើ `await asyncio.sleep(seconds)` ហើយត្រឡប់ `f"{name} ready"`។
3. ក្នុង `async def main()` ប្រើ `await asyncio.gather(...)` ដើម្បីទាញយកឯកសារ ៣ ដែលចំណាយពេល `1`, `2`, និង `1.5` វិនាទី។
4. វាស់ពេលសរុបដោយ `time.perf_counter()` ហើយបញ្ជាក់ថាវាចប់ក្នុង ~`2.0s` (មិនមែន `4.5s` ទេ)។
