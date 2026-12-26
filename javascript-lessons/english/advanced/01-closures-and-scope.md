# Advanced 01: Closures & Scope

A **closure** happens when an inner function remembers variables from its outer function:
```js
function createCounter() {
  let count = 0;
  return () => {
    count++;
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```
