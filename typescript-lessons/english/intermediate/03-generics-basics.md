# Intermediate 03: Generics Basics (`<T>`)

Generics let you write reusable functions/types that work with any data type:
```ts
function wrapInArray<T>(item: T): T[] {
  return [item];
}

const nums = wrapInArray(42);       // number[]
const strs = wrapInArray("hello");  // string[]
```
