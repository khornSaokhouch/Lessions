# Beginner 04: Dictionaries & Sets

## In Simple Words
- A **Dictionary (`dict`)** stores data as **key → value** pairs, just like a real dictionary (word → definition) or a JSON object. Instead of looking things up by position (`0, 1, 2`), you look them up by a meaningful key like `"email"` or `"price"`.
- A **Set (`set`)** is an unordered collection of **unique** items. If you add duplicates, a set automatically removes them!

## Step-by-Step Examples

### Example 1: Creating and Updating a Dictionary
```python
user = {
    "name": "Sokha",
    "role": "developer",
    "level": 1
}

# Access a value safely with .get() (returns None or a default if missing)
print(user["name"])
print(user.get("city", "Phnom Penh"))

# Add or update a key
user["level"] = 2
user["active"] = True

# Loop through keys and values
for key, value in user.items():
    print(f"{key}: {value}")
```

### Example 2: Removing Duplicates with a Set
```python
raw_tags = ["python", "docker", "python", "api", "docker"]

# Convert list -> set to keep only unique values
unique_tags = set(raw_tags)
print("Unique tags:", unique_tags)

# Fast membership check ('in' is super fast on sets!)
if "python" in unique_tags:
    print("Python tag is present!")
```

### Example 3: Set Operations (Intersection & Union)
```python
team_a = {"Python", "Docker", "SQL"}
team_b = {"JavaScript", "Docker", "React"}

# Skills both teams share (intersection)
print("Shared:", team_a & team_b)

# All skills combined (union)
print("All skills:", team_a | team_b)
```

## Lists vs. Dictionaries vs. Sets Quick Reference

| Structure | Syntax | Ordered? | Duplicates? | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **List** | `["a", "b"]` | Yes | Yes | Ordered items, sequences |
| **Dictionary** | `{"a": 1, "b": 2}` | Yes (3.7+) | Keys: No | Key-value records, JSON-like data |
| **Set** | `{"a", "b"}` | No | No | Unique items, fast `in` checks |

## Common Mistakes / Tips

> **Tip:** `{}` creates an **empty dictionary**, NOT an empty set! To create an empty set, always write `set()`.

> **Tip:** Accessing `user["missing_key"]` crashes with a `KeyError` if the key doesn't exist. Use `user.get("missing_key", "default")` whenever a key might be optional.

## Mini Exercise
1. Create `inventory.py`.
2. Create a dictionary `stock = {"apples": 10, "bananas": 5}` and update `"apples"` to `15`, then add `"oranges": 8`.
3. Create a list `orders = ["apples", "bananas", "apples", "oranges", "bananas"]` and use `set(orders)` to print the unique ordered items.
4. Loop over `stock.items()` and print each item and its quantity.
