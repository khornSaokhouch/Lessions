# Advanced 02: Authentication & Middleware

## 1. Protecting Routes with `middleware.ts`

Create `middleware.ts` at the **root** of your project (next to `package.json`).
It runs **before** a request reaches any page!

```ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const token = request.cookies.get("session_token")?.value;

  // Redirect unauthenticated users away from /dashboard
  if (request.nextUrl.pathname.startsWith("/dashboard") && !token) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

---

## 2. Setting an HTTP-Only Cookie on Login (`app/api/login/route.ts`)

```ts
import { NextResponse } from "next/server";

export async function POST(request: Request) {
  const { email, password } = await request.json();

  if (email === "admin@example.com" && password === "123456") {
    const response = NextResponse.json({ success: true });
    response.cookies.set("session_token", "valid-user-token", {
      httpOnly: true,
      path: "/",
      maxAge: 60 * 60 * 24, // 1 day
    });
    return response;
  }

  return NextResponse.json({ error: "Invalid credentials" }, { status: 401 });
}
```

## Mini Exercise
Create a `/api/logout` route that deletes `session_token` using `response.cookies.delete("session_token")`.
