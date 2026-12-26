# Beginner 01: Python Setup & Variables

## In Simple Words
Think of a **variable** as a labeled storage box. You put a value inside (like a name, a number, or a true/false flag) and stick a label on the front so you can use or update it later. Python is famous for being readable—you don't need semicolons (`;`) or type declarations to create variables.

## Step-by-Step Examples

### Example 1: Check Python and Run Your First Script
First, verify Python 3 is installed in your terminal:

```bash
# Check installed Python version
python3 --version
```

Create a file called `hello.py`:

```python
# Store text (string), whole number (int), and true/false (bool)
name = "Alex"
age = 22
is_student = True

# f-strings let you insert variables directly inside { }
print(f"Hello, {name}! You are {age} years old.")
print(f"Student status: {is_student}")
```

Run it from your terminal:

```bash
python3 hello.py
```

### Example 2: Basic Data Types & Math
Python handles integers (`int`), decimals (`float`), text (`str`), and booleans (`bool`) automatically.

```python
price = 12.50       # float (decimal number)
quantity = 3        # int (whole number)
item = "Coffee"     # str (text)

total = price * quantity
print(f"{quantity}x {item} = ${total:.2f}")  # .2f formats to 2 decimal places
```

### Example 3: Getting Input & Converting Types
`input()` always gives you text (`str`), so convert it with `int()` or `float()` when doing math.

```python
# Ask the user for their birth year
birth_year_text = input("Enter your birth year: ")
birth_year = int(birth_year_text)  # Convert string -> integer

current_year = 2026
age = current_year - birth_year
print(f"You are approximately {age} years old.")
```

## Key Data Types Quick Reference

| Type | Example | Description |
| :--- | :--- | :--- |
| `str` | `"Hello"`, `'Python'` | Text wrapped in single or double quotes |
| `int` | `42`, `-7`, `0` | Whole numbers without decimals |
| `float` | `3.14`, `12.50` | Numbers with decimal points |
| `bool` | `True`, `False` | Logical truth values (capital `T` and `F`) |

## Common Mistakes / Tips

> **Tip:** Variable names are **case-sensitive** (`age` and `Age` are two different variables). Use `snake_case` (lowercase with underscores, like `user_name`) for Python variables.

> **Tip:** You cannot add a string and a number directly (`"Age: " + 22` raises a `TypeError`). Use an f-string `f"Age: {22}"` instead—it's cleaner and safer.

## Mini Exercise
1. Create a file named `profile.py`.
2. Define variables for your `name` (str), `favorite_number` (int), and `learning_python` (bool).
3. Use an f-string to print a sentence introducing yourself and showing `favorite_number * 2`.
4. Run `python3 profile.py` in your terminal to see the output.
