# Next.js Homework (10 Problems)

Practice each lesson in order. Every problem maps 1-to-1 to the 10 lessons in this course (**4 Beginner**, **3 Intermediate**, **3 Advanced**). Check your solutions in [ANSWERS.md](ANSWERS.md) only after trying them yourself!

---

## Beginner

### Problem 1: Basics & Project Setup (Lesson 01)
**Topic:** Basics & Project Setup

**Requirements:**
1. Create a new Next.js App Router project (`npx create-next-app@latest`) with TypeScript and Tailwind CSS.
2. Replace `app/page.tsx` with a Server Component displaying a centered welcome card.
3. Show a heading `"Next.js App Router"`, your name, and the current server year (`new Date().getFullYear()`).

**Expected Output:**
Visiting `http://localhost:3000` displays the welcome card with the heading, your name, and the current year.

---

### Problem 2: Pages, Layouts & Routing (Lesson 02)
**Topic:** Pages, Layouts & Routing

**Requirements:**
1. Add a shared navigation bar in `app/layout.tsx` using `next/link` (`<Link>`) with links to `/` (`Home`), `/about` (`About`), and `/blog/hello-nextjs` (`Sample Post`).
2. Create `app/about/page.tsx`.
3. Create a dynamic route `app/blog/[slug]/page.tsx` that reads `params` (`await params` in Next.js 15+) and displays `Post Slug: <slug>`.

**Expected Output:**
Clicking between `Home`, `About`, and `Sample Post` navigates instantly without full page reloads, and `/blog/my-post` displays `Post Slug: my-post`.

---

### Problem 3: Components, Tailwind CSS & Server vs. Client (Lesson 03)
**Topic:** Components, Tailwind CSS & Server vs. Client

**Requirements:**
1. Create a Server Component `components/FeatureCard.tsx` accepting `{ title: string; description: string }` styled with Tailwind CSS (`rounded-xl border p-5 shadow-sm`).
2. Create a Client Component `components/LikeButton.tsx` (`'use client'`) that tracks `likes` with `useState(0)` and increments on click.
3. Render 2 `FeatureCard`s inside `app/page.tsx` and embed `LikeButton` inside each card.

**Expected Output:**
The page renders 2 styled cards; clicking `"Like (0)"` on one card increments only that card's counter.

---

### Problem 4: Images, Fonts & Metadata (Lesson 04)
**Topic:** Images, Fonts & Metadata

**Requirements:**
1. Load `Inter` or `Poppins` from `next/font/google` in `app/layout.tsx` and apply `className` to `<body>`.
2. Export a `metadata: Metadata` object in `app/about/page.tsx` with a custom `title` (`"About | My Next App"`) and `description`.
3. Render an optimized image using `<Image>` from `next/image` with explicit `width`, `height`, and `alt` attributes.

**Expected Output:**
The browser tab on `/about` shows `"About | My Next App"`, text uses the Google Font, and the image renders with Next.js optimization.

---

## Intermediate

### Problem 5: State & Interactivity (Lesson 05)
**Topic:** State & Interactivity

**Requirements:**
1. Create a Client Component `components/SearchFilter.tsx` (`'use client'`).
2. Maintain `query` (`useState('')`) and an array of 4 courses (`{ id, title, level }`).
3. Render a controlled `<input>` (`value={query}`, `onChange`) and a level `<select>` (`"All"`, `"Beginner"`, `"Intermediate"`).
4. Filter the list in real time by both search text and selected level.

**Expected Output:**
Typing `"next"` or changing the level dropdown immediately updates the visible courses; if none match, display `"No courses found."`.

---

### Problem 6: Data & API Routes (Lesson 06)
**Topic:** Data & API Routes

**Requirements:**
1. Create a Route Handler in `app/api/notes/route.ts` with an in-memory `notes` array (`{ id, text }`).
2. Implement `GET` returning `NextResponse.json(notes)`.
3. Implement `POST` that reads `await request.json()`, validates that `text` is non-empty (returning status `400` if missing), appends a new note, and returns it with status `201`.

**Expected Output:**
`GET /api/notes` returns the JSON list of notes; `POST /api/notes` with `{ "text": "Learn Route Handlers" }` returns `201` and persists in memory.

---

### Problem 7: Server Actions, Loading & Error UI (Lesson 07)
**Topic:** Server Actions, Loading & Error UI

**Requirements:**
1. Create a Server Action `createFeedback` (`'use server'`) in `app/actions.ts` that reads `formData.get('message')`, appends it to an in-memory list, and calls `revalidatePath('/feedback')`.
2. Create `app/feedback/page.tsx` with a `<form action={createFeedback}>` and list of submitted messages.
3. Add `app/feedback/loading.tsx` showing `"Loading feedback..."` and `app/feedback/error.tsx` (`'use client'`) with a `"Try Again"` `reset()` button.

**Expected Output:**
Submitting the form runs on the server and updates the rendered list on `/feedback` via `revalidatePath`.

---

## Advanced

### Problem 8: Database with Prisma (Lesson 08)
**Topic:** Real Database with Prisma

**Requirements:**
1. Define a `Bookmark` model in `prisma/schema.prisma` with `id` (`Int @id @default(autoincrement())`), `title` (`String`), `url` (`String`), and `createdAt` (`DateTime @default(now())`).
2. Use a singleton `prisma` client from `lib/prisma.ts`.
3. Create a Server Component `app/bookmarks/page.tsx` that queries `prisma.bookmark.findMany({ orderBy: { createdAt: 'desc' } })` and renders the list, plus a Server Action `addBookmark` that calls `prisma.bookmark.create(...)` and `revalidatePath('/bookmarks')`.

**Expected Output:**
Adding a bookmark saves it to SQLite/PostgreSQL via Prisma and persists across server restarts.

---

### Problem 9: Authentication & Middleware (Lesson 09)
**Topic:** Authentication & Middleware

**Requirements:**
1. Create `middleware.ts` at the project root that inspects a cookie named `auth_token` using `request.cookies.get('auth_token')`.
2. Protect `/dashboard/:path*`: if `auth_token` is missing, redirect to `/login` using `NextResponse.redirect(new URL('/login', request.url))`.
3. Create `app/login/page.tsx` with a Server Action that sets the `auth_token` cookie (`cookies().set(...)`) and redirects to `/dashboard`.

**Expected Output:**
Visiting `/dashboard` without logging in redirects to `/login`; submitting the login form sets the cookie and allows access to `/dashboard`.

---

### Problem 10: Final Project Extension — Task Manager (Lesson 10)
**Topic:** Final Project — Full-Stack Task Manager & Deployment

**Requirements:**
Extend the Full-Stack Task Manager (Prisma + Server Actions + Auth) by adding **Task Status Filtering & Completion Toggle**:
1. Add a Server Action `toggleTask(id: number, done: boolean)` in `app/actions.ts` that updates the task in Prisma (`prisma.task.update`) and calls `revalidatePath('/tasks')`.
2. In `app/tasks/page.tsx`, read `searchParams` (`?status=all|pending|done`) and pass a `where` filter to `prisma.task.findMany(...)`.
3. Render filter links (`All`, `Pending`, `Done`) using `<Link>` and a toggle button per task.

**Expected Output:**
Users can filter tasks via URL query (`?status=pending` / `?status=done`) and toggle completion in the database with instant UI revalidation.
