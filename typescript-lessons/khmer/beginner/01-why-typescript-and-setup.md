# កម្រិតដំបូង ០១: ហេតុអ្វីប្រើ TypeScript និងការដំឡើង

## ពន្យល់ឱ្យងាយយល់

ស្រមៃថាអ្នកសរសេរសំបុត្រ ហើយមានជំនួយការឆ្លាតម្នាក់ជួយពិនិត្យអក្ខរាវិរុទ្ធ និងវេយ្យាករណ៍ *មុនពេល* អ្នកផ្ញើចេញ។ **TypeScript** គឺជាជំនួយការនោះសម្រាប់ **JavaScript**។

JavaScript ងាយស្រួលចាប់ផ្តើម ប៉ុន្តែវាអាចឱ្យអ្នកបញ្ចូលអក្សរ (string) ទៅកន្លែងដែលត្រូវការលេខ (number) ឬសរសេរឈ្មោះ property ខុស ដោយមិនដឹងខ្លួនរហូតដល់កម្មវិធីគាំង (crash) ពេលដំណើរការ។ TypeScript បន្ថែម **Static Types** លើ JavaScript ដើម្បីចាប់កំហុសទាំងនោះ *មុនពេល* កូដដំណើរការ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: ចាប់កំហុសមុនពេលដំណើរការកូដ
```ts
// ក្នុង JavaScript ធម្មតា វាអាចបង្កឱ្យចេញលទ្ធផល "NaN" ពេលដំណើរការ
// TypeScript ពិនិត្យប្រភេទទិន្នន័យភ្លាមៗក្នុង Editor របស់អ្នក!

function calculateTotal(price: number, quantity: number): number {
  return price * quantity;
}

const total1 = calculateTotal(10, 3); // ✅ ត្រឹមត្រូវ៖ លទ្ធផល 30
// const total2 = calculateTotal("10", 3); // ❌ កំហុស៖ 'string' មិនអាចប្រើជំនួស 'number' បានទេ
```

### ឧទាហរណ៍ទី ២: ការដំឡើងគម្រោង TypeScript
```bash
# ១. បង្កើតគម្រោង Node.js ថ្មី
npm init -y

# ២. ដំឡើង TypeScript ជា dev dependency
npm install -D typescript

# ៣. បង្កើតឯកសារកំណត់រចនាសម្ព័ន្ធ tsconfig.json
npx tsc --init
```

### ឧទាហរណ៍ទី ៣: សរសេរ និងបម្លែង (Compile) កូដដំបូង
```ts
// src/hello.ts
const studentName: string = "Sokha";
const lessonNumber: number = 1;

function greet(name: string, lesson: number): string {
  return `សួស្តី ${name}! អ្នកកំពុងរៀនមេរៀនទី ${lesson}។`;
}

console.log(greet(studentName, lessonNumber));
```

បម្លែងឯកសារ `.ts` ទៅជា `.js` រួចដំណើរការជាមួយ Node៖
```bash
# បម្លែង hello.ts ទៅជា hello.js
npx tsc src/hello.ts

# ដំណើរការឯកសារ JavaScript ដែលបានបង្កើត
node src/hello.js
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| គោលគំនិត | អត្ថន័យ | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| **Type Safety** | អថេរ និងអនុគមន៍កំណត់ប្រភេទទិន្នន័យច្បាស់លាស់ | `let age: number = 20;` |
| **Compiler (`tsc`)** | បម្លែង `.ts` ទៅជា `.js` ដើម្បីឱ្យ Browser/Node ស្គាល់ | `npx tsc index.ts` |
| **`tsconfig.json`** | ឯកសារកំណត់ភាពតឹងរ៉ឹងនៃ TypeScript | `"strict": true` |
| **Zero Runtime Cost** | Type ត្រូវបានលុបចេញពេលបម្លែងទៅ JavaScript | `: string` បាត់ក្នុង `.js` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** គួរបើក `"strict": true` ជានិច្ចនៅក្នុង `tsconfig.json`។ វាជួយចាប់កំហុសសំខាន់ៗ (ដូចជា `null` និង `undefined`) តាំងពីដំបូង។

> **គន្លឹះ៖** ចងចាំថា Node.js និង Browser ដំណើរការ JavaScript មិនមែន TypeScript ផ្ទាល់ទេ។ បើអ្នកកែសម្រួល `.ts` ហើយមិនឃើញលទ្ធផលផ្លាស់ប្តូរ សូមប្រាកដថាអ្នកបានរត់ `npx tsc` (ឬ `npx tsc --watch`) ឡើងវិញ!

---

## លំហាត់អនុវត្ត

1. បង្កើតថតឯកសារថ្មីឈ្មោះ `ts-practice` ហើយបើកវាក្នុង Terminal។
2. ដំណើរការ `npm init -y`, `npm install -D typescript` និង `npx tsc --init`។
3. បង្កើតឯកសារ `intro.ts` ដែលមានអនុគមន៍ `introduce(name: string, age: number): string` ត្រឡប់មកវិញនូវ `"Hi, I am <name> and I am <age> years old."`។
4. សាកល្បងបញ្ចូលលេខជំនួសឈ្មោះ (`introduce(25, 25)`) ហើយរត់ `npx tsc intro.ts` ដើម្បីមើលសារកំហុស។
5. កែឱ្យត្រូវវិញ បម្លែងជា JS រួចដំណើរការ `node intro.js`។
