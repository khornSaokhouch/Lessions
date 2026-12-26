# កម្រិតខ្ពស់ ០១: Utility Types (`Partial`, `Pick`, `Omit`)

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

type UserUpdate = Partial<User>;          // គ្រប់ field ជា optional
type UserPreview = Pick<User, "id" | "name">;
type NewUser = Omit<User, "id">;          // គ្រប់យ៉ាងលើកលែង id
```
