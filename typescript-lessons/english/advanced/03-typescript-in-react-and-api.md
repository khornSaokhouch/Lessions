# Advanced 03: TypeScript in React & API Responses

```tsx
type ApiResponse<T> = {
  data: T;
  error?: string;
};

type ButtonProps = {
  label: string;
  onClick: () => void;
};

export function ActionButton({ label, onClick }: ButtonProps) {
  return <button onClick={onClick}>{label}</button>;
}
```
