# Beginner 01: Basics & Project Setup

## In Simple Words

Imagine you want to open a restaurant. You could build the kitchen, dining room, tables, and plumbing from scratch—or you could rent a fully equipped restaurant space where the stove, lights, and sinks are already wired up, and you just focus on cooking great food.

That is what **Next.js** does for building websites:

- **HTML** is the building's frame and walls (the content: headings, paragraphs, buttons).
- **CSS** is the paint, lighting, and furniture (how everything looks).
- **JavaScript** is the electricity and moving parts (what happens when a user clicks a button).
- **TypeScript** is JavaScript with safety labels—it warns you about typos or wrong data types *before* your code runs.
- **React** is a toolkit for building reusable UI pieces (like a `Button` or `Card` you can use everywhere).
- **Next.js** is a **full-stack framework built on React**. It gives you page routing, fast server rendering, backend APIs, image optimization, and Tailwind CSS right out of the box.

---

## Step-by-Step: Creating & Running Your First Project

### 1. Check Node.js & Create the App

Next.js needs **Node.js** (a program that lets JavaScript run on your computer outside the browser). Open your terminal and run:

```bash
# 1. Verify Node.js is installed (v18.18 or newer is recommended)
node -v

# 2. Create a brand-new Next.js project named "my-first-app"
npx create-next-app@latest my-first-app
```

When the installer asks questions, choose the recommended defaults:
- TypeScript? **Yes**
- ESLint? **Yes**
- Tailwind CSS? **Yes**
- `src/` directory? **No**
- App Router? **Yes**
- Turbopack for `next dev`? **Yes**

Then start your local development server:

```bash
# 3. Move into your new project folder
cd my-first-app

# 4. Start the development server
npm run dev
```

Open `http://localhost:3000` in your browser. Whenever you edit and save a file, the page updates automatically!

---

### 2. Essential JavaScript & TypeScript Patterns You Will Use Every Day

Before editing pages, here are the 4 core patterns you will see in almost every Next.js file:

```tsx
// 1. Variables: use `const` when the value won't be reassigned, `let` when it will
const appName = "TaskFlow";
let completedCount = 0;

// 2. Arrow Functions with TypeScript parameter types
const greetUser = (name: string): string => {
  return `Welcome back, ${name}!`;
};

// 3. Object Destructuring: pull properties out of an object cleanly
const user = { name: "Alex", role: "Developer" };
const { name, role } = user; // name = "Alex", role = "Developer"

// 4. Rendering lists in React with .map()
// Every item in a list needs a unique `key` prop so React can track it efficiently
const topics = ["Setup", "Routing", "Components"];

export function TopicList() {
  return (
    <ul className="list-disc pl-6">
      {topics.map((topic) => (
        <li key={topic}>{topic}</li>
      ))}
    </ul>
  );
}
```

---

### 3. Your First Home Page (`app/page.tsx`)

Open `app/page.tsx` and replace its contents with a clean starter page:

```tsx
// app/page.tsx
// In Next.js App Router, `app/page.tsx` is automatically served at "/" (the home page).

export default function HomePage() {
  const studentName = "Alex";

  return (
    <main className="mx-auto max-w-2xl p-10">
      <h1 className="text-3xl font-bold text-gray-900">
        Hello, {studentName}!
      </h1>
      <p className="mt-3 text-gray-600">
        Welcome to my first Next.js App Router project.
      </p>
    </main>
  );
}
```

---

## Key Concepts & Project Structure

| File / Folder | What It Does |
| :--- | :--- |
| `app/layout.tsx` | The outer shell shared across all pages (holds `<html>`, `<body>`, fonts, and navbars). |
| `app/page.tsx` | The home page rendered when someone visits `http://localhost:3000/`. |
| `app/globals.css` | Global styles and Tailwind CSS setup. |
| `public/` | Static files like images, icons, or PDFs (served from `/filename.png`). |
| `package.json` | Lists your installed packages (`next`, `react`) and scripts (`npm run dev`). |
| `tsconfig.json` | TypeScript configuration, including `@/` path shortcuts to your project root. |

---

## Common Mistakes / Tips

- **Running `npm run dev` in the wrong folder:** If you see `Missing script: "dev"` or `ENOENT: no such file or directory, open '.../package.json'`, you are probably in the parent folder instead of inside `my-first-app`. Run `cd my-first-app` first.
- **Forgetting `export default` on a page:** Every `page.tsx` and `layout.tsx` file **must** have a default export (`export default function HomePage() { ... }`), otherwise Next.js will throw an error.
- **Returning multiple sibling elements without a wrapper:** React components must return a single root element (like `<main>...</main>` or `<>...</>`).

> **Tip:** Keep your terminal running `npm run dev` open side-by-side with your code editor. If you make a syntax mistake, Next.js will show a helpful error overlay right in the browser telling you the exact file and line number.

---

## Mini Exercise

1. Open your project folder in your code editor and locate `app/page.tsx`.
2. Update `app/page.tsx` to display your own name in an `<h1>` heading and a short introduction in a `<p>` tag.
3. Add an array of 3 things you want to build with Next.js (for example, `["Portfolio", "Blog", "Task App"]`) and render them inside a `<ul>` using `.map()`.
4. Save the file and verify your changes appear automatically at `http://localhost:3000` without refreshing the browser manually.
