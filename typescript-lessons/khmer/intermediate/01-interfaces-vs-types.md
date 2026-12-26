# កម្រិតមធ្យម ០១: Interfaces ទល់នឹង Types

## ពន្យល់ឱ្យងាយយល់

ពេល Object របស់អ្នកធំទៅៗ ការសរសេរ `{ id: number; name: string; ... }` ដដែលៗគ្រប់កន្លែងនឹងរញ៉េរញ៉ៃ។ ទាំង **`interface`** និង **`type`** អនុញ្ញាតឱ្យអ្នកបង្កើតឈ្មោះគំរូ (blueprint) ដើម្បីប្រើឡើងវិញ។

គិតថា `interface` ជាគំរូសម្រាប់ **Objects និង Classes** (ងាយស្រួលបន្តពូជដោយ `extends`) រីឯ `type` (type alias) ជាឈ្មោះតំណាងសម្រាប់ **អ្វីៗគ្រប់យ៉ាង**—Objects, Unions, Primitives, ឬ Tuples។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: កំណត់រចនាសម្ព័ន្ធ Object ដោយ `interface` និង `type`
```ts
// ប្រើ interface
interface User {
  readonly id: number;
  name: string;
  email: string;
}

// ប្រើ type alias
type Product = {
  readonly id: number;
  title: string;
  price: number;
};

const user: User = { id: 1, name: "Vanna", email: "vanna@example.com" };
const item: Product = { id: 10, title: "Mouse", price: 25 };
```

### ឧទាហរណ៍ទី ២: ការពង្រីក (`extends` ទល់នឹង `&` Intersection)
```ts
// Interfaces ប្រើ 'extends' ដើម្បីទទួលមរតក properties
interface Person {
  name: string;
}

interface Employee extends Person {
  role: string;
  salary: number;
}

// Types ប្រើ '&' (intersection) ដើម្បីផ្គុំរចនាសម្ព័ន្ធ
type Timestamped = {
  createdAt: Date;
};

type LogEntry = Person & Timestamped & {
  action: string;
};
```

### ឧទាហរណ៍ទី ៣: អ្វីដែលមានតែ `type` ទើបធ្វើបាន (Unions និង Primitives)
```ts
// 'type' អាចដាក់ឈ្មោះឱ្យ primitives, unions, និង tuples — 'interface' មិនអាចទេ!
type ID = string | number;
type Status = "pending" | "approved" | "rejected";
type Coordinates = [number, number]; // Tuple: [latitude, longitude]

const orderId: ID = "A-99";
const currentStatus: Status = "approved";
const phnomPenh: Coordinates = [11.5564, 104.9282];
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| លក្ខណៈ | `interface` | `type` |
| :--- | :--- | :--- |
| **ពិពណ៌នា Objects** | ✅ បាន | ✅ បាន |
| **Unions (`A \| B`) & Primitives** | ❌ មិនបាន | ✅ បាន |
| **ការពង្រីក / ផ្គុំ** | `extends` | `&` (Intersection) |
| **Declaration Merging** | ✅ បាន (ឈ្មោះដូចគ្នាត្រូវផ្គុំចូលគ្នា) | ❌ មិនបាន (ប្រាប់កំហុសឈ្មោះស្ទួន) |
| **ប្រើសមបំផុតសម្រាប់** | Object models, Class contracts | Unions, Tuples, Utility types |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** រើសរបៀបមួយឱ្យជាប់លាប់ក្នុងគម្រោង។ ក្រុមអ្នកអភិវឌ្ឍន៍ភាគច្រើនប្រើ `interface` សម្រាប់ Object និង `type` សម្រាប់ Unions, Tuples និង Function types។

> **គន្លឹះ៖** ប្រយ័ត្ន **Declaration Merging** របស់ `interface`៖ បើអ្នកសរសេរ `interface User` ពីរដងក្នុងឯកសារតែមួយដោយចៃដន្យ TypeScript នឹងផ្គុំវាចូលគ្នាដោយស្ងាត់ៗ! ចំណែក `type User` នឹងព្រមានអ្នកភ្លាម។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `models.ts`។
2. បង្កើត `interface BaseEntity` ដែលមាន `id: number` និង `createdAt: string`។
3. បង្កើត `interface Article extends BaseEntity` ដែលបន្ថែម `title: string`, `published: boolean`, និង `tags: string[]`។
4. បង្កើត `type ArticleStatus = "draft" | "published" | "archived"`។
5. បង្កើត Object គំរូ `Article` រួច `console.log` វា។
