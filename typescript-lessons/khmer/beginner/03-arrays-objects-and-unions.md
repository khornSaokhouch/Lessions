# កម្រិតដំបូង ០៣: Arrays, Objects និង Union Types

## ពន្យល់ឱ្យងាយយល់

កម្មវិធីពិតប្រាកដមិនត្រឹមតែប្រើលេខ ឬអក្សរទោលទេ—វាប្រើ **បញ្ជីទិន្នន័យ** (Arrays), **ទិន្នន័យជាក្រុម** (Objects), និងតម្លៃដែលអាចមាន **ច្រើនប្រភេទ** (Union Types)។

TypeScript អនុញ្ញាតឱ្យអ្នកកំណត់ប្រភេទធាតុក្នុង Array, លក្ខណៈសម្បត្តិក្នុង Object, និងប្រើសញ្ញា `|` (ឬ) សម្រាប់ជម្រើសច្រើន។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: Typed Arrays (បញ្ជីដែលមានប្រភេទ)
```ts
// វិធីសរសេរ ២ យ៉ាងសម្រាប់ Array (មានន័យដូចគ្នា)
const scores: number[] = [95, 88, 72];
const tags: Array<string> = ["typescript", "beginner"];

scores.push(100); // ✅ ត្រឹមត្រូវ
// scores.push("A+"); // ❌ កំហុស៖ មិនអាចបន្ថែម 'string' ចូល 'number[]' បានទេ
```

### ឧទាហរណ៍ទី ២: Typed Objects និង Optional Properties
```ts
// កំណត់រចនាសម្ព័ន្ធជាក់លាក់របស់ Object
const product: {
  id: number;
  name: string;
  discount?: number; // '?' មានន័យថាមាន ឬមិនមានក៏បាន
} = {
  id: 101,
  name: "Mechanical Keyboard",
};

console.log(product.name);          // "Mechanical Keyboard"
console.log(product.discount ?? 0); // 0 (បើ discount ជា undefined)
```

### ឧទាហរណ៍ទី ៣: Union Types (`|`)
```ts
// តម្លៃដែលអាចជា string ឬ number ក៏បាន
let orderId: string | number;

orderId = "ORD-2026"; // ✅ ត្រឹមត្រូវ
orderId = 1045;       // ✅ ត្រឹមត្រូវ
// orderId = true;    // ❌ កំហុស៖ មិនអនុញ្ញាត boolean ទេ

// Array ក៏អាចផ្ទុក Union Types បានដែរ
const mixedList: (string | number)[] = ["apple", 5, "banana", 10];
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

- **Array syntax:** ប្រើ `type[]` (ឧ. `string[]`, `number[]`) ដើម្បីងាយអាន។
- **Object shape:** រាយឈ្មោះ property និងប្រភេទរបស់វានៅក្នុង `{ prop: type }`។
- **Optional properties:** បន្ថែម `?` ក្រោយឈ្មោះ (`age?: number`) ពេលទិន្នន័យនោះអាចខ្វះបាន។
- **Union types (`|`):** ផ្គុំប្រភេទដែលអនុញ្ញាត (`string | null`, `"loading" | "done"`)។
- **Readonly properties:** ដាក់ `readonly` ពីមុខ (`readonly id: number`) ដើម្បីការពារការកែប្រែដោយចៃដន្យ។

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** ប្រយ័ត្នភាពខុសគ្នារវាង `(string | number)[]` និង `string | number[]`៖
> - `(string | number)[]` មានន័យថា Array ដែលអាចផ្ទុកទាំងអក្សរ និងលេខ។
> - `string | number[]` មានន័យថា *អាចជា* អក្សរទោល *ឬ* Array នៃលេខ!

> **គន្លឹះ៖** ពេលប្រើ optional property ដូចជា `product.discount` វាមានប្រភេទ `number | undefined`។ ត្រូវពិនិត្យ `undefined` ឬប្រើ `??` មុនពេលគណនាលេខ។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `collections.ts`។
2. បង្កើត Array `fruits: string[]` ដែលមានឈ្មោះផ្លែឈើ ៣ មុខ។
3. បង្កើត Object `student` ដែលមាន `id` (number), `name` (string), `email` (optional string) និង `scores` (number[])។
4. បង្កើតអថេរ `idCode: string | number` ហើយសាកល្បងដាក់ទាំង `"STU-01"` និង `101`។
5. សាកបន្ថែម `boolean` ចូល `fruits` ដើម្បីមើលកំហុស រួចលុបចេញវិញហើយ Compile។
