# កម្រិតដំបូង ០២: Basic Types និង Type Inference

## ពន្យល់ឱ្យងាយយល់

ទិន្នន័យនីមួយៗក្នុងកម្មវិធីមានប្រភេទរបស់វា ដូចជា អក្សរ លេខ ឬ ពិត/មិនពិត។ ក្នុង TypeScript ប្រភេទទាំងនេះត្រូវបានហៅថា **Types**។

អ្នកអាចសរសេរប្រភេទដោយផ្ទាល់ (**Explicit Type**) ឬទុកឱ្យ TypeScript ទាយដោយស្វ័យប្រវត្តិ (**Type Inference**)។ ឧទាហរណ៍ បើអ្នកសរសេរ `let score = 100;` TypeScript ដឹងភ្លាមថា `score` ជា `number` ដោយមិនបាច់សរសេរ `: number` ឡើយ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: ការកំណត់ Type ដោយផ្ទាល់
```ts
// Primitive types: string, number, boolean
const username: string = "Dara";
const price: number = 19.99;
const isLoggedIn: boolean = true;

// ពេលអថេរមាន Type ហើយ អ្នកមិនអាចប្តូរទៅ Type ផ្សេងបានទេ
let points: number = 50;
points = 75;       // ✅ ត្រឹមត្រូវ
// points = "high"; // ❌ កំហុស៖ មិនអាចដាក់ 'string' ចូល 'number' បានទេ
```

### ឧទាហរណ៍ទី ២: Type Inference (ការទាយស្វ័យប្រវត្តិ)
```ts
// TypeScript ទាយប្រភេទដោយស្វ័យប្រវត្តិពីតម្លៃដំបូង
let city = "Phnom Penh"; // ទាយថាជា string
let year = 2026;         // ទាយថាជា number
let isActive = false;    // ទាយថាជា boolean

// city = 123; // ❌ កំហុស៖ មិនអាចដាក់ 'number' ចូល 'string' បានទេ
```

### ឧទាហរណ៍ទី ៣: `any` ទល់នឹង `unknown`
```ts
// ❌ ជៀសវាងប្រើ 'any' — វាបិទការការពាររបស់ TypeScript ទាំងស្រុង
let riskyData: any = "hello";
riskyData = 42;
// riskyData.toUpperCase(); // គ្មានកំហុសក្នុង Editor តែគាំងពេលដំណើរការ!

// ✅ ប្រើ 'unknown' វិញ — បង្ខំឱ្យអ្នកពិនិត្យ Type មុនពេលប្រើ
let safeData: unknown = "hello";
if (typeof safeData === "string") {
  console.log(safeData.toUpperCase()); // ✅ សុវត្ថិភាព! TypeScript ដឹងថាវាជា string នៅទីនេះ
}
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| Type | ការពិពណ៌នា | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| `string` | តម្លៃជាអក្សរ | `"Hello"`, `'TS'`, `` `Hi ${name}` `` |
| `number` | លេខទាំងអស់ (គត់ និងទសភាគ) | `10`, `3.14`, `-5` |
| `boolean` | តម្លៃពិត ឬ មិនពិត | `true`, `false` |
| `null` / `undefined` | តម្លៃទទេ ឬ មិនទាន់កំណត់ | `let x: null = null;` |
| `unknown` | ជំនួស `any` ដោយសុវត្ថិភាព (ត្រូវពិនិត្យមុនប្រើ) | `if (typeof val === "string")` |
| `any` | បិទការពិនិត្យ Type (ប្រើតែពេលចាំបាច់បំផុត) | `let data: any = ...` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** មិនបាច់សរសេរ Type គ្រប់កន្លែងពេកទេ! បើអ្នកផ្តល់តម្លៃភ្លាម (`const count = 0;`) ទុកឱ្យ TypeScript ទាយចុះ។ សរសេរ Type ដោយផ្ទាល់ពេលប្រកាសអថេរទទេ (`let status: string;`) ឬសម្រាប់ Parameter ក្នុងអនុគមន៍។

> **គន្លឹះ៖** កុំប្រើ `any` ដើម្បីបំបាត់បន្ទាត់ក្រហម។ ការប្រើ `unknown` បូកនឹង `typeof` ជួយការពារកម្មវិធីពីការគាំង។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `basics.ts`។
2. ប្រកាសអថេរ ៣ ដោយប្រើ **Type Inference**៖ `courseTitle` (អក្សរ), `totalLessons` (លេខ), និង `isPublished` (boolean)។
3. ប្រកាសអថេរ `certificateId` ដោយកំណត់ Type ផ្ទាល់ `string | null` រួចដាក់តម្លៃ `null`។
4. បង្កើតអថេរ `userInput: unknown = "typescript"` រួចប្រើ `if (typeof userInput === "string")` ដើម្បីបោះពុម្ពប្រវែងរបស់វា (`userInput.length`)។
5. បម្លែងដោយ `npx tsc basics.ts` ហើយពិនិត្យថាគ្មានកំហុស។
