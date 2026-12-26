# លំហាត់ Next.js (១០ លំហាត់)

ហ្វឹកហាត់មេរៀននីមួយៗតាមលំដាប់។ លំហាត់នីមួយៗត្រូវគ្នា 1-to-1 ជាមួយមេរៀនទាំង ១០ ក្នុងវគ្គសិក្សានេះ (**កម្រិតដំបូង ៤**, **កម្រិតមធ្យម ៣**, **កម្រិតខ្ពស់ ៣**)។ សូមព្យាយាមដោះស្រាយដោយខ្លួនឯងជាមុន មុនពេលពិនិត្យចម្លើយនៅក្នុង [ANSWERS.md](ANSWERS.md)។

---

## កម្រិតដំបូង (Beginner)

### លំហាត់ទី ១៖ មូលដ្ឋានគ្រឹះ និងការដំឡើង (មេរៀនទី ០១)
**ប្រធានបទ៖** មូលដ្ឋានគ្រឹះ និងការដំឡើងគម្រោង

**តម្រូវការ៖**
1. បង្កើតគម្រោង Next.js App Router ថ្មី (`npx create-next-app@latest`) ជាមួយ TypeScript និង Tailwind CSS។
2. កែប្រែ `app/page.tsx` ជា Server Component ដែលបង្ហាញផ្ទាំងស្វាគមន៍នៅកណ្តាល។
3. បង្ហាញចំណងជើង `"Next.js App Router"`, ឈ្មោះរបស់អ្នក, និងឆ្នាំបច្ចុប្បន្នពី server (`new Date().getFullYear()`)។

**លទ្ធផលរំពឹងទុក៖**
ការចូល `http://localhost:3000` បង្ហាញផ្ទាំងស្វាគមន៍ជាមួយចំណងជើង ឈ្មោះអ្នក និងឆ្នាំបច្ចុប្បន្ន។

---

### លំហាត់ទី ២៖ ទំព័រ, Layouts និង Routing (មេរៀនទី ០២)
**ប្រធានបទ៖** ទំព័រ, Layouts និង Routing

**តម្រូវការ៖**
1. បន្ថែម navigation bar ក្នុង `app/layout.tsx` ដោយប្រើ `<Link>` ទៅ `/` (`Home`), `/about` (`About`), និង `/blog/hello-nextjs` (`Sample Post`)។
2. បង្កើត `app/about/page.tsx`។
3. បង្កើត dynamic route `app/blog/[slug]/page.tsx` ដែលអាន `params` (`await params`) និងបង្ហាញ `Post Slug: <slug>`។

**លទ្ធផលរំពឹងទុក៖**
ការចុចរវាង `Home`, `About`, និង `Sample Post` ប្តូរទំព័រភ្លាមៗដោយមិន reload ហើយ `/blog/my-post` បង្ហាញ `Post Slug: my-post`។

---

### លំហាត់ទី ៣៖ Components, Tailwind CSS និង Server vs. Client (មេរៀនទី ០៣)
**ប្រធានបទ៖** Components, Tailwind CSS & Server vs. Client

**តម្រូវការ៖**
1. បង្កើត Server Component `components/FeatureCard.tsx` ទទួល `{ title: string; description: string }` តុបតែងដោយ Tailwind CSS។
2. បង្កើត Client Component `components/LikeButton.tsx` (`'use client'`) ដែលប្រើ `useState(0)` ដើម្បីរាប់ចំនួន Like។
3. បង្ហាញ `FeatureCard` ចំនួន ២ ក្នុង `app/page.tsx` ដោយដាក់ `LikeButton` ក្នុង card នីមួយៗ។

**លទ្ធផលរំពឹងទុក៖**
ទំព័របង្ហាញ card ២; ការចុច `"Like (0)"` លើ card មួយបង្កើនលេខតែលើ card នោះប៉ុណ្ណោះ។

---

### លំហាត់ទី ៤៖ រូបភាព, Fonts & Metadata (មេរៀនទី ០៤)
**ប្រធានបទ៖** រូបភាព, Fonts & Metadata

**តម្រូវការ៖**
1. ផ្ទុក font `Poppins` ពី `next/font/google` ក្នុង `app/layout.tsx` ហើយភ្ជាប់ទៅ `<body>`។
2. Export `metadata: Metadata` ក្នុង `app/about/page.tsx` ជាមួយ `title: 'About | My Next App'` និង `description`។
3. បង្ហាញរូបភាពដោយប្រើ `<Image>` ពី `next/image` ជាមួយ `width`, `height`, និង `alt`។

**លទ្ធផលរំពឹងទុក៖**
Tab របស់ browser លើ `/about` បង្ហាញ `"About | My Next App"`, អក្សរប្រើ Google Font, និងរូបភាពបង្ហាញដោយមាន optimization។

---

## កម្រិតមធ្យម (Intermediate)

### លំហាត់ទី ៥៖ State និងអន្តរកម្ម (មេរៀនទី ០៥)
**ប្រធានបទ៖** State និងអន្តរកម្ម

**តម្រូវការ៖**
1. បង្កើត Client Component `components/SearchFilter.tsx` (`'use client'`)។
2. ប្រើ `useState` សម្រាប់ `query` និង `level` លើបញ្ជីវគ្គសិក្សា ៤ (`{ id, title, level }`)។
3. បង្កើត `<input>` និង `<select>` (`"All"`, `"Beginner"`, `"Intermediate"`)។
4. ច្រោះបញ្ជីភ្លាមៗតាមពាក្យស្វែងរក និងកម្រិត។

