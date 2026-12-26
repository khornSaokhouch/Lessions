# កម្រិតដំបូង ០៣: Async / Await និង Error Handling

## 1. ហេតុអ្វីត្រូវប្រើ Async?
ការអានឯកសារ ឬហៅ API ត្រូវការពេលវេលា។ `async` / `await` ជួយឱ្យ Node.js រង់ចាំដោយមិនគាំងកម្មវិធី។

```js
async function getUser() {
  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/users/1");
    const user = await res.json();
    console.log("អ្នកប្រើប្រាស់:", user.name);
  } catch (error) {
    console.error("បរាជ័យ:", error.message);
  }
}

getUser();
```

## លំហាត់អនុវត្ត
សរសេរ `async` function `wait(ms)` ដោយប្រើ `setTimeout` ហើយ `await wait(1000)` មុនពេលបង្ហាញ `"រួចរាល់!"`។
