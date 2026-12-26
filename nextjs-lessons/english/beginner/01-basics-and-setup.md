# Beginner 01: Basics & Project Setup

## 1. What is Next.js?

Imagine building a house:
- **HTML** is the walls and structure.
- **CSS** is the paint and decoration.
- **JavaScript** is the electricity and moving doors.
- **React** is a toolkit for building reusable UI parts.
- **Next.js** is a **full-stack framework built on React** that gives you file-based routing, fast Server Components, built-in backend APIs, and Tailwind CSS out of the box.

---

## 2. Quick JavaScript & React Cheat Sheet

```ts
// 1. Variables
const siteName = "My App";
let count = 0;

// 2. Arrow Function
const greet = (name: string) => `Hello ${name}`;

// 3. Destructuring
const user = { name: "Alex", age: 22 };
const { name, age } = user;

// 4. .map() for lists
const fruits = ["Apple", "Banana", "Mango"];
fruits.map((fruit) => <li key={fruit}>{fruit}</li>);
```

---

## 3. Create Your First Next.js Project

1. Check Node.js in your terminal:
   ```bash
   node -v
   ```
2. Create the project:
   ```bash
   npx create-next-app@latest my-first-app
   ```
   Choose defaults: TypeScript (**Yes**), ESLint (**Yes**), Tailwind CSS (**Yes**), `src/` (**No**), App Router (**Yes**), Turbopack (**Yes**).
3. Start the dev server:
   ```bash
   cd my-first-app
   npm run dev
   ```
   Open `http://localhost:3000`.

---

## 4. Folder Structure

```text
my-first-app/
├── app/
│   ├── layout.tsx      <-- Shared wrapper (Navbar, Footer, Fonts)
│   ├── page.tsx        <-- Home page (/)
│   └── globals.css     <-- Global CSS & Tailwind
├── public/             <-- Images & static files
├── package.json        <-- Dependencies & scripts
└── tsconfig.json       <-- TypeScript config
```

## Mini Exercise
Edit `app/page.tsx` to display your own heading and paragraph, then save and watch `http://localhost:3000` update automatically.
