# Intermediate 01: `interface` vs `type`

```ts
interface User {
  id: number;
  name: string;
}

type Status = "pending" | "done";

type Task = {
  id: number;
  title: string;
  status: Status;
};
```
