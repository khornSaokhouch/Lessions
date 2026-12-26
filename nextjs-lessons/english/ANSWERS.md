# Next.js Homework Answers (10 Solutions)

Complete, working solutions for all 10 problems in [HOMEWORK.md](HOMEWORK.md) using the Next.js App Router & TypeScript.

---

## Beginner

### Answer 1: Basics & Project Setup

```tsx
// app/page.tsx
export default function HomePage() {
  const studentName = 'Sokha';
  const currentYear = new Date().getFullYear();

  return (
    <main className="flex min-h-screen items-center justify-center bg-slate-50 p-6">
      <div className="rounded-2xl border bg-white p-8 text-center shadow-sm">
        <h1 className="text-3xl font-bold text-slate-900">Next.js App Router</h1>
        <p className="mt-2 text-slate-600">
          Welcome, {studentName}! Server year: {currentYear}
        </p>
      </div>
    </main>
  );
}
```

**Explanation:** `app/page.tsx` is a React Server Component by default, so `new Date().getFullYear()` runs on the server and sends clean HTML to the browser.

---

### Answer 2: Pages, Layouts & Routing

```tsx
// app/layout.tsx
import Link from 'next/link';
import './globals.css';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body className="min-h-screen bg-white text-slate-900">
        <nav className="flex gap-6 border-b px-6 py-4 font-medium">
          <Link href="/">Home</Link>
          <Link href="/about">About</Link>
          <Link href="/blog/hello-nextjs">Sample Post</Link>
        </nav>
        <div className="p-6">{children}</div>
      </body>
    </html>
  );
}
```

```tsx
// app/about/page.tsx
export default function AboutPage() {
  return (
    <main>
      <h1 className="text-2xl font-bold">About Us</h1>
      <p className="mt-2 text-slate-600">Built with Next.js App Router.</p>
    </main>
  );
}
```

```tsx
// app/blog/[slug]/page.tsx
export default async function BlogPostPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;

  return (
    <main>
      <h1 className="text-2xl font-bold">Post Slug: {slug}</h1>
    </main>
  );
}
```

**Explanation:** `app/layout.tsx` wraps every route so the `<nav>` persists across navigations, while `[slug]` captures dynamic URL segments via `params`.

---

### Answer 3: Components, Tailwind CSS & Server vs. Client

```tsx
// components/LikeButton.tsx
'use client';

import { useState } from 'react';

export function LikeButton() {
  const [likes, setLikes] = useState(0);

  return (
    <button
      onClick={() => setLikes((n) => n + 1)}
      className="mt-3 rounded-lg bg-blue-600 px-3 py-1.5 text-sm font-medium text-white hover:bg-blue-700"
    >
      Like ({likes})
    </button>
  );
}
```

```tsx
// components/FeatureCard.tsx
import { LikeButton } from './LikeButton';

interface FeatureCardProps {
  title: string;
  description: string;
}

export function FeatureCard({ title, description }: FeatureCardProps) {
  return (
    <div className="rounded-xl border p-5 shadow-sm">
      <h2 className="text-lg font-semibold">{title}</h2>
      <p className="mt-1 text-sm text-slate-600">{description}</p>
      <LikeButton />
    </div>
  );
}
```

```tsx
// app/page.tsx
import { FeatureCard } from '@/components/FeatureCard';

export default function HomePage() {
  return (
    <main className="grid gap-4 md:grid-cols-2">
      <FeatureCard
        title="Server Components"
        description="Zero client JS bundle for static UI."
      />
      <FeatureCard
        title="Client Components"
        description="Interactive state with 'use client'."
      />
    </main>
  );
}
```

**Explanation:** Only `LikeButton` needs `'use client'` because it uses `useState`. `FeatureCard` remains a Server Component that embeds the interactive button.

---

### Answer 4: Images, Fonts & Metadata

```tsx
// app/layout.tsx
import { Poppins } from 'next/font/google';
import './globals.css';

const poppins = Poppins({
  subsets: ['latin'],
  weight: ['400', '600', '700'],
});

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body className={poppins.className}>{children}</body>
    </html>
  );
}
```

```tsx
// app/about/page.tsx
import type { Metadata } from 'next';
import Image from 'next/image';

export const metadata: Metadata = {
  title: 'About | My Next App',
  description: 'Learn more about our Next.js course project.',
};

export default function AboutPage() {
  return (
    <main className="p-6">
      <h1 className="text-2xl font-bold">About This App</h1>
      <Image
        src="/globe.svg"
        alt="Globe icon"
        width={120}
        height={120}
        className="mt-4"
      />
    </main>
  );
}
```

**Explanation:** `next/font/google` self-hosts the font at build time with zero layout shift, `metadata` sets SEO tags per route, and `<Image>` prevents layout shift using explicit `width` and `height`.

---

## Intermediate

### Answer 5: State & Interactivity

