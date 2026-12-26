# Intermediate 03: pip, Virtual Environments (`venv`) & `requests`

## In Simple Words
Python has a huge ecosystem of third-party packages (for web APIs, AI, data science, etc.) installed using **`pip`**.

If you install packages globally for every project, Project A might need `requests 2.28` while Project B needs `requests 2.32`, causing conflicts. A **virtual environment (`venv`)** creates an isolated Python folder just for your current project, keeping its packages completely separate.

## Step-by-Step Examples

### Example 1: Create & Activate a Virtual Environment (`venv`)
Run these commands inside your project folder:

```bash
# 1. Create a virtual environment folder named '.venv'
python3 -m venv .venv

# 2. Activate it:
# On macOS / Linux:
source .venv/bin/activate
# On Windows (PowerShell):
# .venv\Scripts\Activate.ps1

# Notice (.venv) appears in your terminal prompt!
```

### Example 2: Install Packages & Save `requirements.txt`
```bash
# Install the popular 'requests' library inside .venv
pip install requests

# Save exact installed versions so teammates can reproduce your setup
pip freeze > requirements.txt

# Later, on another machine or in Docker, install everything from the file:
pip install -r requirements.txt
```

### Example 3: Fetch Data from a Web API with `requests`
Create `fetch_api.py` and run it while `.venv` is active:

```python
import requests

url = "https://api.github.com/repos/python/cpython"

try:
    response = requests.get(url, timeout=5)
    response.raise_for_status()  # Raises an error for 4xx/5xx status codes

    data = response.json()
    print("Repo:", data["full_name"])
    print("Stars:", data["stargazers_count"])
except requests.RequestException as err:
    print(f"Network or HTTP error: {err}")
```

## Key Commands Quick Reference

| Command | Purpose |
| :--- | :--- |
| `python3 -m venv .venv` | Create a new virtual environment |
| `source .venv/bin/activate` | Activate `.venv` (macOS/Linux) |
| `deactivate` | Exit the active virtual environment |
| `pip install <pkg>` | Install a package into the active environment |
| `pip freeze > requirements.txt` | Export installed packages to a file |
| `pip install -r requirements.txt` | Install all packages listed in `requirements.txt` |

## Common Mistakes / Tips

> **Tip:** Never commit the `.venv/` folder to Git! Add `.venv/` to `.gitignore` and commit `requirements.txt` instead.

> **Tip:** Always pass `timeout=5` (or similar) to `requests.get(...)`. Without a timeout, a slow or hung server can freeze your Python script forever.

## Mini Exercise
1. Create a folder `api-client` and `cd` into it.
2. Create and activate a virtual environment: `python3 -m venv .venv && source .venv/bin/activate`.
3. Install `requests`: `pip install requests`.
4. Save `requirements.txt`: `pip freeze > requirements.txt`.
5. Run a quick script using `requests.get("https://httpbin.org/json", timeout=5)` and print `.status_code` and `.json()`.
