# កម្រិតខ្ពស់ ០៣: TypeScript ក្នុង React និង API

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
