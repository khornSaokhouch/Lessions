# Beginner 03: Functions & Lists

## In Simple Words
- A **Function (`def`)** is a reusable mini-program with a name. You give it inputs (parameters), it does some work, and it can `return` a result. Instead of writing the same logic ten times, you write one function and call it whenever you need it.
- A **List (`[...]`)** is an ordered collection of items—like a shopping list. You can add items, remove items, and access any item by its position (index), starting at `0`.

## Step-by-Step Examples

### Example 1: Defining and Calling Functions
```python
# Define a function with a parameter and a default value
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

# Call the function and store the returned value
msg1 = greet("Sophea")
msg2 = greet("Dara", greeting="Welcome")

print(msg1)  # Hello, Sophea!
print(msg2)  # Welcome, Dara!
```

### Example 2: Working with Lists
```python
tasks = ["Learn Python", "Install Docker"]

# Add an item to the end
tasks.append("Build an API")

# Access by index (0 = first item, -1 = last item)
print("First task:", tasks[0])
print("Last task:", tasks[-1])

# Remove a specific item
tasks.remove("Install Docker")

print("Remaining tasks:", tasks)
print("Total count:", len(tasks))
```

### Example 3: Combining Functions, Loops, and Lists
```python
def calculate_average(scores):
    if not scores:
        return 0
    total = sum(scores)
    return total / len(scores)

my_scores = [80, 92, 78, 90]
avg = calculate_average(my_scores)
print(f"Average score: {avg:.1f}")
```

## Key List Methods & Function Concepts Quick Reference

| Syntax | What It Does |
| :--- | :--- |
| `def my_func(x):` | Define a function named `my_func` |
| `return value` | Send a result back to the caller |
| `items[0]` / `items[-1]` | First item / Last item in a list |
| `items.append(x)` | Add `x` to the end of the list |
| `items.pop()` | Remove and return the last item |
| `len(items)` | Get the number of items in the list |
| `items[1:3]` | Slice items from index `1` up to (not including) `3` |

## Common Mistakes / Tips

> **Tip:** `print()` displays text on the screen, whereas `return` gives a value back to your code so you can store it in a variable or pass it to another function. A function without `return` returns `None`.

> **Tip:** Remember that list indices start at **`0`**, not `1`. Trying to access `items[10]` on a 3-item list raises an `IndexError`.

## Mini Exercise
1. Create `shopping.py`.
2. Write a function `add_item(cart, item)` that appends `item` to `cart` and prints `f"Added {item}"`.
3. Create an empty list `my_cart = []`, add 3 items using your function, and print the final list and its `len()`.
4. Run `python3 shopping.py` to test it.
