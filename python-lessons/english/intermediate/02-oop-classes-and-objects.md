# Intermediate 02: Object-Oriented Programming (Classes)

```python
class Task:
    def __init__(self, title):
        self.title = title
        self.done = False

    def complete(self):
        self.done = True

t = Task("Learn Python")
t.complete()
print(t.title, t.done)
```
