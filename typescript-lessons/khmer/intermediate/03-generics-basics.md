# កម្រិតមធ្យម ០៣: មូលដ្ឋាន Generics (`<T>`)

Generics ជួយឱ្យអ្នកសរសេរអនុគមន៍ដែលប្រើបានជាមួយគ្រប់ប្រភេទទិន្នន័យ៖
```ts
function wrapInArray<T>(item: T): T[] {
  return [item];
}

const nums = wrapInArray(42);       // number[]
const strs = wrapInArray("hello");  // string[]
```
