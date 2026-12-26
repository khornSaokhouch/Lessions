# Lesson 1: Basics & Project Setup

## 1. What is Next.js? (In Simple Words)

Imagine building a house:
- **HTML** is the walls and structure.
- **CSS** is the paint and decoration.
- **JavaScript** is the electricity and doors that open/close.
- **React** is a toolkit for building reusable parts (like pre-made windows and doors).
- **Next.js** is a **full framework built on top of React**. It gives you everything you need to build a real website fast:
  - Automatic page routing (no manual setup!)
  - Fast loading (Server Components)
  - Built-in backend API routes
  - Easy styling with Tailwind CSS

---

## 2. Quick JavaScript & React Cheat Sheet

Before creating a Next.js project, here are the 5 patterns you will see everywhere:

### A. Variables (`const` and `let`)
```ts
const siteName = "My App"; // Cannot be reassigned
let count = 0;             // Can be changed later
count = 1;
```

### B. Arrow Functions
```ts
// Normal function
function greet(name: string) {
  return "Hello " + name;
}

// Arrow function (shorter, very common in React/Next.js)
const greet2 = (name: string) => {
  return `Hello ${name}`;
};
```

### C. Destructuring (Unpacking objects)
```ts
const user = { name: "Alex", age: 22 };
const { name, age } = user; // name = "Alex", age = 22
```

### D. `.map()` for Rendering Lists
```ts
const fruits = ["Apple", "Banana", "Mango"];
// Turns each string into a list item
fruits.map((fruit) => <li key={fruit}>{fruit}</li>);
```

### E. A React Component
A React component is just a **JavaScript function that returns HTML-like code (JSX)**:
```tsx
function Welcome() {
  return <h1>Hello, welcome to my website!</h1>;
}
```

---

## 3. Step-by-Step: Create Your First Next.js Project

### Step 1: Check Node.js
Open your terminal and run:
```bash
node -v
```
If you see a version like `v20.x.x` or `v22.x.x`, you're ready! If not, install Node.js LTS from [nodejs.org](https://nodejs.org/).

### Step 2: Create the Project
Run this command in your terminal:
```bash
npx create-next-app@latest my-first-app
```
When it asks you questions, choose these recommended defaults:
- TypeScript? **Yes**
- ESLint? **Yes**
- Tailwind CSS? **Yes**
- `src/` directory? **No** (keeps folders simpler)
- App Router? **Yes**
- Turbopack? **Yes**
- Customize import alias? **No**

### Step 3: Start the Development Server
```bash
cd my-first-app
npm run dev
```
Open your browser and go to: **`http://localhost:3000`**
You should see the Next.js welcome page!

---

## 4. Understanding the Folder Structure

Inside `my-first-app/`, you will see:

```text
my-first-app/
├── app/                <-- YOUR MAIN CODE LIVES HERE
│   ├── layout.tsx      <-- Wraps every page (navbar, footer, fonts)
│   ├── page.tsx        <-- The Home page (http://localhost:3000/)
│   └── globals.css     <-- Global CSS & Tailwind setup
├── public/             <-- Images, icons, static files
├── package.json        <-- Project info & installed packages
└── tsconfig.json       <-- TypeScript settings
```

> **Tip:** Whenever you edit `app/page.tsx` and save, the browser updates **automatically**!

---

## Mini Exercise

1. Open `app/page.tsx`.
2. Replace its contents with:
   ```tsx
   export default function Home() {
     return (
       <main className="p-10">
         <h1 className="text-3xl font-bold">My First Next.js App</h1>
         <p className="mt-2 text-gray-600">I am learning Next.js from zero!</p>
       </main>
     );
   }
   ```
3. Save the file and check `http://localhost:3000` in your browser.
