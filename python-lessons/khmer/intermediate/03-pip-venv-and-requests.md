# កម្រិតមធ្យម ០៣: pip, Virtual Environments (`venv`) និង `requests`

## ពន្យល់ឱ្យងាយយល់
Python មានបណ្ណាល័យខាងក្រៅរាប់ម៉ឺន (សម្រាប់ Web APIs, AI, Data Science ។ល។) ដែលដំឡើងតាមរយៈ **`pip`**។

បើអ្នកដំឡើងកញ្ចប់ទាំងអស់នៅកន្លែងរួម (globally) គម្រោង A អាចត្រូវការ `requests 2.28` ចំណែកគម្រោង B ត្រូវការ `requests 2.32` ដែលធ្វើឱ្យប៉ះទង្គិចគ្នា។ **Virtual environment (`venv`)** បង្កើតបរិយាកាស Python ដាច់ដោយឡែកសម្រាប់គម្រោងនីមួយៗ។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: បង្កើត និងបើកប្រើ Virtual Environment (`venv`)
រត់ពាក្យបញ្ជាទាំងនេះក្នុងថតគម្រោងរបស់អ្នក៖

```bash
# 1. បង្កើត virtual environment ឈ្មោះ '.venv'
python3 -m venv .venv

# 2. បើកដំណើរការ (Activate):
# លើ macOS / Linux:
source .venv/bin/activate
# លើ Windows (PowerShell):
# .venv\Scripts\Activate.ps1

# សង្កេតឃើញ (.venv) បង្ហាញនៅខាងមុខ terminal prompt!
```

### ឧទាហរណ៍ទី ២: ដំឡើង Packages និងរក្សាទុក `requirements.txt`
```bash
# ដំឡើង library 'requests' ក្នុង .venv
pip install requests

# រក្សាទុកបញ្ជីកញ្ចប់ និងកំណែជាក់លាក់ទៅក្នុង requirements.txt
pip freeze > requirements.txt

# នៅពេលក្រោយ ឬក្នុង Docker ដំឡើងទាំងអស់ពីឯកសារនេះ៖
pip install -r requirements.txt
```

### ឧទាហរណ៍ទី ៣: ទាញយកទិន្នន័យពី Web API ដោយ `requests`
បង្កើត `fetch_api.py` ហើយរត់ខណៈ `.venv` កំពុងបើក៖

```python
import requests

url = "https://api.github.com/repos/python/cpython"

try:
    response = requests.get(url, timeout=5)
    response.raise_for_status()  # បង្ហាញ error បើ status code ជា 4xx/5xx

    data = response.json()
    print("Repo:", data["full_name"])
    print("Stars:", data["stargazers_count"])
except requests.RequestException as err:
    print(f"កំហុសបណ្តាញ ឬ HTTP: {err}")
```

## តារាងសង្ខេបពាក្យបញ្ជា

| ពាក្យបញ្ជា | មុខងារ |
| :--- | :--- |
| `python3 -m venv .venv` | បង្កើត virtual environment ថ្មី |
| `source .venv/bin/activate` | បើកប្រើ `.venv` (macOS/Linux) |
| `deactivate` | ចាកចេញពី virtual environment |
| `pip install <pkg>` | ដំឡើងកញ្ចប់កម្មវិធីក្នុង environment បច្ចុប្បន្ន |
| `pip freeze > requirements.txt` | រក្សាទុកបញ្ជីកញ្ចប់ដែលបានដំឡើង |
| `pip install -r requirements.txt` | ដំឡើងកញ្ចប់ទាំងអស់ពី `requirements.txt` |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** កុំដាក់ថត `.venv/` ចូលក្នុង Git! សូមបន្ថែម `.venv/` ទៅក្នុង `.gitignore` ហើយដាក់តែ `requirements.txt` ចូល Git។

> **Tip:** តែងតែដាក់ `timeout=5` ក្នុង `requests.get(...)` ដើម្បីកុំឱ្យកម្មវិធីគាំងរង់ចាំរហូត បើ server ខាងក្រៅយឺត ឬគាំង។

## លំហាត់អនុវត្ត
1. បង្កើតថត `api-client` ហើយ `cd` ចូល។
2. បង្កើត និងបើក `.venv`៖ `python3 -m venv .venv && source .venv/bin/activate`។
3. ដំឡើង `requests`៖ `pip install requests`។
4. រក្សាទុក `requirements.txt`៖ `pip freeze > requirements.txt`។
5. រត់កូដសាកល្បង `requests.get("https://httpbin.org/json", timeout=5)` រួចបោះពុម្ព `.status_code` និង `.json()`។
