# កម្រិតមធ្យម ០២: Literal Types

```ts
type Role = "admin" | "editor" | "viewer";

function checkAccess(role: Role) {
  if (role === "admin") return true;
  return false;
}
```
