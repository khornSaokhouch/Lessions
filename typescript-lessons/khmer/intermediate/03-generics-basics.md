# កម្រិតមធ្យម ០៣: មូលដ្ឋានគ្រឹះ Generics

## ពន្យល់ឱ្យងាយយល់

ស្រមៃដល់ **ប្រអប់ដឹកជញ្ជូន**៖ ប្រអប់មិនខ្វល់ថាអ្នកដាក់ស្បែកជើង សៀវភៅ ឬកុំព្យូទ័រនៅខាងក្នុងទេ—វាវេចខ្ចប់អ្វីដែលអ្នកដាក់ចូលដោយសុវត្ថិភាព។ **Generics** (`<T>`) គឺដូចជាប្រអប់ប្រើឡើងវិញបានសម្រាប់អនុគមន៍ និង Types របស់អ្នក។

បើគ្មាន Generics អ្នកត្រូវសរសេរអនុគមន៍ដដែលៗ (`getFirstString`, `getFirstNumber`) ឬបាត់បង់ Type safety ដោយប្រើ `any`។ Generics អនុញ្ញាតឱ្យអ្នកសរសេរកូដតែម្តង ដែល **ចងចាំ Type ពិតប្រាកដ** ដែលអ្នកបានបញ្ជូនចូល។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: Generic Function
```ts
// <T> គឺជាតំណាង Type។ TypeScript បំពេញវាដោយផ្អែកលើអ្វីដែលអ្នកបញ្ចូល!
function getFirstItem<T>(items: T[]): T | undefined {
  return items[0];
}

const firstNum = getFirstItem([10, 20, 30]);       // ទាយថាជា number | undefined
const firstWord = getFirstItem(["a", "b", "c"]);   // ទាយថាជា string | undefined
```

### ឧទាហរណ៍ទី ២: Generic Interface (ល្អបំផុតសម្រាប់ API Responses)
```ts
// ខ្ចប់ទិន្នន័យគ្រប់ប្រភេទក្នុងទម្រង់ API Response ស្តង់ដារ
interface ApiResponse<T> {
  success: boolean;
  data: T;
  error?: string;
}

interface Book {
  title: string;
  pages: number;
}

const bookResponse: ApiResponse<Book> = {
  success: true,
  data: { title: "Clean Code", pages: 464 },
};
```

### ឧទាហរណ៍ទី ៣: Generic Constraints (`extends`)
```ts
// កំណត់លក្ខខណ្ឌឱ្យ <T> ត្រូវតែមាន property 'length'
function logLength<T extends { length: number }>(item: T): number {
  console.log(`ប្រវែងគឺ៖ ${item.length}`);
  return item.length;
}

logLength("Hello");       // ✅ string មាន .length
logLength([1, 2, 3, 4]);  // ✅ array មាន .length
// logLength(123);        // ❌ កំហុស៖ number មិនមាន property 'length' ទេ
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| គោលគំនិត | ទម្រង់សរសេរ | មុខងារ |
| :--- | :--- | :--- |
| **Type Parameter** | `<T>` | តំណាងឱ្យ Type ដែលផ្តល់ឱ្យពេលប្រើ |
| **Multiple Generics** | `<K, V>` | ប្រើច្រើនតំណាង (ឧ. Key និង Value) |
| **Constraint** | `<T extends Base>` | តម្រូវឱ្យ `T` មានលក្ខណៈយ៉ាងតិចដូច `Base` |
| **Default Generic** | `<T = string>` | ប្រើ `string` បើអ្នកហៅមិនបានបញ្ជាក់ `T` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** អ្នកមិនបាច់សរសេរ `<string>` រាល់ពេលហៅ Generic function (`getFirstItem<string>(["a"])`) ទេ។ TypeScript ជាធម្មតា **ទាយ** `T` ដោយស្វ័យប្រវត្តិពីទិន្នន័យដែលអ្នកបញ្ចូល!

> **គន្លឹះ៖** ប្រើឈ្មោះច្បាស់លាស់ពេលមាន Generic ច្រើន៖ `T` (Type) សម្រាប់មួយ, `TData` / `TError` សម្រាប់ API, ឬ `K` / `V` សម្រាប់ Key/Value។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `generics.ts`។
2. សរសេរ Generic function `wrapInArray<T>(value: T): T[]` ដែលទទួលតម្លៃអ្វីក៏បាន ហើយត្រឡប់ជា Array មាន ១ ធាតុ (`[value]`)។
3. បង្កើត Generic interface `PaginatedList<T>` ដែលមាន `items: T[]`, `total: number`, និង `page: number`។
4. ប្រើ `PaginatedList<{ id: number; name: string }>` ដើម្បីបង្កើតបញ្ជីអ្នកប្រើ ២ នាក់។
5. Compile និងពិនិត្យថាគ្មានកំហុស TypeScript។
