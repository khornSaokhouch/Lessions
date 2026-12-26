# កិច្ចការផ្ទះ TypeScript (១០ លំហាត់)

សូមធ្វើលំហាត់ទាំង **១០** ខាងក្រោម—លំហាត់នីមួយៗត្រូវគ្នា ១-ទល់-១ ជាមួយមេរៀនទាំង ១០ ក្នុងវគ្គសិក្សានេះ (**កម្រិតដំបូង ៤**, **កម្រិតមធ្យម ៣**, **កម្រិតខ្ពស់ ៣**)។

ពិនិត្យ TypeScript ដោយប្រើ `npx tsc --noEmit` (ឬ `npx tsx file.ts`)។ សូមមើល [ANSWERS.md](./ANSWERS.md) តែបន្ទាប់ពីអ្នកបានព្យាយាមធ្វើដោយខ្លួនឯងរួចសិន។

---

## កម្រិតដំបូង (៤ លំហាត់)

### លំហាត់ទី ១: កែតម្រូវកំហុស Type និងពិនិត្យ Setup (មេរៀន៖ កម្រិតដំបូង ០១ — ហេតុអ្វីប្រើ TypeScript)
បង្កើត `ex01-setup.ts` ហើយដាក់ Types ឱ្យបានត្រឹមត្រូវដើម្បីឱ្យ Compiler ចាប់កំហុស។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្កើត `function calculateTotal(price: number, quantity: number): number`។
2. បង្កើត `function formatGreeting(name: string): string` ដែលត្រឡប់ `"Hello, " + name`។
3. ហៅអនុគមន៍ទាំងពីរជាមួយតម្លៃត្រឹមត្រូវ និងបង្ហាញលទ្ធផល។
4. ដាក់ Comment កូដដែលខុស Type (ឧ. `// calculateTotal("10", 2)`) ហើយពន្យល់មូលហេតុដែល TypeScript បដិសេធ។

**លទ្ធផលរំពឹងទុក៖**
```text
Total: 60
Hello, Dara
```

---

### លំហាត់ទី ២: Basic Types និង Type Inference (មេរៀន៖ កម្រិតដំបូង ០២ — Basic Types)
បង្កើត `ex02-basics.ts` ដើម្បីអនុវត្តការកំណត់ Type ដោយផ្ទាល់ និងការទស្សន៍ទាយដោយស្វ័យប្រវត្តិ (Inference)។

**លក្ខខណ្ឌតម្រូវ៖**
1. ប្រកាស `courseTitle: string = "TypeScript 101"`, `lessonCount: number = 10` និង `isPublished: boolean = true`។
2. ប្រកាស `studentScore = 95` និង `studentName = "Sokha"` **ដោយមិនបាច់** សរសេរ Type (ឱ្យ TypeScript ទស្សន៍ទាយ)។
3. បង្កើត `getPassStatus(score: number): boolean` ដែលត្រឡប់ `score >= 60`។
4. បង្ហាញលទ្ធផលសង្ខេប។

**លទ្ធផលរំពឹងទុក៖**
```text
Course: TypeScript 101 (10 lessons, Published: true)
Sokha scored 95 — Passed: true
```

---

### លំហាត់ទី ៣: Arrays, Objects និង Union Types (មេរៀន៖ កម្រិតដំបូង ០៣ — Arrays, Objects & Unions)
បង្កើត `ex03-arrays-unions.ts` ដើម្បីតំណាងទំនិញក្នុងស្តុកជាមួយ Union ID។

**លក្ខខណ្ឌតម្រូវ៖**
1. ប្រកាស `tags: string[]` ដែលមាន ៣ ធាតុ។
2. ប្រកាស `productId: string | number` ហើយសាកល្បងផ្តល់តម្លៃ `"SKU-101"` និង `101`។
3. បង្កើត Object `product: { id: string | number; name: string; price: number; inStock: boolean }`។
4. បង្ហាញព័ត៌មានទំនិញ និង Tags។

**លទ្ធផលរំពឹងទុក៖**
```text
Product #101: Mechanical Keyboard ($75) — In Stock: true
Tags: typescript, hardware, office
```

---

### លំហាត់ទី ៤: អនុគមន៍មាន Types និង Optional Parameters (មេរៀន៖ កម្រិតដំបូង ០៤ — Functions)
បង្កើត `ex04-functions.ts` ដោយប្រើ Parameter Types, Default Parameter និង `void`។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្កើត `applyDiscount(price: number, discountPercent: number = 10): number`។
2. បង្កើត `logOrder(item: string, note?: string): void` ដែលបង្ហាញ `(Note: ...)` តែពេលមាន `note` ប៉ុណ្ណោះ។
3. ហៅ `applyDiscount(100)`, `applyDiscount(200, 25)` និង `logOrder` ទាំងមាន និងគ្មាន `note`។

**លទ្ធផលរំពឹងទុក៖**
```text
90
150
Order: Laptop
Order: Mouse (Note: Leave at reception)
```

---

## កម្រិតមធ្យម (៣ លំហាត់)

### លំហាត់ទី ៥: Interfaces vs Types (មេរៀន៖ កម្រិតមធ្យម ០១ — Interfaces vs Types)
បង្កើត `ex05-interfaces.ts` ដើម្បីបង្ហាញការប្រើ `interface` inheritance និង `type` alias។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្កើត `type UserId = string | number;`។
2. បង្កើត `interface User` ដែលមាន `readonly id: UserId`, `name: string` និង `email?: string`។
3. បង្កើត `interface AdminUser extends User` បន្ថែម `permissions: string[]`។
4. បង្កើត `AdminUser` មួយ ហើយបង្ហាញឈ្មោះ និងសិទ្ធិប្រើប្រាស់។

