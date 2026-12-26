# Intermediate 02: Enums & Literal Types

## In Simple Words

Sometimes a variable shouldn't accept *any* string or number—it should only allow a **small, fixed set of exact choices**, like `"small" | "medium" | "large"` or user roles `"admin" | "editor" | "viewer"`.

TypeScript gives you two ways to model fixed choices: **Literal Types** (using union strings/numbers) and **Enums** (named constants). Knowing both helps you read any TypeScript codebase and pick the cleanest option.

---

## Step-by-Step Examples

### Example 1: String Literal Types (Modern & Lightweight)
```ts
// Only these exact 3 strings are allowed
type ButtonSize = "small" | "medium" | "large";

function renderButton(label: string, size: ButtonSize): string {
  return `[${size.toUpperCase()} BUTTON]: ${label}`;
}

console.log(renderButton("Save", "medium")); // ✅ Valid
// renderButton("Save", "huge");             // ❌ Error: '"huge"' is not assignable to 'ButtonSize'
```

### Example 2: String Enums
```ts
// An enum groups related named constants together
enum OrderStatus {
  Pending = "PENDING",
  Shipped = "SHIPPED",
  Delivered = "DELIVERED",
  Cancelled = "CANCELLED",
}

function notifyCustomer(status: OrderStatus): void {
  if (status === OrderStatus.Shipped) {
    console.log("Your package is on the way!");
  }
}

notifyCustomer(OrderStatus.Shipped); // ✅ Valid
// notifyCustomer("SHIPPED");        // ❌ Error: Must use OrderStatus.Shipped
```

### Example 3: `as const` Objects (Best of Both Worlds)
```ts
// 'as const' locks an object's values as literal types with zero enum overhead
const Roles = {
  Admin: "ADMIN",
  Member: "MEMBER",
  Guest: "GUEST",
} as const;

// Extract a union type of all values: "ADMIN" | "MEMBER" | "GUEST"
type Role = (typeof Roles)[keyof typeof Roles];

function checkAccess(role: Role): boolean {
  return role === Roles.Admin;
}
```

---

## Key Concepts & Rules

- **Literal Types:** Exact values used as types (`type Direction = "up" | "down"`). Disappear completely at runtime.
- **Numeric Enums:** If you don't assign values (`enum Day { Mon, Tue }`), TypeScript assigns `0, 1, 2...` automatically.
- **String Enums:** Safer and easier to debug in logs than numeric enums because values are readable strings (`"PENDING"`).
- **`as const`:** Turns a plain JS object into a read-only set of literal constants.

---

## Common Mistakes / Tips

> **Tip:** Prefer **String Literal Unions** (`type Status = "open" | "closed"`) or **`as const` objects** over traditional `enum` in modern TypeScript projects. They produce cleaner JavaScript and work smoothly with JSON APIs.

> **Tip:** Avoid **numeric enums** without explicit values when storing data in a database—if someone inserts a new item at the top of the enum, all the numbers shift!

---

## Mini Exercise

1. Create a file `choices.ts`.
2. Define a string literal type `Theme = "light" | "dark" | "system"`.
3. Write a function `applyTheme(theme: Theme): void` that prints `"Applying <theme> theme"`.
4. Define a string `enum PaymentMethod` with `Card = "CARD"`, `Cash = "CASH"`, and `ABA = "ABA"`.
5. Write a function `processPayment(amount: number, method: PaymentMethod): string` and test both functions.
