# Advanced 02: Async Python & Type Hints

## In Simple Words
1. **Type Hints (`name: str`, `-> int`)**: Optional labels you attach to variables and functions so your editor (VS Code) and frameworks (like FastAPI) catch bugs *before* you even run the code.
2. **Async Python (`async` / `await`)**: Imagine a waiter in a restaurant. A **synchronous** waiter takes Order 1, stands at the kitchen doing nothing until the food is cooked, and only then takes Order 2. An **asynchronous (`async`)** waiter takes Order 1, sends it to the kitchen, and while waiting (`await`), immediately takes Order 2 and Order 3! This makes I/O-heavy apps (APIs, database queries, HTTP calls) much faster.

## Step-by-Step Examples

### Example 1: Clean Type Hints in Python 3.10+
```python
def calculate_discount(price: float, percent: int = 10) -> float:
    return price * (1 - percent / 100)

def find_user(user_id: int, users: dict[int, str]) -> str | None:
    return users.get(user_id)

print(calculate_discount(100.0, 20))           # 80.0
print(find_user(1, {1: "Sokha", 2: "Dara"}))   # Sokha
```

### Example 2: Running Tasks Concurrently with `asyncio`
```python
import asyncio
import time

async def fetch_data(source: str, delay: float) -> str:
    print(f"Start fetching {source}...")
    await asyncio.sleep(delay)  # Non-blocking wait (like a network call)
    print(f"Finished {source}!")
    return f"Data from {source}"

async def main():
    start = time.perf_counter()

    # Run both tasks concurrently instead of one after another
    results = await asyncio.gather(
        fetch_data("Database", 2.0),
        fetch_data("External API", 2.0),
    )

    elapsed = time.perf_counter() - start
    print(f"Results: {results}")
    print(f"Total time: {elapsed:.2f}s")  # ~2.00s instead of 4.00s!

asyncio.run(main())
```

### Example 3: Async Endpoint in FastAPI
```python
import asyncio
from fastapi import FastAPI

app = FastAPI()

@app.get("/slow-check")
async def slow_check() -> dict[str, str]:
    await asyncio.sleep(1)  # Does not block other incoming requests
    return {"status": "ok"}
```

## Key Keywords & Annotations Quick Reference

| Syntax | Meaning |
| :--- | :--- |
| `x: int = 5` | Type hint for a variable |
| `def fn(a: str) -> bool:` | Parameter `a` is `str`, returns `bool` |
| `str \| None` | Either `str` or `None` (Python 3.10+) |
| `async def fn():` | Declares a coroutine (async function) |
| `await expr` | Pauses this task until `expr` finishes, letting other tasks run |
| `asyncio.gather(a(), b())` | Run multiple coroutines concurrently |

## Common Mistakes / Tips

> **Tip:** Never call blocking functions like `time.sleep(5)` or `requests.get(...)` inside an `async def` function—they freeze the entire event loop! Use `await asyncio.sleep(5)` or an async HTTP client like `httpx.AsyncClient`.

> **Tip:** Python type hints are **not** enforced at runtime by Python itself (though FastAPI/Pydantic *do* enforce them). Use a type checker or VS Code Pylance to get warnings in your editor.

## Mini Exercise
1. Create `async_demo.py`.
2. Write an `async def download_file(name: str, seconds: float) -> str` function that sleeps with `await asyncio.sleep(seconds)` and returns `f"{name} ready"`.
3. In `async def main()`, use `await asyncio.gather(...)` to download 3 files taking `1`, `2`, and `1.5` seconds.
4. Measure total time with `time.perf_counter()` and verify it finishes in ~`2.0s` (not `4.5s`).
