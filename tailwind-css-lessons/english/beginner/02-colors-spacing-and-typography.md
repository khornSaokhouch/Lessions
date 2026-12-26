# Beginner 02: Colors, Spacing & Typography

## In Simple Words
Good design comes down to three basics: **Colors** (what catches the eye), **Spacing** (giving elements breathing room), and **Typography** (making text easy to read). Tailwind gives you a carefully designed palette of colors (`slate`, `blue`, `emerald`, `rose`), a consistent spacing scale (`p-*`, `m-*`, `gap-*`), and clean font utilities (`text-lg`, `font-bold`, `leading-relaxed`).

---

## Step-by-Step Examples

### 1. Color Shades (`50` to `950`)
Every Tailwind color has shades from `50` (very light) to `950` (very dark). Light shades work great for backgrounds, and dark shades work great for text.

```html
<!-- Soft background (100) paired with dark readable text (800) -->
<div class="bg-indigo-100 text-indigo-800 p-4 rounded-lg">
  New course module unlocked!
</div>
```

### 2. Margin (`m-*`) vs Padding (`p-*`) & `space-y-*`
- **Padding (`p`)** adds space **inside** the box.
- **Margin (`m`)** adds space **outside** the box.
- **`space-y-4`** automatically adds vertical space between child elements!

```html
<article class="bg-white p-6 m-4 space-y-3">
  <h2 class="text-2xl font-bold text-gray-900">Learning Tailwind</h2>
  <p class="text-base text-gray-600 leading-relaxed">
    Consistent spacing makes any page look clean and professional.
  </p>
  <p class="text-sm text-gray-400">Updated 5 minutes ago</p>
</article>
```

### 3. Centering a Block with `mx-auto`
Combine a max-width (`max-w-md`) with horizontal auto margin (`mx-auto`) to center a container on the page.

```html
<section class="max-w-md mx-auto p-6 bg-slate-50">
  <h3 class="text-xl font-semibold tracking-tight text-slate-900">Centered Card</h3>
  <p class="mt-2 text-slate-600">This box is centered horizontally.</p>
</section>
```

---

## Quick Reference: Colors, Spacing & Typography

| Category | Utility | Example / Meaning |
| :--- | :--- | :--- |
| Padding | `p-4`, `px-6`, `pt-2` | All sides `16px`, left/right `24px`, top `8px` |
| Margin | `m-4`, `mt-6`, `mx-auto` | All sides `16px`, top `24px`, center horizontally |
| Child Spacing | `space-y-4`, `space-x-2` | Gap between vertical or horizontal siblings |
| Font Size | `text-sm`, `text-base`, `text-2xl` | `14px`, `16px`, `24px` |
| Font Weight | `font-normal`, `font-semibold`, `font-bold` | `400`, `600`, `700` |
| Text Alignment | `text-left`, `text-center`, `text-right` | Horizontal text alignment |

---

## Common Mistakes & Tips

> **Tip:** Use `space-y-4` on a parent container instead of adding `mb-4` to every single paragraph inside it—it keeps your HTML cleaner and avoids extra margin on the last item.

> **Tip:** For long paragraphs, add `leading-relaxed` (line-height `1.625`) and `text-gray-600` instead of pure black `#000` so text is much easier on the eyes.

> **Tip:** Remember `mx-auto` only centers a block element if it has a width smaller than its parent (like `max-w-md` or `w-64`).

---

## Mini Exercise
Build a clean **Blog Post Preview**:
1. Create an `<article>` centered on the page with `max-w-lg mx-auto p-6 bg-white space-y-3`.
2. Add a small category label (`text-xs font-bold uppercase tracking-wider text-blue-600`).
3. Add a title (`text-2xl font-bold text-slate-900`).
4. Add a summary paragraph (`text-slate-600 leading-relaxed`).
