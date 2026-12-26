# កម្រិតមធ្យម ០២: OOP — Classes និង Objects

## ពន្យល់ឱ្យងាយយល់
**Object-Oriented Programming (OOP)** គឺជាវិធីរៀបចំកូដតាមគំរូរបស់ពិភពពិត៖
- **Class** គឺជាគម្រូដើម (ដូចជាប្លង់ឡាន ឬគម្រូ `User`)។
- **Object** (instance) គឺជាវត្ថុពិតដែលបង្កើតចេញពីគម្រូនោះ (ដូចជាឡាន Toyota ពណ៌ក្រហមរបស់អ្នក ឬគណនីរបស់ Dara)។

Class វេចខ្ចប់ **ទិន្នន័យ** (attributes ដូចជា `name`, `balance`) និង **សកម្មភាព** (methods ដូចជា `deposit()`, `withdraw()`) នៅកន្លែងតែមួយ។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: បង្កើត Class ជាមួយ `__init__` និង Methods
```python
class BankAccount:
    # __init__ ដំណើរការស្វ័យប្រវត្តិពេលបង្កើត object ថ្មី
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        if amount > 0:
            self.balance += amount
            print(f"{self.owner} ដាក់ប្រាក់ ${amount}។ សមតុល្យថ្មី: ${self.balance}")

    def withdraw(self, amount):
        if amount > self.balance:
            print("សមតុល្យមិនគ្រប់គ្រាន់!")
        else:
            self.balance -= amount
            print(f"{self.owner} ដកប្រាក់ ${amount}។ នៅសល់: ${self.balance}")

# បង្កើត objects ពីរដាច់ដោយឡែកពី class តែមួយ
acc1 = BankAccount("Sophea", 100)
acc2 = BankAccount("Dara")

acc1.deposit(50)
acc1.withdraw(30)
acc2.withdraw(10)  # សមតុល្យមិនគ្រប់គ្រាន់!
```

### ឧទាហរណ៍ទី ២: Inheritance (ការទទួលមរតកពី Class មេ)
Class កូនអាចទទួលយកលក្ខណៈទាំងអស់ពី Class មេ ហើយបន្ថែមមុខងារផ្ទាល់ខ្លួន។

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."

class Dog(Animal):
    def speak(self):
        return f"{self.name} ព្រុស: Woof!"

dog = Dog("Buddy")
print(dog.speak())  # Buddy ព្រុស: Woof!
```

### ឧទាហរណ៍ទី ៣: កំណត់ទម្រង់បង្ហាញដោយ `__str__`
```python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price

    def __str__(self):
        return f"Product({self.name}, ${self.price:.2f})"

p = Product("Keyboard", 45.5)
print(p)  # ហៅ __str__ -> Product(Keyboard, $45.50)
```

## តារាងសង្ខេបពាក្យបច្ចេកទេស OOP

| ពាក្យ | អត្ថន័យ |
| :--- | :--- |
| `class MyClass:` | បង្កើតគម្រូ Class ថ្មី |
| `self` | សំដៅលើ object បច្ចុប្បន្ននៅក្នុង method |
| `__init__` | Constructor ដែលរត់ពេលបង្កើត object |
| **Attribute** | អថេរដែលភ្ជាប់ជាមួយ object (ឧ. `self.balance`) |
| **Method** | Function ដែលសរសេរនៅក្នុង class |
| **Inheritance** | `class Child(Parent):` ប្រើឡើងវិញនូវ attributes និង methods របស់ `Parent` |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** រាល់ instance method ក្នុង class ត្រូវតែមាន `self` ជា parameter ទីមួយ (`def deposit(self, amount):`)។ Python បញ្ជូន `self` ដោយស្វ័យប្រវត្តិពេលអ្នកហៅ `acc1.deposit(50)`។

> **Tip:** កុំធ្វើឱ្យកូដសាមញ្ញក្លាយជាស្មុគស្មាញដោយប្រើ class បើ function ធម្មតា និង dictionary អាចដោះស្រាយបានយ៉ាងស្អាត។ ប្រើ class នៅពេលមានទិន្នន័យ និងសកម្មភាពដែលត្រូវនៅជាមួយគ្នា។

## លំហាត់អនុវត្ត
1. បង្កើត `todo_class.py`។
2. បង្កើត class `TodoItem` ដែលមាន `__init__(self, title)` កំណត់ `self.title = title` និង `self.done = False`។
3. បន្ថែម method `mark_done(self)` ដែលកំណត់ `self.done = True`។
4. បន្ថែម `__str__(self)` ដើម្បីឱ្យពេល `print` បង្ហាញ `"[x] Title"` បើរួចរាល់ ឬ `"[ ] Title"` បើមិនទាន់រួច។
5. បង្កើតកិច្ចការ ២ ដាក់មួយជារួចរាល់ ហើយបោះពុម្ពទាំងពីរ!
