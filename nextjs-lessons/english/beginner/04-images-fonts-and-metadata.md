# Beginner 04: Images, Fonts & Metadata

## In Simple Words

Imagine publishing a magazine:
- **Images (`next/image`)** are like high-resolution photos automatically resized to fit each page—so readers don't have to download a giant 5 MB poster just to see a tiny profile icon.
- **Fonts (`next/font/google`)** are like embedding your typography right into the print file—so text doesn't flash in one font and suddenly jump to another while loading (called *Cumulative Layout Shift*).
- **Metadata (`metadata`)** is the book cover and summary on the back—it tells Google, social media sites, and browser tabs what your page is called and what it is about.

---

## Step-by-Step Code Examples

### 1. Optimized Images with `next/image`

Place local images inside the `public/` folder (for example, `public/avatar.png`), then reference them starting with `/` using `<Image>`:

```tsx
// components/ProfileHeader.tsx
import Image from "next/image";

export default function ProfileHeader() {
  return (
    <div className="flex items-center gap-4 rounded-xl border bg-white p-4">
      <Image
        src="/avatar.png"       // Points to public/avatar.png
        alt="Profile picture"   // Required for accessibility & SEO
        width={80}              // Intrinsic width in pixels
        height={80}             // Intrinsic height in pixels
        className="rounded-full object-cover"
        priority                // Loads immediately if visible at the top of the page
      />
      <div>
        <h2 className="text-lg font-bold">Alex Rivera</h2>
        <p className="text-sm text-gray-600">Full-Stack Developer</p>
      </div>
    </div>
  );
}
```

---

### 2. Loading Google Fonts with `next/font/google`

Next.js downloads Google Fonts at build time and self-hosts them automatically. Configure your font once in `app/layout.tsx`:

```tsx
// app/layout.tsx
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import "./globals.css";

// Load the Inter font with the Latin character subset
const inter = Inter({ subsets: ["latin"] });

// Default metadata for the entire app
export const metadata: Metadata = {
  title: "TaskFlow | Organize Your Day",
  description: "A fast, modern task manager built with Next.js.",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    // Apply the font class to <html> so every page inherits it
    <html lang="en" className={inter.className}>
      <body className="bg-gray-50 text-gray-900">{children}</body>
    </html>
  );
}
```

---

### 3. Per-Page SEO Metadata (`app/about/page.tsx`)

Any Server Component `page.tsx` can export its own `metadata` object to override the browser tab title and description for that specific page:

```tsx
// app/about/page.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "About | TaskFlow",
  description: "Learn how TaskFlow helps you stay focused and productive.",
};

export default function AboutPage() {
  return (
    <main className="mx-auto max-w-2xl p-10">
      <h1 className="text-3xl font-bold">About TaskFlow</h1>
      <p className="mt-3 text-gray-600">Built with Next.js App Router.</p>
    </main>
  );
}
```

---

## Quick Reference: Media & SEO Rules

| Feature | Import / Export | Key Requirement |
| :--- | :--- | :--- |
| **Local Images** | `import Image from "next/image"` | File goes in `public/`, `src="/file.png"`, must set `alt`, `width`, `height` (or `fill`). |
| **External Images** | `import Image from "next/image"` | Must allow the domain in `next.config.ts` under `images.remotePatterns`. |
| **Google Fonts** | `import { Inter } from "next/font/google"` | Call at module scope and apply `.className` to `<html>` or `<body>`. |
| **Page Metadata** | `export const metadata: Metadata = { ... }` | Works **only** in Server Components (`page.tsx` or `layout.tsx`), not `"use client"` files. |

---

## Common Mistakes / Tips

- **Writing `src="/public/avatar.png"`:** Files in `public/` are served from the root `/`, so the correct path is `src="/avatar.png"`, **not** `/public/avatar.png`.
- **Exporting `metadata` in a `"use client"` file:** Next.js will throw a build error if you export `metadata` from a Client Component. Keep `page.tsx` as a Server Component and import interactive parts inside it.
- **Using an external image URL without configuring `next.config.ts`:** If you pass `https://images.unsplash.com/...` to `<Image>`, Next.js blocks it by default for security until you add the hostname to `images.remotePatterns` in `next.config.ts`.

> **Tip:** Always give `<Image>` a descriptive `alt` text (for example, `alt="Alex Rivera's profile photo"` instead of `alt="image"`). Screen readers rely on it for visually impaired users, and search engines use it to understand your page.

---

## Mini Exercise

1. Place any `.png` or `.jpg` image inside your `public/` folder (for example, `public/banner.png`).
2. Render it on `app/page.tsx` using `<Image>` from `next/image` with `width`, `height`, `alt`, and rounded corners (`className="rounded-xl"`).
3. Update `app/layout.tsx` to load a Google Font (try `Poppins` or `Plus_Jakarta_Sans` from `next/font/google`).
4. Add custom `metadata` (`title` and `description`) to `app/about/page.tsx` and check the browser tab title when you visit `/about`.
