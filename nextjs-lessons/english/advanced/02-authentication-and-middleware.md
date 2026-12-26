# Advanced 02: Authentication & Middleware

## In Simple Words

Imagine an office building with a security desk at the front door:
- **Login (`/api/login`)** is checking your ID at reception and receiving a **visitor badge**.
- An **HTTP-Only Cookie** is a tamper-proof badge clipped to your shirt. Every time you walk to a new room, your browser automatically shows the badge to the server—and because it's marked `httpOnly: true`, malicious JavaScript on the page cannot steal it.
- **Middleware (`middleware.ts`)** is the security guard standing *in front* of the elevator. Before a request ever reaches `/dashboard`, Middleware checks if you have a valid badge. No badge? Straight back to `/login`!

---

## Step-by-Step Code Examples

### 1. Protecting Routes with `middleware.ts`

Create `middleware.ts` at the **root** of your project (next to `package.json`, *not* inside `app/`):

```ts
// middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  // Read the session cookie from the incoming request
  const token = request.cookies.get("session_token")?.value;

  // If the user visits /dashboard without a token, redirect them to /login
  if (request.nextUrl.pathname.startsWith("/dashboard") && !token) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  // Otherwise, allow the request to continue normally
  return NextResponse.next();
}

// Only run this middleware on /dashboard and its sub-routes (e.g. /dashboard/settings)
export const config = {
  matcher: ["/dashboard/:path*"],
};
```

---

### 2. Setting an HTTP-Only Cookie on Login (`app/api/login/route.ts`)

When a user submits valid credentials, attach a secure `httpOnly` cookie to the `NextResponse`:

```ts
// app/api/login/route.ts
import { NextResponse } from "next/server";

export async function POST(request: Request) {
  const { email, password } = await request.json();

  // Demo check (in production, hash passwords with bcrypt and verify against your database!)
  if (email === "admin@example.com" && password === "123456") {
    const response = NextResponse.json({ success: true });

    response.cookies.set("session_token", "valid-user-token", {
      httpOnly: true, // Prevents client-side JS (document.cookie) from reading it
      secure: process.env.NODE_ENV === "production", // HTTPS only in production
      sameSite: "lax", // Helps protect against CSRF attacks
      path: "/", // Cookie is valid across the entire site
      maxAge: 60 * 60 * 24, // Expires in 1 day (in seconds)
    });

    return response;
  }

  return NextResponse.json(
    { error: "Invalid email or password" },
    { status: 401 }
  );
}
```

---

### 3. Reading the Cookie in a Server Component (`app/dashboard/page.tsx`)

Inside any Server Component, you can also read cookies using `cookies()` from `next/headers` (which is `async` in Next.js 15+):

```tsx
// app/dashboard/page.tsx
import { cookies } from "next/headers";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
  const cookieStore = await cookies();
  const token = cookieStore.get("session_token")?.value;

  // Extra defense-in-depth check on the server
  if (!token) {
    redirect("/login");
  }

  return (
    <main className="mx-auto max-w-2xl p-8">
      <h1 className="text-2xl font-bold">Protected Dashboard</h1>
      <p className="mt-2 text-gray-600">
        You are signed in! Only authenticated users can see this page.
      </p>
    </main>
  );
}
```

---

## Auth & Middleware Quick Reference

| Concept | Purpose | Security Rule |
| :--- | :--- | :--- |
| `middleware.ts` | Runs before page/API routes match | Place at project root; use `config.matcher` so it doesn't slow down static assets. |
| `httpOnly: true` | Hides cookie from `document.cookie` | Always enable for session tokens to block XSS token theft. |
| `cookies()` (`next/headers`) | Reads/writes cookies in Server Components & Actions | Must be `await`ed in Next.js 15+. |
| **Production Auth** | Full user accounts, OAuth (Google/GitHub), hashed passwords | Consider established libraries like **Auth.js (NextAuth)** or **Clerk** for real apps. |

---

## Common Mistakes / Tips

- **Placing `middleware.ts` inside `app/`:** Next.js ignores `app/middleware.ts`. It **must** sit at the root of your project (alongside `package.json`) or inside `src/` if you use a `src/` folder.
- **Trusting only `middleware.ts` without verifying in API routes / Server Actions:** Middleware is great for fast redirects, but always verify the user's session inside your API routes and Server Actions before reading or changing sensitive database records.
- **Storing plain-text passwords in a database:** Never save raw passwords. In real applications, always hash passwords with a library like `bcryptjs` or use an auth provider.

> **Tip:** Remember to keep `matcher` specific (like `["/dashboard/:path*"]`). If you run middleware on *every* path without excluding `_next/static`, images, and `/login`, you can accidentally create an infinite redirect loop!

---

## Mini Exercise

1. Create `middleware.ts` at your project root protecting `/dashboard/:path*`.
2. Create `app/api/login/route.ts` and `app/dashboard/page.tsx`.
3. Create `app/api/logout/route.ts` that clears the cookie with `response.cookies.delete("session_token")` and returns `{ success: true }`.
4. Visit `http://localhost:3000/dashboard` in an incognito window and verify you are automatically redirected to `/login`.
