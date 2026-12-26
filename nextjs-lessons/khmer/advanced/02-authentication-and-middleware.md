# កម្រិតខ្ពស់ ០២: Authentication និង Middleware

## ពន្យល់ឱ្យងាយយល់

ស្រមៃថាគេហទំព័ររបស់អ្នកគឺជា **អគារការិយាល័យដែលមានបន្ទប់សម្ងាត់ (`/dashboard`)**៖
- **Login & HTTP-Only Cookie**: ពេលអ្នកប្រើប្រាស់បញ្ចូលអ៊ីមែល និងពាក្យសម្ងាត់ត្រឹមត្រូវ Server នឹងផ្តល់ **កាតបុគ្គលិក (Session Cookie)** ឱ្យ Browser រក្សាទុក។ `httpOnly: true` មានន័យថាកាតនេះត្រូវបានចាក់សោការពារ មិនឱ្យកូដ JavaScript ខាងក្រៅ (XSS) លួចអានបានឡើយ។
- **Middleware (`middleware.ts`)**: ប្រៀបដូចជា **សន្តិសុខឈរមុខច្រកចូលអគារ**។ រាល់ពេលអ្នកណាម្នាក់ចង់ចូល `/dashboard` សន្តិសុខ (`middleware.ts`) នឹងពិនិត្យមើលមុនគេថា តើគេមានកាត `session_token` ឬអត់? បើគ្មានទេ សន្តិសុខនឹងបញ្ជូនគេទៅទំព័រ `/login` ភ្លាម មុនពេលទំព័រ `/dashboard` ត្រូវបានផ្ទុក។

---

## ១. ការបង្កើត Middleware ការពារទំព័រ (`middleware.ts`)

បង្កើតឯកសារ `middleware.ts` នៅ **Root នៃគម្រោង** (កម្រិតដូចគ្នានឹង `package.json` មិនមែននៅក្នុង `app/` ទេ)៖

```ts
// middleware.ts (ដាក់នៅ Root នៃគម្រោង)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  // ទាញយក Cookie ឈ្មោះ session_token
  const token = request.cookies.get("session_token")?.value;

  // ពិនិត្យមើលថាអ្នកប្រើកំពុងចូល /dashboard តែគ្មាន Token
  if (request.nextUrl.pathname.startsWith("/dashboard") && !token) {
    // បញ្ជូនទៅទំព័រ /login ដោយស្វ័យប្រវត្តិ
    return NextResponse.redirect(new URL("/login", request.url));
  }

  // អនុញ្ញាតឱ្យបន្តដំណើរទៅទំព័រដែលចង់ទៅ
  return NextResponse.next();
}

// កំណត់ថា Middleware នេះដំណើរការសម្រាប់តែផ្លូវ /dashboard និងផ្លូវរងរបស់វា
export const config = {
  matcher: ["/dashboard/:path*"],
};
```

---

## ២. ការកំណត់ HTTP-Only Cookie ពេល Login (`app/api/login/route.ts`)

បង្កើត API Route សម្រាប់ផ្ទៀងផ្ទាត់ការចូលប្រើប្រាស់ និងកំណត់ Cookie៖

```ts
// app/api/login/route.ts
import { NextResponse } from "next/server";

export async function POST(request: Request) {
  const { email, password } = await request.json();

  // ឧទាហរណ៍ផ្ទៀងផ្ទាត់សាមញ្ញ (ក្នុងគម្រោងពិត ត្រូវផ្ទៀងផ្ទាត់ជាមួយ Database និង Hash Password)
  if (email === "admin@example.com" && password === "123456") {
    const response = NextResponse.json({ success: true });

    // ដាក់ Cookie ដែលមានសុវត្ថិភាព (httpOnly)
    response.cookies.set("session_token", "valid-user-token", {
      httpOnly: true, // ការពារកុំឱ្យ JavaScript ក្នុង Browser អាន Cookie នេះបាន
      secure: process.env.NODE_ENV === "production", // ប្រើ HTTPS លើ Production
      sameSite: "lax",
      path: "/",
      maxAge: 60 * 60 * 24, // មានសុពលភាព ១ ថ្ងៃ (គិតជាវិនាទី)
    });

    return response;
  }

  return NextResponse.json(
    { error: "អ៊ីមែល ឬពាក្យសម្ងាត់មិនត្រឹមត្រូវ" },
    { status: 401 }
  );
}
```

---

## ៣. ការបង្កើត Logout Route (`app/api/logout/route.ts`)

ពេលអ្នកប្រើចុច Logout យើងគ្រាន់តែលុប `session_token` Cookie ចេញ៖

```ts
// app/api/logout/route.ts
import { NextResponse } from "next/server";

export async function POST() {
  const response = NextResponse.json({ success: true });
  response.cookies.delete("session_token");
  return response;
}
```

---

## តារាងសង្ខេបគោលគំនិត Authentication & Middleware

| គោលគំនិត | ការពន្យល់ |
| :--- | :--- |
| **`middleware.ts`** | កូដដែលរត់ **មុនពេល** Request ទៅដល់ `page.tsx` ឬ `route.ts` |
| **`matcher`** | កំណត់ URL ណាខ្លះដែល Middleware ត្រូវត្រួតពិនិត្យ (ឧ. `["/dashboard/:path*"]`) |
| **`httpOnly: true`** | ការពារ Cookie ពីការលួចអានតាម `document.cookie` ក្នុង Browser |
| **`NextResponse.redirect()`** | បង្វែរទិសដៅអ្នកប្រើទៅទំព័រផ្សេង (ឧ. ទៅ `/login`) |
| **`401 Unauthorized`** | HTTP Status Code បង្ហាញថាអ្នកប្រើមិនទាន់បាន Login ឬព័ត៌មានខុស |

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** កុំភ្លេចថា `middleware.ts` ត្រូវដាក់នៅ **Root នៃគម្រោង** (ជាប់ `package.json`)! បើដាក់ក្នុង `app/middleware.ts` វានឹងមិនដំណើរការឡើយ។

- **បង្កើត Redirect Loop (វិលជុំមិនឈប់)**: បើអ្នកដាក់ `matcher: ["/:path*"]` ហើយភ្លេចលើកលែង `/login` នោះអ្នកប្រើដែលទៅ `/login` នឹងត្រូវ Redirect ទៅ `/login` ម្តងហើយម្តងទៀតរហូតគាំង Browser។
- **រក្សាទុកពាក្យសម្ងាត់ជាអក្សរធម្មតា (Plain Text) ក្នុង Database**: ក្នុងគម្រោងពិតប្រាកដ ត្រូវប្រើ Library ដូចជា `bcryptjs` ដើម្បី Hash ពាក្យសម្ងាត់មុនរក្សាទុក ឬប្រើប្រព័ន្ធ Auth ស្រាប់ដូចជា **NextAuth / Auth.js** ឬ **Clerk**។

---

## លំហាត់អនុវត្ត

1. បង្កើត `middleware.ts` នៅ Root នៃគម្រោង ដើម្បីការពារ `/dashboard/:path*`។
2. បង្កើតទំព័រ `app/dashboard/page.tsx` និងទំព័រ `app/login/page.tsx`។
3. សាកល្បងបើក `http://localhost:3000/dashboard` ដោយផ្ទាល់ — អ្នកត្រូវតែឃើញវាបញ្ជូនទៅ `/login` ដោយស្វ័យប្រវត្តិ។
4. បង្កើត `/api/login` និង `/api/logout` រួចភ្ជាប់ Form នៅក្នុង `app/login/page.tsx` ដើម្បីសាកល្បង Login ចូល `/dashboard`។