**លទ្ធផលរំពឹងទុក៖**
ការវាយពាក្យ ឬប្តូរ dropdown នឹងច្រោះវគ្គសិក្សាភ្លាមៗ; បើគ្មានលទ្ធផល បង្ហាញ `"No courses found."`។

---

### លំហាត់ទី ៦៖ ទិន្នន័យ និង API Routes (មេរៀនទី ០៦)
**ប្រធានបទ៖** ទិន្នន័យ និង API Routes

**តម្រូវការ៖**
1. បង្កើត Route Handler ក្នុង `app/api/notes/route.ts` ជាមួយ array `notes` (`{ id, text }`)។
2. បង្កើត `GET` ដែលត្រឡប់ `NextResponse.json(notes)`។
3. បង្កើត `POST` ដែលអាន `await request.json()`, ពិនិត្យថា `text` មិនទទេ (ត្រឡប់ status `400` បើខ្វះ), បន្ថែម note ថ្មី, និងត្រឡប់ status `201`។

**លទ្ធផលរំពឹងទុក៖**
`GET /api/notes` ត្រឡប់បញ្ជី JSON; `POST /api/notes` ជាមួយ `{ "text": "Learn Route Handlers" }` ត្រឡប់ `201`។

---

### លំហាត់ទី ៧៖ Server Actions, Loading & Error UI (មេរៀនទី ០៧)
**ប្រធានបទ៖** Server Actions, Loading & Error UI

**តម្រូវការ៖**
1. បង្កើត Server Action `createFeedback` (`'use server'`) ក្នុង `app/actions.ts` ដែលអាន `formData.get('message')`, រក្សាទុកក្នុង list, និងហៅ `revalidatePath('/feedback')`។
2. បង្កើត `app/feedback/page.tsx` ដែលមាន `<form action={createFeedback}>` និងបញ្ជីសារ។
3. បន្ថែម `app/feedback/loading.tsx` និង `app/feedback/error.tsx` (`'use client'`) ដែលមានប៊ូតុង `"Try Again"` (`reset()`)។

**លទ្ធផលរំពឹងទុក៖**
ការបញ្ជូនទម្រង់ដំណើរការលើ server ហើយធ្វើបច្ចុប្បន្នភាពបញ្ជីលើ `/feedback` ដោយស្វ័យប្រវត្តិ។

---

## កម្រិតខ្ពស់ (Advanced)

### លំហាត់ទី ៨៖ Database ជាមួយ Prisma (មេរៀនទី ០៨)
**ប្រធានបទ៖** Database ជាមួយ Prisma

**តម្រូវការ៖**
1. កំណត់ model `Bookmark` ក្នុង `prisma/schema.prisma` (`id`, `title`, `url`, `createdAt`)។
2. ប្រើ singleton `prisma` client ពី `lib/prisma.ts`។
3. បង្កើត `app/bookmarks/page.tsx` ដែលទាញ `prisma.bookmark.findMany(...)` និង Server Action `addBookmark` ដែលហៅ `prisma.bookmark.create(...)` និង `revalidatePath('/bookmarks')`។

**លទ្ធផលរំពឹងទុក៖**
ការបន្ថែម bookmark ត្រូវបានរក្សាទុកក្នុង database ជាប់លាប់ ទោះបី restart server ក៏ដោយ។

---

### លំហាត់ទី ៩៖ Authentication & Middleware (មេរៀនទី ០៩)
**ប្រធានបទ៖** Authentication & Middleware

**តម្រូវការ៖**
1. បង្កើត `middleware.ts` នៅ root ដែលពិនិត្យ cookie `auth_token` តាម `request.cookies.get('auth_token')`។
2. ការពារ `/dashboard/:path*`៖ បើគ្មាន `auth_token` បញ្ជូនទៅ `/login` ដោយ `NextResponse.redirect(...)`។
3. បង្កើត `app/login/page.tsx` ជាមួយ Server Action ដែលកំណត់ cookie `auth_token` និង `redirect('/dashboard')`។

**លទ្ធផលរំពឹងទុក៖**
ការចូល `/dashboard` ដោយមិនទាន់ login នឹងបញ្ជូនទៅ `/login`; ការចុច Sign In កំណត់ cookie និងអនុញ្ញាតឱ្យចូល `/dashboard`។

---

### លំហាត់ទី ១០៖ ពង្រីកគម្រោងចុងក្រោយ — Task Manager (មេរៀនទី ១០)
**ប្រធានបទ៖** គម្រោងចុងក្រោយ៖ Task Manager

**តម្រូវការ៖**
ពង្រីក Task Manager (Prisma + Server Actions) ដោយបន្ថែម **ការច្រោះតាមស្ថានភាព និងការប្តូរស្ថានភាពកិច្ចការ**៖
1. បន្ថែម Server Action `toggleTask(id: number, done: boolean)` ក្នុង `app/actions.ts` ដើម្បី update `done` ក្នុង Prisma និងហៅ `revalidatePath('/tasks')`។
2. ក្នុង `app/tasks/page.tsx` អាន `searchParams` (`?status=all|pending|done`) និងបញ្ជូន `where` ទៅ `prisma.task.findMany(...)`។
3. បង្ហាញតំណភ្ជាប់ច្រោះ (`All`, `Pending`, `Done`) ដោយ `<Link>` និងប៊ូតុង toggle លើកិច្ចការនីមួយៗ។

**លទ្ធផលរំពឹងទុក៖**
អ្នកប្រើប្រាស់អាចច្រោះកិច្ចការតាម URL (`?status=pending` / `?status=done`) និងប្តូរស្ថានភាពក្នុង database ភ្លាមៗ។
