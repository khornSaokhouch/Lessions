# Tailwind CSS Homework (10 Problems)

Practice what you learned across all **10 lessons**! Complete each problem using Tailwind CSS utility classes, then check your solutions in [ANSWERS.md](./ANSWERS.md).

---

## Beginner (4 Problems)

### Problem 1: Setup & Utility Classes (Lesson: Beginner 01)
Build a primary action button using only Tailwind utility classes:
1. Use a blue background (`bg-blue-600`) and white text (`text-white`).
2. Add horizontal padding `px-5`, vertical padding `py-2.5`, and medium font weight (`font-medium`).
3. Round the corners with `rounded-lg`.

**Expected Output:**
- A styled blue button labeled `Get Started` with balanced padding and rounded corners.

---

### Problem 2: Colors, Spacing & Typography (Lesson: Beginner 02)
Create an announcement banner with clean typography and spacing:
1. Use a soft emerald background (`bg-emerald-50`), emerald text (`text-emerald-900`), and padding `p-5`.
2. Add a bold heading (`text-lg font-bold`) reading `New Course Available`.
3. Add a paragraph below (`mt-1 text-sm text-emerald-700 leading-relaxed`) reading `Learn Tailwind CSS v4 from scratch with 10 hands-on lessons.`

**Expected Output:**
- A readable, well-spaced emerald announcement box with clear hierarchy between heading and body text.

---

### Problem 3: Borders, Shadows & Rounded Corners (Lesson: Beginner 03)
Style a user profile card with depth and structure:
1. White background (`bg-white`), padding `p-6`, rounded corners `rounded-2xl`, `border border-slate-200`, and `shadow-md`.
2. Include a circular avatar (`size-12 rounded-full bg-indigo-100 text-indigo-700 font-bold flex items-center justify-center`) showing `AK`.
3. Display the user's name (`Sokha`) and role (`Frontend Developer`) next to or below the avatar.

**Expected Output:**
- A crisp white card with a subtle border, soft shadow, and circular initials avatar.

---

### Problem 4: Sizing — Width & Height (Lesson: Beginner 04)
Create a two-column page layout inside a centered container:
1. Wrap the layout in a container with `max-w-4xl mx-auto p-4`.
2. Place a `flex gap-4` wrapper inside it.
3. Add a sidebar (`w-1/3 bg-slate-100 p-4 rounded-lg min-h-48`) labeled `Sidebar` and a main panel (`w-2/3 bg-white border border-slate-200 p-4 rounded-lg min-h-48`) labeled `Main Content`.

**Expected Output:**
- A centered layout (max 896px wide) with a 33% sidebar on the left and a 67% main content area on the right.

---

## Intermediate (3 Problems)

### Problem 5: Flexbox & Grid (Lesson: Intermediate 01)
Build a responsive 3-column feature card grid:
1. Use CSS Grid (`grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`).
2. Render 3 feature cards (`bg-white p-6 rounded-xl border border-slate-200 shadow-sm`), each with a title (`Fast`, `Responsive`, `Modern`) and a short description.

**Expected Output:**
- 1 column on mobile, 2 columns on medium screens (`md`), and 3 columns on large screens (`lg`) with even `24px` (`gap-6`) spacing.

---

### Problem 6: Responsive Design & Hover States (Lesson: Intermediate 02)
Create an interactive product card that adapts to screen size and responds to hover:
1. Stack vertically on mobile (`flex flex-col`) and switch to horizontal on tablet+ (`md:flex-row`).
2. Add smooth transitions (`transition duration-200 hover:shadow-lg hover:border-blue-400`).
3. Inside, include a button with `bg-blue-600 text-white px-4 py-2 rounded-lg transition hover:bg-blue-700 active:scale-95`.

**Expected Output:**
- Mobile shows a vertical card; `md` and wider show a horizontal layout. Hovering lifts the shadow and highlights the border; clicking the button slightly scales it down.

---

### Problem 7: Positioning & `z-index` (Lesson: Intermediate 03)
Create a pricing card with a pinned `"POPULAR"` badge:
1. Make the card `relative bg-white border-2 border-indigo-600 rounded-2xl p-6 max-w-xs`.
2. Pin a badge in the top-right corner (`absolute -top-3 right-4 bg-indigo-600 text-white text-xs font-bold px-3 py-1 rounded-full z-10`) with text `POPULAR`.
3. Add plan title `Pro Plan`, price `$19/mo`, and a feature list.

**Expected Output:**
- The `POPULAR` pill sits cleanly overlapping the top-right border of the card above other card content.

---

## Advanced (3 Problems)

### Problem 8: Dark Mode & Custom Theme (Lesson: Advanced 01)
Configure a custom brand color in Tailwind v4 and build a dark-mode-ready card:
1. In CSS, import Tailwind and define `--color-brand: #4f46e5;` inside `@theme`.
2. Create a card `<div class="bg-white dark:bg-slate-900 text-slate-900 dark:text-slate-100 border border-slate-200 dark:border-slate-700 p-6 rounded-xl">` with a heading, muted description (`text-slate-600 dark:text-slate-400`), and a button using `bg-brand text-white px-4 py-2 rounded-lg`.

**Expected Output:**
- Light mode shows white card with dark text; dark mode switches to slate-900 background with light text while keeping the custom `brand` button color.

---

### Problem 9: Final Project — SaaS Landing Page Section (Lesson: Advanced 02)
Build a sticky navbar + hero section for a SaaS landing page:
1. **Navbar:** `sticky top-0 z-40 bg-white/90 backdrop-blur border-b border-slate-200` with brand name `CloudFlow`, 3 hidden-on-mobile links (`hidden md:flex gap-6`), and a `Get Started` button.
2. **Hero:** Centered container (`max-w-4xl mx-auto text-center py-20 px-6`) with a large bold headline (`text-4xl md:text-5xl font-extrabold`), subtitle, and two CTA buttons (`Start Free` and `Live Demo`).

**Expected Output:**
- Navbar stays pinned to the top on scroll with a frosted glass effect; Hero is centered and responsive across mobile and desktop.

---

### Problem 10: Animations & Reusable Components (Lesson: Advanced 03)
Build a loading state and an animated hover card:
1. **Loading Spinner:** `size-6 border-2 border-blue-600 border-t-transparent rounded-full animate-spin` next to `Loading...`.
2. **Skeleton Card:** A card with `animate-pulse` containing 2 placeholder bars (`h-4 bg-slate-200 rounded`).
3. **Lifting Card:** A card with `transition-all duration-300 hover:-translate-y-1 hover:shadow-lg`.

**Expected Output:**
- Spinner rotates continuously, skeleton bars pulse gently, and the interactive card smoothly lifts upward by 4px on hover.