```tsx
// components/SearchFilter.tsx
'use client';

import { useState } from 'react';

const COURSES = [
  { id: 1, title: 'Next.js Basics', level: 'Beginner' },
  { id: 2, title: 'Tailwind Layout Mastery', level: 'Beginner' },
  { id: 3, title: 'API Routes & Actions', level: 'Intermediate' },
  { id: 4, title: 'Full-Stack Auth', level: 'Intermediate' },
];

export function SearchFilter() {
  const [query, setQuery] = useState('');
  const [level, setLevel] = useState('All');

  const filtered = COURSES.filter((course) => {
    const matchesQuery = course.title.toLowerCase().includes(query.toLowerCase());
    const matchesLevel = level === 'All' || course.level === level;
    return matchesQuery && matchesLevel;
  });

  return (
    <section className="max-w-md space-y-4">
      <div className="flex gap-2">
        <input
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          placeholder="Search courses..."
          className="flex-1 rounded border px-3 py-2"
        />
        <select
          value={level}
          onChange={(e) => setLevel(e.target.value)}
          className="rounded border px-3 py-2"
        >
          <option value="All">All</option>
          <option value="Beginner">Beginner</option>
          <option value="Intermediate">Intermediate</option>
        </select>
      </div>

      {filtered.length === 0 ? (
        <p className="text-slate-500">No courses found.</p>
      ) : (
        <ul className="space-y-2">
          {filtered.map((c) => (
            <li key={c.id} className="rounded border p-3">
              <strong>{c.title}</strong> — <span className="text-sm">{c.level}</span>
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

**Explanation:** Two `useState` hooks control the search input and level dropdown, and `filtered` derives the matching courses on every render.

---

### Answer 6: Data & API Routes

```ts
// app/api/notes/route.ts
import { NextResponse } from 'next/server';

interface Note {
  id: number;
  text: string;
}

const notes: Note[] = [
  { id: 1, text: 'First API note' },
];

export async function GET() {
  return NextResponse.json(notes);
}

export async function POST(request: Request) {
  const body = await request.json();
  const text = typeof body?.text === 'string' ? body.text.trim() : '';

  if (!text) {
    return NextResponse.json(
      { error: 'Note text is required' },
      { status: 400 }
    );
  }

  const newNote: Note = { id: Date.now(), text };
  notes.push(newNote);

  return NextResponse.json(newNote, { status: 201 });
}
```

**Explanation:** App Router Route Handlers export named HTTP method functions (`GET`, `POST`) and return `NextResponse.json()` with appropriate HTTP status codes (`400` for bad input, `201` for created).

---

### Answer 7: Server Actions, Loading & Error UI

```ts
// app/actions.ts
'use server';

import { revalidatePath } from 'next/cache';

const feedbackList: string[] = [];

export async function getFeedbackList(): Promise<string[]> {
  return feedbackList;
}

export async function createFeedback(formData: FormData) {
  const message = String(formData.get('message') ?? '').trim();
  if (!message) {
    throw new Error('Feedback message cannot be empty.');
  }
  feedbackList.unshift(message);
  revalidatePath('/feedback');
}
```

```tsx
// app/feedback/page.tsx
import { createFeedback, getFeedbackList } from '@/app/actions';

export default async function FeedbackPage() {
  const items = await getFeedbackList();

  return (
    <main className="max-w-md space-y-4 p-6">
      <h1 className="text-2xl font-bold">Feedback</h1>
      <form action={createFeedback} className="flex gap-2">
        <input
          name="message"
          placeholder="Write feedback..."
          className="flex-1 rounded border px-3 py-2"
        />
        <button type="submit" className="rounded bg-slate-900 px-4 py-2 text-white">
          Send
        </button>
      </form>

      <ul className="space-y-2">
        {items.map((msg, i) => (
          <li key={i} className="rounded border p-2">{msg}</li>
        ))}
      </ul>
    </main>
  );
}
```

```tsx
// app/feedback/loading.tsx
export default function Loading() {
  return <p className="p-6 text-slate-500">Loading feedback...</p>;
}
```

```tsx
// app/feedback/error.tsx
'use client';

export default function Error({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div className="p-6">
      <p className="text-red-600">{error.message}</p>
      <button onClick={() => reset()} className="mt-2 rounded border px-3 py-1">
        Try Again
      </button>
    </div>
  );
}
```

**Explanation:** `'use server'` runs `createFeedback` securely on the server, `revalidatePath('/feedback')` refreshes the Server Component data, and `loading.tsx`/`error.tsx` provide automatic Suspense and Error Boundaries.

---

## Advanced

### Answer 8: Database with Prisma

```prisma
// prisma/schema.prisma
model Bookmark {
  id        Int      @id @default(autoincrement())
  title     String
  url       String
  createdAt DateTime @default(now())
}
```

```ts
// lib/prisma.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const prisma = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma;
}
```

```tsx
// app/bookmarks/page.tsx
import { revalidatePath } from 'next/cache';
import { prisma } from '@/lib/prisma';

