# Beginner 04: Images, Fonts & Metadata

## 1. Optimized Images (`next/image`)
Always use `<Image>` from `next/image` instead of `<img>`. It automatically resizes and lazy-loads images for fast performance:
```tsx
import Image from "next/image";

export default function Avatar() {
  return (
    <Image
      src="/profile.png" // Located in public/profile.png
      alt="My Profile"
      width={120}
      height={120}
      className="rounded-full"
    />
  );
}
```

## 2. Google Fonts (`next/font/google`)
Load fonts with zero layout shift in `app/layout.tsx`:
```tsx
import { Inter } from "next/font/google";
const inter = Inter({ subsets: ["latin"] });

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={inter.className}>
      <body>{children}</body>
    </html>
  );
}
```

## 3. Page Metadata (SEO)
```tsx
export const metadata = {
  title: "About | My App",
  description: "Learn more about our Next.js project",
};
```
