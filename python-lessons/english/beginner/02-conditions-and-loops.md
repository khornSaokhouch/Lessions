# Beginner 02: Conditions & Loops

## In Simple Words
Programs need to make decisions and repeat tasks:
- **Conditions (`if` / `elif` / `else`)** let your code choose different paths depending on a test—like *"If it's raining, bring an umbrella; otherwise, wear sunglasses."*
- **Loops (`for` / `while`)** repeat a block of code automatically so you don't have to copy-paste the same line 100 times.

Python uses **indentation** (4 spaces) to know which lines belong inside an `if` or a loop.

## Step-by-Step Examples

### Example 1: Making Decisions with `if`, `elif`, `else`
```python
score = 85

if score >= 90:
    print("Grade: A (Excellent!)")
elif score >= 80:
    print("Grade: B (Great job!)")
elif score >= 70:
    print("Grade: C (Good)")
else:
    print("Grade: Keep practicing!")
```

### Example 2: Repeating with a `for` Loop
Use `for` when you know how many times to loop or want to go through each item in a sequence.

```python
# Loop through a list of fruits
fruits = ["apple", "banana", "mango"]
for fruit in fruits:
    print(f"I like {fruit}")

# Loop from 1 to 5 using range(start, stop) -> stop is exclusive!
for num in range(1, 6):
    print(f"Count: {num}")
```

### Example 3: Repeating Until a Condition Changes (`while` Loop)
Use `while` when you want to keep looping until something happens (like a countdown or user typing `"quit"`).

```python
countdown = 3
while countdown > 0:
    print(f"Launching in {countdown}...")
    countdown -= 1  # Same as: countdown = countdown - 1

print("Liftoff!")
```

## Key Operators & Keywords Quick Reference

| Keyword / Operator | Meaning |
| :--- | :--- |
| `==`, `!=` | Equal to, Not equal to |
| `>`, `<`, `>=`, `<=` | Greater/less than (or equal) |
| `and`, `or`, `not` | Combine or invert boolean conditions |
| `range(5)` | Generates `0, 1, 2, 3, 4` (5 numbers starting at 0) |
| `break` | Exit the loop immediately |
| `continue` | Skip the rest of the current iteration and move to the next |

## Common Mistakes / Tips

> **Tip:** Use `==` to **compare** two values, and `=` to **assign** a variable. Writing `if x = 5:` is a syntax error in Python.

> **Tip:** Always make sure a `while` loop has a way to end (like `countdown -= 1` or `break`), otherwise you'll create an **infinite loop**! (Press `Ctrl+C` in the terminal to stop one.)

## Mini Exercise
1. Create a file `fizz_check.py`.
2. Write a `for` loop from `1` to `15` using `range(1, 16)`.
3. For each number:
   - If divisible by both `3` and `5` (`num % 3 == 0 and num % 5 == 0`), print `"FizzBuzz"`.
   - Else if divisible by `3`, print `"Fizz"`.
   - Else if divisible by `5`, print `"Buzz"`.
   - Otherwise, print the number itself.
4. Run `python3 fizz_check.py` and verify the output!
