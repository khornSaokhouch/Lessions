# កម្រិតដំបូង ០៤: រូបភាព, Fonts និង Metadata

## 1. រូបភាពដែលដំណើរការលឿន (`next/image`)
ប្រើ `<Image>` ពី `next/image` ជំនួសឱ្យ `<img>` ដើម្បីឱ្យរូបភាពបើកលឿន៖
```tsx
import Image from "next/image";

export default function Avatar() {
  return (
    <Image
      src="/profile.png" // ដាក់ក្នុង public/profile.png
      alt="រូបភាពប្រវត្តិរូប"
      width={120}
      height={120}
      className="rounded-full"
    />
  );
}
```

## 2. Google Fonts (`next/font/google`)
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
  title: "អំពីខ្ញុំ | My App",
  description: "ស្វែងយល់បន្ថែមអំពីគម្រោង Next.js របស់យើង",
};
```
