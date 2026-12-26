# កម្រិតមធ្យម ០២: Enums និង Literal Types

## ពន្យល់ឱ្យងាយយល់

ពេលខ្លះអថេរមួយមិនគួរទទួលយកអក្សរឬលេខ *ណាក៏បាន* នោះទេ—វាគួរតែអនុញ្ញាតតែ **ជម្រើសជាក់លាក់មួយចំនួនតូច** ដូចជា `"small" | "medium" | "large"` ឬតួនាទីអ្នកប្រើ `"admin" | "editor" | "viewer"`។

TypeScript ផ្តល់វិធី ២ យ៉ាង៖ **Literal Types** (ប្រើ Union នៃអក្សរ/លេខ) និង **Enums** (តម្លៃថេរដែលមានឈ្មោះ)។ ការចេះទាំងពីរជួយឱ្យអ្នកអានកូដណាក៏យល់ និងជ្រើសរើសវិធីល្អបំផុតបាន។

---

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: String Literal Types (ទំនើប និងស្រាល)
```ts
// អនុញ្ញាតតែអក្សរ ៣ នេះប៉ុណ្ណោះ
type ButtonSize = "small" | "medium" | "large";

function renderButton(label: string, size: ButtonSize): string {
  return `[${size.toUpperCase()} BUTTON]: ${label}`;
}

console.log(renderButton("Save", "medium")); // ✅ ត្រឹមត្រូវ
// renderButton("Save", "huge");             // ❌ កំហុស៖ '"huge"' មិនមានក្នុង 'ButtonSize' ទេ
```

### ឧទាហរណ៍ទី ២: String Enums
```ts
// Enum ប្រមូលផ្តុំតម្លៃថេរដែលពាក់ព័ន្ធចូលគ្នា
enum OrderStatus {
  Pending = "PENDING",
  Shipped = "SHIPPED",
  Delivered = "DELIVERED",
  Cancelled = "CANCELLED",
}

function notifyCustomer(status: OrderStatus): void {
  if (status === OrderStatus.Shipped) {
    console.log("ទំនិញរបស់អ្នកកំពុងដឹកជញ្ជូន!");
  }
}

notifyCustomer(OrderStatus.Shipped); // ✅ ត្រឹមត្រូវ
// notifyCustomer("SHIPPED");        // ❌ កំហុស៖ ត្រូវប្រើ OrderStatus.Shipped
```

### ឧទាហរណ៍ទី ៣: `as const` Objects (ល្អបំផុតទាំងសងខាង)
```ts
// 'as const' ចាក់សោតម្លៃ Object ជា literal types ដោយគ្មានកូដលើសពេល Compile
const Roles = {
  Admin: "ADMIN",
  Member: "MEMBER",
  Guest: "GUEST",
} as const;

// ទាញយក Union type នៃតម្លៃទាំងអស់៖ "ADMIN" | "MEMBER" | "GUEST"
type Role = (typeof Roles)[keyof typeof Roles];

function checkAccess(role: Role): boolean {
  return role === Roles.Admin;
}
```

---

## គោលគំនិត និងវិធានសំខាន់ៗ

- **Literal Types:** តម្លៃជាក់លាក់ប្រើជា Type (`type Direction = "up" | "down"`)។ បាត់ទាំងស្រុងពេលបម្លែងជា JS។
- **Numeric Enums:** បើមិនកំណត់តម្លៃ (`enum Day { Mon, Tue }`) TypeScript ដាក់ `0, 1, 2...` ដោយស្វ័យប្រវត្តិ។
- **String Enums:** ងាយស្រួលអានក្នុង Log ជាង Numeric Enums ព្រោះតម្លៃជាអក្សរច្បាស់ៗ (`"PENDING"`)។
- **`as const`:** បម្លែង JS Object ធម្មតាទៅជាតម្លៃថេរ Read-only។

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ៖** គួរប្រើ **String Literal Unions** (`type Status = "open" | "closed"`) ឬ **`as const` objects** ជំនួសឱ្យ `enum` ក្នុងគម្រោង TypeScript ទំនើប ព្រោះវាបង្កើតកូដ JavaScript ស្អាត និងត្រូវគ្នាល្អជាមួយ JSON APIs។

> **គន្លឹះ៖** ជៀសវាងប្រើ **Numeric Enums** ដោយគ្មានតម្លៃកំណត់ច្បាស់លាស់ពេលរក្សាទុកក្នុង Database—បើមានអ្នកបន្ថែមធាតុថ្មីនៅខាងលើ លេខខាងក្រោមនឹងរំកិលខុសអស់!

---

## លំហាត់អនុវត្ត

1. បង្កើតឯកសារ `choices.ts`។
2. បង្កើត string literal type `Theme = "light" | "dark" | "system"`។
3. សរសេរអនុគមន៍ `applyTheme(theme: Theme): void` ដែលបោះពុម្ព `"Applying <theme> theme"`។
4. បង្កើត string `enum PaymentMethod` ដែលមាន `Card = "CARD"`, `Cash = "CASH"`, និង `ABA = "ABA"`។
5. សរសេរអនុគមន៍ `processPayment(amount: number, method: PaymentMethod): string` រួចសាកល្បងទាំងពីរ។
