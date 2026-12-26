# កម្រិតមធ្យម ០៣: `async` / `await` និង `fetch()`

```js
async function loadUsers() {
  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/users");
    const users = await res.json();
    console.log(users.map((u) => u.name));
  } catch (err) {
    console.error("មានបញ្ហា:", err);
  }
}

loadUsers();
```
