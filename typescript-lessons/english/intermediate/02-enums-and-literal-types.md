# Intermediate 02: Literal Types & `as const`

```ts
type Role = "admin" | "editor" | "viewer";

function checkAccess(role: Role) {
  if (role === "admin") return true;
  return false;
}
```
