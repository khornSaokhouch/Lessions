# កម្រិតមធ្យម ០១: ការអានឯកសារ និង `try/except`

```python
with open("note.txt", "w") as f:
    f.write("សួស្តីពី Python!")

try:
    with open("note.txt", "r") as f:
        print(f.read())
except FileNotFoundError:
    print("រកមិនឃើញឯកសារទេ!")
```
