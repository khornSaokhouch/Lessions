# កម្រិតមធ្យម ០៣: Virtual Environments (`venv`), `pip` និង `requests`

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install requests
```
```python
import requests
res = requests.get("https://jsonplaceholder.typicode.com/users/1")
print(res.json()["name"])
```
