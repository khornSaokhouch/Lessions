# កម្រិតខ្ពស់ ០២: Authentication និង Middleware

## 1. ការពារទំព័រដោយ `middleware.ts`

បង្កើត `middleware.ts` នៅ **root** នៃគម្រោង (ជាប់ `package.json`)។
វាដំណើរការ **មុនពេល** សំណើចូលដល់ទំព័រណាមួយ!

```ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const token = request.cookies.get("session_token")?.value;

  // បញ្ជូនអ្នកដែលមិនទាន់ Login ទៅ /login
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

## 2. ការកំណត់ HTTP-Only Cookie ពេល Login (`app/api/login/route.ts`)

```ts
import { NextResponse } from "next/server";

export async function POST(request: Request) {
  const { email, password } = await request.json();

  if (email === "admin@example.com" && password === "123456") {
    const response = NextResponse.json({ success: true });
    response.cookies.set("session_token", "valid-user-token", {
      httpOnly: true,
      path: "/",
      maxAge: 60 * 60 * 24, // ១ ថ្ងៃ
    });
    return response;
  }

  return NextResponse.json({ error: "អ៊ីមែល ឬពាក្យសម្ងាត់មិនត្រឹមត្រូវ" }, { status: 401 });
}
```

## លំហាត់អនុវត្ត
បង្កើត `/api/logout` route ដែលលុប `session_token` ដោយប្រើ `response.cookies.delete("session_token")`។
