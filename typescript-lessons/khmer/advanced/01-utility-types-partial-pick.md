# កម្រិតខ្ពស់ ០១: Utility Types (`Partial`, `Pick`, `Omit`, `Record`)

## ពន្យល់ឱ្យងាយយល់

ពេលសរសេរកម្មវិធីពិត អ្នកតែងតែត្រូវការទម្រង់បំបែកចេញពី Type ដែលមានស្រាប់។ ឧទាហរណ៍ ពេល *កែប្រែ* (Update) ព័ត៌មានអ្នកប្រើ គ្រប់ Field អាចជា Optional; ពេលបង្ហាញលើ *កាតសង្ខេប* អ្នកចង់លាក់ Password។

ជំនួសឱ្យការ Copy-Paste Interface ដដែលៗ TypeScript ផ្តល់ **Utility Types**—ឧបករណ៍កាត់បន្ថយការសរសេរ ដែលបម្លែង Type មួយទៅ Type មួយទៀតដោយស្វ័យប្រវត្តិ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: `Partial<T>` និង `Required<T>`
```ts
interface UserProfile {
  id: number;
  name: string;
  bio: string;
}

// Partial<T> ធ្វើឱ្យ properties ទាំងអស់ក្លាយជា optional — ល្អសម្រាប់មុខងារ Update
function updateUser(id: number, updates: Partial<UserProfile>): void {
  console.log(`កំពុងកែប្រែអ្នកប្រើ ${id} ជាមួយ`, updates);
}

updateUser(1, { bio: "អ្នករៀន TypeScript" }); // ✅ បញ្ជូនតែ 'bio' ក៏បាន!
```

### ឧទាហរណ៍ទី ២: `Pick<T, Keys>` និង `Omit<T, Keys>`
```ts
interface Account {
  id: number;
  username: string;
  email: string;
  passwordHash: string;
}

// Pick: យកតែ Fields ដែលបានរើស
type PublicAccount = Pick<Account, "id" | "username">;

// Omit: យកទាំងអស់ លើកលែងតែ Fields ដែលបានដកចេញ
type SafeAccount = Omit<Account, "passwordHash">;

const publicInfo: PublicAccount = { id: 1, username: "sokha" };
```

### ឧទាហរណ៍ទី ៣: `Record<Keys, Value>` និង `Readonly<T>`
```ts
type Role = "admin" | "editor" | "viewer";

// Record បង្កើត dictionary/map ដែល Key នីមួយៗក្នុង Role ភ្ជាប់ទៅ string[]
const permissions: Record<Role, string[]> = {
  admin: ["read", "write", "delete"],
  editor: ["read", "write"],
  viewer: ["read"],
};

// Readonly ការពារមិនឱ្យកែប្រែ property ណាមួយឡើយ
const config: Readonly<{ apiUrl: string }> = { apiUrl: "https://api.example.com" };
// config.apiUrl = "other"; // ❌ កំហុស៖ មិនអាចកែប្រែ 'apiUrl' បានទេព្រោះវាជា read-only
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

| Utility Type | ឥទ្ធិពល | ការប្រើប្រាស់ញឹកញាប់ |
| :--- | :--- | :--- |
| `Partial<T>` | ធ្វើឱ្យ properties ទាំងអស់ជា optional (`?`) | ទិន្នន័យ Update/Patch |
| `Required<T>` | ធ្វើឱ្យ properties ទាំងអស់ជា required | Config ដែលបានផ្ទៀងផ្ទាត់ |
| `Pick<T, K>` | រក្សាទុកតែ Keys `K` ដែលជ្រើស | កាតសង្ខេប, DTOs |
| `Omit<T, K>` | ដកចេញ Keys `K` ដែលមិនចង់បាន | លាក់ `password`, ទម្រង់បង្កើតថ្មី (ដក `id`) |
| `Record<K, V>` | ភ្ជាប់ Keys `K` ទៅប្រភេទតម្លៃ `V` | Lookup tables, Dictionaries |
| `Readonly<T>` | កំណត់ properties ទាំងអស់ជា `readonly` | ទិន្នន័យថេរ (Immutable state) |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** គួរប្រើ `Omit<User, "id">` ពេលបង្កើត Type សម្រាប់ទម្រង់ "Create User"—បើថ្ងៃក្រោយអ្នកបន្ថែម Field ថ្មីចូល `User` ទម្រង់បង្កើតថ្មីនឹងទាមទារវាដោយស្វ័យប្រវត្តិ!

> **គន្លឹះ៖** `Partial<T>` មានប្រសិទ្ធភាពតែលើជាន់ខាងលើ (shallow) ប៉ុណ្ណោះ—វាមិនធ្វើឱ្យ Object ខាងក្នុងក្លាយជា optional ទេ។

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `utilities.ts` ដែលមាន `interface Task { id: number; title: string; completed: boolean; secretNote: string }`។
2. បង្កើត `type CreateTaskInput = Omit<Task, "id">`។
3. បង្កើត `type UpdateTaskInput = Partial<CreateTaskInput>`។
4. បង្កើត `type TaskSummary = Pick<Task, "id" | "title">`។
5. បង្កើត Object `Record<"todo" | "done", TaskSummary[]>` ដែលមានយ៉ាងតិច ១ Task ក្នុងបញ្ជីនីមួយៗ រួច Compile។
