# Advanced 02: Async Python & Type Hints

```python
import asyncio

async def fetch_data(name: str) -> str:
    await asyncio.sleep(1)
    return f"Data for {name}"

asyncio.run(fetch_data("Alex"))
```
