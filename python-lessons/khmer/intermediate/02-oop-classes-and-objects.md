# កម្រិតមធ្យម ០២: Object-Oriented Programming (Classes)

```python
class Task:
    def __init__(self, title):
        self.title = title
        self.done = False

    def complete(self):
        self.done = True

t = Task("រៀន Python")
t.complete()
print(t.title, t.done)
```
