# Beginner 04: Arrays & Objects

## In Simple Words
When you have a **list** of items (like fruits or scores), you store them in an **Array** (`[ ]`). When you have **one thing with multiple properties** (like a user with a name, age, and email), you store it in an **Object** (`{ }`). Together, arrays and objects are how almost all real-world data is structured in JavaScript.

---

## Step-by-Step Code Examples

### 1. Working with Arrays (`[ ]`)
Arrays are ordered lists. Remember: JavaScript starts counting at **index `0`**!

```js
const fruits = ["Apple", "Banana", "Mango"];

console.log(fruits[0]); // "Apple" (first item)
console.log(fruits.length); // 3

// Add to the end and remove from the end
fruits.push("Orange");  // ["Apple", "Banana", "Mango", "Orange"]
fruits.pop();           // Removes "Orange"

// Loop through every item
for (const fruit of fruits) {
  console.log(fruit);
}
```

### 2. Working with Objects (`{ }`)
Objects store data as `key: value` pairs. Access values using dot notation (`.`):

```js
const user = {
  name: "Vanna",
  age: 22,
  isMember: true,
};

console.log(user.name); // "Vanna"

// Update an existing property & add a new one
user.age = 23;
user.city = "Phnom Penh";

console.log(user);
```

### 3. Arrays of Objects (Real-World Data)
APIs and databases almost always return an **array of objects**:

```js
const students = [
  { name: "Dara", score: 88 },
  { name: "Sophea", score: 95 },
];

console.log(students[1].name); // "Sophea"
```

---

## Quick Reference: Arrays vs. Objects

| Feature | Array `[ ]` | Object `{ }` |
| :--- | :--- | :--- |
| **Purpose** | Ordered list of items | Single entity with named properties |
| **Access item** | `arr[0]` (by index) | `obj.key` or `obj["key"]` |
| **Size** | `arr.length` | `Object.keys(obj).length` |
| **Common methods** | `.push()`, `.pop()`, `.includes()` | `Object.keys()`, `Object.values()` |

---

## Common Mistakes & Tips

> **Tip:** Array indexes start at **`0`**, not `1`! The last item in an array is always `arr[arr.length - 1]`.

> **Tip:** Even when an array or object is declared with `const`, you can still modify its contents (e.g., `fruits.push("Kiwi")` or `user.age = 24`). `const` only prevents reassigning the variable itself (`fruits = []`).

> **Tip:** Use **destructuring** to pull values out cleanly: `const { name, age } = user;` creates `name` and `age` variables in one line!

---

## Mini Exercise
Create a mini product catalog:
1. Create an object `phone` with `brand`, `model`, `price`, and `inStock: true`.
2. Update `phone.price` to a discounted price.
3. Create an array `cart` containing 2 product objects (each with `name` and `price`).
4. Use a `for...of` loop to print each product's `name` and `price` from `cart`.
