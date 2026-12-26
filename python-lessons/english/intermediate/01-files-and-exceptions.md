# Intermediate 01: Files & Exceptions

## In Simple Words
1. **File Handling (`with open(...)`)**: Lets your program save data to disk (like `.txt` or `.json` files) and read it back later, so data isn't lost when the script finishes.
2. **Exceptions (`try / except`)**: Things go wrong in real life—a file might be missing, a user might type `"abc"` instead of a number, or the network might drop. `try / except` lets you catch errors gracefully instead of letting your program crash.

## Step-by-Step Examples

### Example 1: Reading and Writing Text Files Safely
Always use `with open(...)`—it automatically closes the file even if an error occurs.

```python
# Write text to a file ("w" overwrites, "a" appends)
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("Line 1: Learn Python\n")
    f.write("Line 2: Learn Docker\n")

# Read the file back ("r" = read mode)
with open("notes.txt", "r", encoding="utf-8") as f:
    content = f.read()
    print(content)
```

### Example 2: Saving and Loading JSON Data
JSON is the standard format for APIs and config files. Python's built-in `json` module handles it effortlessly.

```python
import json

user_data = {"name": "Vanna", "skills": ["Python", "FastAPI"], "active": True}

# Save dictionary to a JSON file
with open("user.json", "w", encoding="utf-8") as f:
    json.dump(user_data, f, indent=2)

# Load JSON back into a Python dictionary
with open("user.json", "r", encoding="utf-8") as f:
    loaded = json.load(f)
    print("Loaded user:", loaded["name"])
```

### Example 3: Handling Errors with `try / except`
```python
try:
    num = int(input("Enter a number to divide 100 by: "))
    result = 100 / num
    print(f"Result: {result}")
except ValueError:
    print("Oops! That wasn't a valid whole number.")
except ZeroDivisionError:
    print("Cannot divide by zero!")
except FileNotFoundError as err:
    print(f"File error: {err}")
```

## File Modes & Exception Blocks Quick Reference

| Mode / Keyword | Purpose |
| :--- | :--- |
| `"r"` | Read (default; fails if file doesn't exist) |
| `"w"` | Write (creates file or **overwrites** existing content) |
| `"a"` | Append (adds to the end without erasing existing content) |
| `try:` | Code that might raise an error |
| `except SomeError:` | Runs only if `SomeError` happens |
| `finally:` | Runs **always** at the end, error or not |

## Common Mistakes / Tips

> **Tip:** Never use a bare `except:` without specifying an exception type—it hides bugs (even `Ctrl+C`!). Catch specific exceptions like `ValueError`, `FileNotFoundError`, or `Exception as e`.

> **Tip:** Always pass `encoding="utf-8"` when opening text/JSON files so Khmer or other Unicode characters never get corrupted on Windows.

## Mini Exercise
1. Create `safe_reader.py`.
2. Write a `try / except FileNotFoundError` block that tries to open `"missing.txt"` in `"r"` mode.
3. In the `except` block, print `"File not found, creating it now..."` and create `"missing.txt"` using `"w"` mode with `"Default content\n"`.
4. Run `python3 safe_reader.py` twice: notice the first run creates the file, and the second run reads it cleanly!
