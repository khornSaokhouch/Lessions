# កម្រិតខ្ពស់ ០២: Type Narrowing និង Type Guards

## ពន្យល់ឱ្យងាយយល់

ពេលអថេរមួយមាន Union Type ដូចជា `string | number` ឬ `Success | Error` TypeScript មិនអនុញ្ញាតឱ្យអ្នកហៅ `.toUpperCase()` ដោយផ្ទាល់ទេ ព្រោះវាអាចជាលេខ។

**Type Narrowing** គឺជាដំណើរការបង្ហាញប្រាប់ TypeScript ឱ្យច្បាស់ថា តម្លៃនោះជាប្រភេទជាក់លាក់ណាមួយនៅក្នុង `if` block។ ពេលបង្រួមប្រភេទរួច TypeScript នឹងបើក Autocomplete និង Type safety ពេញលេញសម្រាប់ផ្នែកនោះ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: Narrowing តាម `typeof`, `in`, `instanceof`
```ts
function formatInput(value: string | number): string {
  if (typeof value === "string") {
    // TypeScript ដឹងថា 'value' គឺជា string នៅទីនេះ
    return value.trim().toUpperCase();
  }
  // TypeScript ដឹងថា 'value' ត្រូវតែជា number នៅទីនេះ
  return value.toFixed(2);
}
```

### ឧទាហរណ៍ទី ២: Discriminated Unions (លំនាំស្អាតបំផុត)
```ts
// ដាក់ property ដូចគ្នាមួយ (ដូចជា 'status' ឬ 'type') លើគ្រប់ជម្រើស
type ApiResult =
  | { status: "success"; data: string[] }
  | { status: "error"; message: string };

function handleResult(result: ApiResult): void {
  if (result.status === "success") {
    console.log("ទិន្នន័យ៖", result.data.join(", ")); // ✅ មាន 'data' នៅទីនេះ
  } else {
    console.error("បរាជ័យ៖", result.message);         // ✅ មាន 'message' នៅទីនេះ
  }
}
```

### ឧទាហរណ៍ទី ៣: Custom Type Guard (`is` Predicate)
```ts
interface Dog { bark: () => void; }
interface Cat { meow: () => void; }

// 'pet is Dog' ប្រាប់ TypeScript ថា បើត្រឡប់ true សូមចាត់ទុក 'pet' ជា Dog
function isDog(pet: Dog | Cat): pet is Dog {
  return "bark" in pet;
}

function makeSound(pet: Dog | Cat): void {
  if (isDog(pet)) {
    pet.bark(); // ✅ បង្រួមទៅជា Dog
  } else {
    pet.meow(); // ✅ បង្រួមទៅជា Cat
  }
}
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| វិធី Narrowing | ពិនិត្យអ្វី? | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| `typeof x === "string"` | Primitives (`string`, `number`, `boolean`) | `if (typeof id === "number")` |
| `x instanceof Error` | Class instances | `if (err instanceof Error)` |
| `"prop" in obj` | ថាតើ property មានក្នុង Object ឬអត់ | `if ("bark" in pet)` |
| Discriminated Union | Literal tag រួម (`kind`, `status`, `type`) | `switch (event.type)` |
| Type Predicate (`x is T`) | អនុគមន៍ពិនិត្យប្រើឡើងវិញបាន | `function isUser(x: unknown): x is User` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** គួរប្រើ **Discriminated Unions** (ឧ. `type: "loading" | "success" | "error"`) សម្រាប់ Application state និង API responses។ វាងាយអាន និងងាយថែទាំជាងការប្រើ `in` ជាន់ៗគ្នា។

> **គន្លឹះ៖** ចងចាំថា `typeof null === "object"` ក្នុង JavaScript! ត្រូវពិនិត្យ `if (val !== null && typeof val === "object")` ជានិច្ចពេលពិនិត្យ Object។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `narrowing.ts`។
2. បង្កើត discriminated union `Shape`៖
   - `{ kind: "circle"; radius: number }`
   - `{ kind: "rectangle"; width: number; height: number }`
3. សរសេរអនុគមន៍ `getArea(shape: Shape): number` ដោយប្រើ `switch (shape.kind)` ដើម្បីគណនាផ្ទៃក្រឡា (`Math.PI * shape.radius ** 2` សម្រាប់រង្វង់, `width * height` សម្រាប់ចតុកោណកែង)។
4. សាកល្បងរាងទាំងពីរ រួច Compile ដោយ `npx tsc narrowing.ts`។