async function addBookmark(formData: FormData) {
  'use server';
  const title = String(formData.get('title') ?? '').trim();
  const url = String(formData.get('url') ?? '').trim();
  if (!title || !url) return;

  await prisma.bookmark.create({ data: { title, url } });
  revalidatePath('/bookmarks');
}

export default async function BookmarksPage() {
  const bookmarks = await prisma.bookmark.findMany({
    orderBy: { createdAt: 'desc' },
  });

  return (
    <main className="max-w-lg space-y-4 p-6">
      <h1 className="text-2xl font-bold">Bookmarks</h1>
      <form action={addBookmark} className="flex flex-col gap-2">
        <input name="title" placeholder="Title" className="rounded border px-3 py-2" />
        <input name="url" placeholder="https://..." className="rounded border px-3 py-2" />
        <button type="submit" className="rounded bg-blue-600 px-4 py-2 text-white">
          Save Bookmark
        </button>
      </form>

      <ul className="space-y-2">
        {bookmarks.map((b) => (
          <li key={b.id} className="rounded border p-3">
            <a href={b.url} target="_blank" className="font-medium text-blue-600 underline">
              {b.title}
            </a>
          </li>
        ))}
      </ul>
    </main>
  );
}
```

**Explanation:** The singleton `prisma` instance avoids exhausting connections during hot-reload, while the Server Component queries the database directly and `addBookmark` persists new rows.

---

### Answer 9: Authentication & Middleware

```ts
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('auth_token')?.value;

  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*'],
};
```

```tsx
// app/login/page.tsx
import { cookies } from 'next/headers';
import { redirect } from 'next/navigation';

async function loginAction(formData: FormData) {
  'use server';
  const email = String(formData.get('email') ?? '').trim();
  if (!email) return;

  const cookieStore = await cookies();
  cookieStore.set('auth_token', 'demo-session-token', {
    httpOnly: true,
    path: '/',
  });

  redirect('/dashboard');
}

export default function LoginPage() {
  return (
    <main className="mx-auto max-w-sm p-6">
      <h1 className="text-2xl font-bold">Login</h1>
      <form action={loginAction} className="mt-4 flex flex-col gap-3">
        <input name="email" type="email" placeholder="Email" className="rounded border px-3 py-2" required />
        <button type="submit" className="rounded bg-slate-900 px-4 py-2 text-white">
          Sign In
        </button>
      </form>
    </main>
  );
}
```

**Explanation:** `middleware.ts` runs before protected `/dashboard/*` routes render, redirecting unauthenticated users to `/login`. Setting an `httpOnly` cookie in a Server Action grants access.

---

### Answer 10: Final Project Extension — Task Manager

```ts
// app/actions.ts
'use server';

import { revalidatePath } from 'next/cache';
import { prisma } from '@/lib/prisma';

export async function toggleTask(id: number, done: boolean) {
  await prisma.task.update({
    where: { id },
    data: { done: !done },
  });
  revalidatePath('/tasks');
}
```

```tsx
// app/tasks/page.tsx
import Link from 'next/link';
import { prisma } from '@/lib/prisma';
import { toggleTask } from '@/app/actions';

export default async function TasksPage({
  searchParams,
}: {
  searchParams: Promise<{ status?: string }>;
}) {
  const { status = 'all' } = await searchParams;

  const where =
    status === 'done'
      ? { done: true }
      : status === 'pending'
      ? { done: false }
      : undefined;

  const tasks = await prisma.task.findMany({
    where,
    orderBy: { createdAt: 'desc' },
  });

  return (
    <main className="mx-auto max-w-lg space-y-4 p-6">
      <h1 className="text-2xl font-bold">Task Manager</h1>

      <div className="flex gap-3 text-sm">
        <Link href="/tasks?status=all" className="underline">All</Link>
        <Link href="/tasks?status=pending" className="underline">Pending</Link>
        <Link href="/tasks?status=done" className="underline">Done</Link>
      </div>

      <ul className="space-y-2">
        {tasks.map((task) => (
          <li key={task.id} className="flex items-center justify-between rounded border p-3">
            <span className={task.done ? 'line-through text-slate-400' : ''}>
              {task.title}
            </span>
            <form action={toggleTask.bind(null, task.id, task.done)}>
              <button type="submit" className="rounded border px-2 py-1 text-xs">
                {task.done ? 'Undo' : 'Complete'}
              </button>
            </form>
          </li>
        ))}
      </ul>
    </main>
  );
}
```

**Explanation:** `searchParams` drives the Prisma `where` clause on the server, while `toggleTask.bind(null, task.id, task.done)` passes task arguments into the Server Action and revalidates `/tasks`.
