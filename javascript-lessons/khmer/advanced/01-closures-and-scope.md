# កម្រិតខ្ពស់ ០១: Closures និង Scope

**Closure** កើតឡើងពេលអនុគមន៍ខាងក្នុងចងចាំអថេរពីអនុគមន៍ខាងក្រៅ៖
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
