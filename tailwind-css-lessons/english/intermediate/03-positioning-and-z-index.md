# Intermediate 03: Positioning & `z-index`

## In Simple Words
Normally, HTML elements stack one after another in document order. **Positioning** lets you break out of that normal flow—for example, pinning a `"NEW"` badge to the corner of a card, keeping a navbar stuck to the top while scrolling, or centering a modal popup over the whole screen.

When positioned elements overlap, **`z-index` (`z-10`, `z-50`)** decides which layer sits on top.

---

## Step-by-Step Examples

### 1. Pinning a Badge with `relative` + `absolute`
The parent has `relative` (the anchor), and the child has `absolute` with edge offsets (`top-2 right-2`).

```html
<div class="relative w-64 bg-white border rounded-xl p-4 shadow-sm">
  <!-- Positioned relative to the card above -->
  <span class="absolute top-3 right-3 bg-rose-500 text-white text-xs font-bold px-2 py-1 rounded-full">
    SALE
  </span>
  <h3 class="font-bold text-lg">Wireless Mouse</h3>
  <p class="text-gray-500 mt-1">$25.00</p>
</div>
```

### 2. Sticky Navbar (`sticky top-0 z-40`)
`sticky` scrolls normally until it hits `top-0`, then sticks to the top of the viewport.

```html
<header class="sticky top-0 z-40 bg-white/90 backdrop-blur border-b px-6 py-3">
  <span class="font-bold">Sticky Header</span>
</header>
```

### 3. Full-Screen Modal Overlay (`fixed inset-0 z-50`)
`fixed` stays pinned to the browser window regardless of scrolling, and `inset-0` stretches it to `top-0 right-0 bottom-0 left-0`.

```html
<div class="fixed inset-0 z-50 bg-black/50 flex items-center justify-center p-4">
  <div class="bg-white rounded-xl p-6 max-w-sm w-full shadow-xl">
    <h3 class="text-lg font-bold">Confirm Action</h3>
    <p class="text-gray-600 text-sm mt-2">Are you sure you want to continue?</p>
    <div class="mt-4 flex justify-end gap-2">
      <button class="px-4 py-2 text-sm rounded-lg border">Cancel</button>
      <button class="px-4 py-2 text-sm rounded-lg bg-blue-600 text-white">Confirm</button>
    </div>
  </div>
</div>
```

---

## Quick Reference: Positioning & Layering

| Utility | Behavior | Common Use Case |
| :--- | :--- | :--- |
| `relative` | Stays in flow; acts as anchor for `absolute` children | Card container, button with badge |
| `absolute` | Removed from flow; positioned to nearest `relative` ancestor | Corner badges, dropdown menus |
| `fixed` | Pinned to the browser viewport | Modals, floating chat buttons |
| `sticky` | Scrolls until offset (`top-0`), then sticks | Top navigation bars, table headers |
| `inset-0` | `top: 0; right: 0; bottom: 0; left: 0;` | Full-screen overlays/backdrops |
| `z-10` .. `z-50` | Controls stacking order (higher = on top) | Ensuring modals sit above navbars |

---

## Common Mistakes & Tips

> **Tip:** If your `absolute` badge flies to the corner of the entire page instead of your card, you forgot to put `relative` on the parent card!

> **Tip:** `z-index` (`z-50`) only works on positioned elements (`relative`, `absolute`, `fixed`, `sticky`) or flex/grid children.

> **Tip:** `bg-black/50` uses Tailwind's opacity modifier (`/50` = 50% opacity), which is much cleaner than writing custom `rgba()` colors.

---

## Mini Exercise
Build a **Product Card with a Floating Discount Tag**:
1. Create a `relative` card (`w-64 bg-white rounded-xl border overflow-hidden`).
2. Add an `<img>` or colored placeholder box (`h-40 bg-slate-200`).
3. Place a `"20% OFF"` badge in the top-left corner using `absolute top-2 left-2 bg-amber-400 text-amber-950 text-xs font-bold px-2.5 py-1 rounded-md`.
4. Add a sticky header above the page using `sticky top-0 z-30`.
