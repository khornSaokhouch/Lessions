# Advanced 01: Utility Types (`Partial`, `Pick`, `Omit`)

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

type UserUpdate = Partial<User>;          // All fields optional
type UserPreview = Pick<User, "id" | "name">;
type NewUser = Omit<User, "id">;          // Everything except id
```
