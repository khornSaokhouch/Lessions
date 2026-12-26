# កម្រិតមធ្យម ០២: Array Methods (`map`, `filter`, `reduce`)

```js
const prices = [10, 25, 40, 5];

const doubled = prices.map((p) => p * 2);            // [20, 50, 80, 10]
const expensive = prices.filter((p) => p >= 20);     // [25, 40]
const total = prices.reduce((sum, p) => sum + p, 0); // 80
```
