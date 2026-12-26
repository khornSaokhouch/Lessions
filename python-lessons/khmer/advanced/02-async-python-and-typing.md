# កម្រិតខ្ពស់ ០២: Async Python និង Type Hints

```python
import asyncio

async def fetch_data(name: str) -> str:
    await asyncio.sleep(1)
    return f"ទិន្នន័យសម្រាប់ {name}"

asyncio.run(fetch_data("Alex"))
```
