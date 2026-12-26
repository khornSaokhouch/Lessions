# Intermediate 02: OOP — Classes & Objects

## In Simple Words
**Object-Oriented Programming (OOP)** is a way of organizing code around real-world "things":
- A **Class** is a blueprint (like a car design or a `User` template).
- An **Object** (instance) is a concrete thing built from that blueprint (like *your* red Toyota or *Dara's* user account).

Classes bundle **data** (attributes like `name`, `balance`) and **actions** (methods like `deposit()`, `withdraw()`) together in one clean place.

## Step-by-Step Examples

### Example 1: Defining a Class with `__init__` and Methods
```python
class BankAccount:
    # __init__ runs automatically when you create a new object
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        if amount > 0:
            self.balance += amount
            print(f"{self.owner} deposited ${amount}. New balance: ${self.balance}")

    def withdraw(self, amount):
        if amount > self.balance:
            print("Insufficient funds!")
        else:
            self.balance -= amount
            print(f"{self.owner} withdrew ${amount}. Remaining: ${self.balance}")

# Create two independent objects from the same class
acc1 = BankAccount("Sophea", 100)
acc2 = BankAccount("Dara")

acc1.deposit(50)
acc1.withdraw(30)
acc2.withdraw(10)  # Insufficient funds!
```

### Example 2: Inheritance (Reusing & Extending a Class)
A child class can inherit everything from a parent class and add its own features.

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."

class Dog(Animal):
    def speak(self):
        return f"{self.name} says Woof!"

dog = Dog("Buddy")
print(dog.speak())  # Buddy says Woof!
```

### Example 3: Clean String Representation with `__str__`
```python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price

    def __str__(self):
        return f"Product({self.name}, ${self.price:.2f})"

p = Product("Keyboard", 45.5)
print(p)  # Calls __str__ -> Product(Keyboard, $45.50)
```

## Key OOP Terms Quick Reference

| Term | Meaning |
| :--- | :--- |
| `class MyClass:` | Defines a new blueprint/class |
| `self` | Refers to the current object instance inside a method |
| `__init__` | Constructor method called when creating an object |
| **Attribute** | A variable attached to an object (e.g., `self.balance`) |
| **Method** | A function defined inside a class |
| **Inheritance** | `class Child(Parent):` reuses `Parent` attributes & methods |

## Common Mistakes / Tips

> **Tip:** Every instance method inside a class must have `self` as its first parameter (`def deposit(self, amount):`). Python passes `self` automatically when you call `acc1.deposit(50)`.

> **Tip:** Don't overcomplicate simple scripts with classes—if a plain function and a dictionary do the job clearly, keep it simple! Use classes when you have state + behavior that belong together.

## Mini Exercise
1. Create `todo_class.py`.
2. Define a `TodoItem` class with `__init__(self, title)` that sets `self.title = title` and `self.done = False`.
3. Add a method `mark_done(self)` that sets `self.done = True`.
4. Add `__str__(self)` so printing a `TodoItem` shows `"[x] Title"` if done, or `"[ ] Title"` if not.
5. Create 2 tasks, mark one as done, and print both!
