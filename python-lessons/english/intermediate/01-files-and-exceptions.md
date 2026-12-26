# Intermediate 01: Reading Files & Error Handling (`try/except`)

```python
with open("note.txt", "w") as f:
    f.write("Hello from Python!")

try:
    with open("note.txt", "r") as f:
        print(f.read())
except FileNotFoundError:
    print("File not found!")
```
