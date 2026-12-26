# កម្រិតខ្ពស់ ០២: Type Narrowing និង Type Guards

```ts
function printId(id: string | number) {
  if (typeof id === "string") {
    console.log(id.toUpperCase());
  } else {
    console.log(id.toFixed(2));
  }
}
```
