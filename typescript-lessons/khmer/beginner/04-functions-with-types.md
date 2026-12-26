# កម្រិតដំបូង ០៤: អនុគមន៍ជាមួយ Types (Functions with Types)

## ពន្យល់ឱ្យងាយយល់

អនុគមន៍ (Functions) គឺជាផ្នែកសំខាន់នៃកម្មវិធី—ពួកវាទទួលទិន្នន័យចូល (Inputs) ដំណើរការ ហើយត្រឡប់លទ្ធផលចេញ (Output)។ ជាមួយ TypeScript អ្នកអាចកំណត់ **ប្រភេទទិន្នន័យចូល** (Parameters) និង **ប្រភេទលទ្ធផលត្រឡប់** (Return Type)។

វាដូចជាកិច្ចសន្យាមួយ៖ អ្នកណាហៅប្រើអនុគមន៍នេះ ដឹងច្បាស់ថាត្រូវបញ្ចូលអ្វី ហើយ TypeScript នឹងព្រមានបើអ្នកត្រឡប់ទិន្នន័យខុសប្រភេទ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: Parameters និង Return Types
```ts
// Parameter ទាំងពីរជា number ហើយលទ្ធផលត្រូវតែជា number
function add(a: number, b: number): number {
  return a + b;
}

const sum = add(5, 10); // ✅ 15
// add("5", 10);        // ❌ កំហុស៖ 'string' មិនអាចដាក់ជំនួស 'number' បានទេ
```

### ឧទាហរណ៍ទី ២: Optional និង Default Parameters
```ts
// 'greeting' មានតម្លៃដើម (default); 'title' ជា optional (?)
function formatWelcome(
  name: string,
  greeting: string = "សួស្តី",
  title?: string
): string {
  if (title) {
    return `${greeting}, ${title} ${name}!`;
  }
  return `${greeting}, ${name}!`;
}

console.log(formatWelcome("Bopha"));                 // "សួស្តី, Bopha!"
console.log(formatWelcome("Bopha", "ជម្រាបសួរ", "កញ្ញា")); // "ជម្រាបសួរ, កញ្ញា Bopha!"
```

### ឧទាហរណ៍ទី ៣: Arrow Functions និង `void` Return Type
```ts
// ប្រើ 'void' ពេលអនុគមន៍មិនត្រឡប់តម្លៃអ្វីទាំងអស់ (ឧ. គ្រាន់តែ log)
const logMessage = (message: string): void => {
  console.log(`[LOG]: ${message}`);
};

logMessage("Server started");
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| មុខងារ | ទម្រង់សរសេរ | គោលបំណង |
| :--- | :--- | :--- |
| **Typed Parameter** | `(name: string)` | កំណត់ប្រភេទទិន្នន័យដែលបញ្ចូល |
| **Return Type** | `(...): boolean` | កំណត់ប្រភេទទិន្នន័យដែលត្រឡប់ |
| **`void` Return** | `(...): void` | បញ្ជាក់ថាអនុគមន៍មិនត្រឡប់តម្លៃ |
| **Optional Param** | `(note?: string)` | អាចមិនបញ្ចូលតម្លៃបាន (`undefined`) |
| **Default Param** | `(tax: number = 0.1)` | ប្រើតម្លៃដើមបើមិនបានបញ្ចូល |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** Optional parameters (`param?: string`) ត្រូវតែនៅ **ខាងក្រោយ** required parameters។ ការសរសេរ `function test(a?: string, b: number)` នឹងបង្កកំហុស!

> **គន្លឹះ៖** ទោះបី TypeScript អាចទាយ Return Type បានក៏ដោយ ការសរសេរ Return Type ដោយផ្ទាល់លើអនុគមន៍សំខាន់ៗគឺជាទម្លាប់ល្អ ព្រោះវាការពារការ `return` ខុសដោយចៃដន្យ។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `functions.ts`។
2. សរសេរអនុគមន៍ `calculateDiscount(price: number, discountPercent: number = 10): number` ដែលគណនាតម្លៃក្រោយបញ្ចុះតម្លៃ។
3. សរសេរ Arrow function `printReceipt(item: string, finalPrice: number): void` ដែលបោះពុម្ព `"Item: <item> | Final Price: $<finalPrice>"`។
4. ហៅប្រើ `calculateDiscount(100)` និង `calculateDiscount(100, 25)` រួចបញ្ជូនទៅ `printReceipt`។
5. បម្លែង និងដំណើរការ `npx tsc functions.ts && node functions.js`។