**លទ្ធផលរំពឹងទុក៖**
```text
Admin: Lina | Permissions: read, write, delete
```

---

### លំហាត់ទី ៦: Enums និង Literal Types (មេរៀន៖ កម្រិតមធ្យម ០២ — Enums & Literals)
បង្កើត `ex06-literals.ts` ដើម្បីកំណត់តម្លៃឱ្យជ្រើសរើសបានតែក្នុងបញ្ជីជាក់លាក់។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្កើត `type OrderStatus = "pending" | "shipped" | "delivered" | "cancelled";`។
2. បង្កើត `enum Priority { Low = "LOW", Medium = "MEDIUM", High = "HIGH" }`។
3. បង្កើត `describeOrder(status: OrderStatus, priority: Priority): string`។
4. សាកល្បងជាមួយ `"shipped"` និង `Priority.High`។

**លទ្ធផលរំពឹងទុក៖**
```text
Order is currently SHIPPED [Priority: HIGH]
```

---

### លំហាត់ទី ៧: Generics Basics (មេរៀន៖ កម្រិតមធ្យម ០៣ — Generics)
បង្កើត `ex07-generics.ts` ដោយប្រើ `<T>` សម្រាប់អនុគមន៍ និង Interface ដែលអាចប្រើឡើងវិញបាន។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្កើត `getFirstItem<T>(items: T[]): T | undefined`។
2. បង្កើត `interface ApiResponse<T> { success: boolean; data: T; timestamp: number; }`។
3. សាកល្បងបង្កើត `ApiResponse<string[]>` និង `ApiResponse<{ id: number; name: string }>`។
4. សាកល្បង `getFirstItem` ជាមួយ `number[]` និង `string[]`។

**លទ្ធផលរំពឹងទុក៖**
```text
First number: 10
First word: alpha
User response: { success: true, data: { id: 1, name: 'Dara' }, ... }
```

---

## កម្រិតខ្ពស់ (៣ លំហាត់)

### លំហាត់ទី ៨: Utility Types (`Partial`, `Pick`, `Omit`, `Record`) (មេរៀន៖ កម្រិតខ្ពស់ ០១ — Utility Types)
បង្កើត `ex08-utilities.ts` ដើម្បីបំប្លែង `UserProfile` interface ដោយមិនសរសេរឡើងវិញ។

**លក្ខខណ្ឌតម្រូវ៖**
ដោយមាន `interface UserProfile { id: number; username: string; email: string; passwordHash: string; bio: string; }`៖
1. បង្កើត `type PublicUser = Omit<UserProfile, "passwordHash">;`។
2. បង្កើត `type UserPreview = Pick<UserProfile, "id" | "username">;`។
3. បង្កើត `updateProfile(user: UserProfile, updates: Partial<UserProfile>): UserProfile`។
4. បង្កើត `const roleCounts: Record<"admin" | "member", number> = { admin: 2, member: 15 };`។

**លទ្ធផលរំពឹងទុក៖**
កែប្រែ `bio` ដោយមិនប៉ះពាល់ Object ដើម និងបង្ហាញ `{ admin: 2, member: 15 }`។

---

### លំហាត់ទី ៩: Type Narrowing និង Type Guards (មេរៀន៖ កម្រិតខ្ពស់ ០២ — Type Narrowing)
បង្កើត `ex09-narrowing.ts` ដើម្បីដោះស្រាយ Union Type ដោយសុវត្ថិភាព។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្កើត Discriminated Union `NetworkState` (`loading`, `success` មាន `data: string`, និង `error` មាន `message: string`)។
2. បង្កើត `renderState(state: NetworkState): string` ដោយប្រើ `switch (state.status)`។
3. បង្កើត Custom Type Guard `isStringArray(val: unknown): val is string[]`។

**លទ្ធផលរំពឹងទុក៖**
```text
Loading data...
Loaded: User list ready
Error: 404 Not Found
isStringArray(["a", "b"]): true
```

---

### លំហាត់ទី ១០: TypeScript ក្នុង React & API Calls (មេរៀន៖ កម្រិតខ្ពស់ ០៣ — TypeScript in React & API)
បង្កើត `ex10-react-api.tsx` សម្រាប់ Component React ដែលទាញទិន្នន័យ Post ពី API។

**លក្ខខណ្ឌតម្រូវ៖**
1. បង្កើត `interface Post { id: number; title: string; body: string; }` និង `interface PostListProps { initialLimit?: number; }`។
2. បង្កើត `async function fetchPosts(limit: number): Promise<Post[]>` ទាញពី `https://jsonplaceholder.typicode.com/posts?_limit=${limit}`។
3. បង្កើត `PostList` component ដោយប្រើ `useState<Post[]>([])`, `useState<boolean>(true)`, និង `useState<string | null>(null)` ព្រមទាំង `useEffect`។

**លទ្ធផលរំពឹងទុក៖**
React Component ដែលមាន Types ពេញលេញ (គ្មាន `any`) បង្ហាញស្ថានភាព Loading, Error និងបញ្ជីចំណងជើង Post។
