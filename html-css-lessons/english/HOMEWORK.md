# HTML & CSS Homework (10 Problems)

Complete all **10 homework problems** below—each problem corresponds directly to one of the 10 lessons in this course (**4 Beginner**, **3 Intermediate**, **3 Advanced**).

Save your work as `.html` (and `.css` if separated) files and open them in your browser to verify the output. Check [ANSWERS.md](./ANSWERS.md) only after attempting each problem yourself.

---

## Beginner (4 Problems)

### Problem 1: Personal Bio Page (Lesson: Beginner 01 — HTML Structure & Tags)
Create a valid HTML5 document (`bio.html`) introducing yourself or a fictional character.

**Requirements:**
1. Include `<!DOCTYPE html>`, `<html lang="en">`, `<head>` (with `UTF-8` charset, viewport meta tag, and `<title>`), and `<body>`.
2. Use one `<h1>` for the person's full name and two `<h2>` headings (`About Me` and `Goals`).
3. Write at least two `<p>` paragraphs using `<strong>` for key words and `<em>` for emphasis.
4. Separate the sections with `<hr>` and use `<br>` inside an address or quote block.

**Expected Output:**
A clean, well-structured webpage with a browser tab title, a main heading, two subsections separated by a horizontal line, bold/italicized text, and a line break.

---

### Problem 2: Favorite Resources & Recipe Page (Lesson: Beginner 02 — Links, Images & Lists)
Create an HTML page (`resources.html`) that showcases your favorite learning websites and a step-by-step morning routine.

**Requirements:**
1. Display an image (`<img>`) with a valid `src` (you can use a placeholder URL like `https://via.placeholder.com/300x180`), descriptive `alt` text, and `width="300"`.
2. Create an unordered list (`<ul>`) of **3 useful websites** where each `<li>` contains an `<a>` link that opens in a new tab (`target="_blank"` and `rel="noopener noreferrer"`).
3. Create an ordered list (`<ol>`) of **4 sequential steps** for a morning study routine.

**Expected Output:**
An image with alt text, a bulleted list of 3 clickable external links opening in new tabs, and a numbered list of 4 steps.

---

### Problem 3: Course Registration Form (Lesson: Beginner 03 — Forms & Inputs)
Build an accessible registration form (`register.html`) for a coding bootcamp.

**Requirements:**
1. Use `<form action="#" method="post">`.
2. Include labeled inputs (`<label for="...">` matching `id`) for:
   - Full Name (`type="text"`, `required`, `placeholder`)
   - Email (`type="email"`, `required`)
   - Password (`type="password"`, `minlength="6"`, `required`)
3. Add a `<select>` dropdown for choosing a track (`HTML & CSS`, `JavaScript`, `TypeScript`).
4. Add a `<textarea>` for "Why do you want to join?" and a checkbox (`type="checkbox"`, `required`) for agreeing to the terms.
5. Include a `<button type="submit">Register</button>`.

**Expected Output:**
A functional form in the browser that prevents submission if required fields are empty or if the email format is invalid / password is shorter than 6 characters.

---

### Problem 4: Styled Quote & Announcement Banner (Lesson: Beginner 04 — CSS Basics: Colors & Fonts)
Create an HTML file (`styled-banner.html`) with internal CSS (`<style>`) to style a motivational banner.

**Requirements:**
1. Set the `body` `font-family` to a clean sans-serif stack (`Arial, sans-serif`), `background-color: #f4f6f9`, and `color: #1f2937`.
2. Style an `<h1>` with `color: #1d4ed8`, `font-size: 32px`, and `text-align: center`.
3. Style a `<p class="quote">` with `font-size: 18px`, `line-height: 1.6`, `font-style: italic`, and `color: #4b5563`.
4. Style a `<span class="badge">` with a dark background (`#111827`), white text (`#ffffff`), and `font-weight: bold`.

**Expected Output:**
A visually styled page with a soft gray background, centered blue heading, readable italic quote, and a high-contrast badge.

---

## Intermediate (3 Problems)

### Problem 5: Product Pricing Card (Lesson: Intermediate 01 — The CSS Box Model)
Create a centered product card (`pricing-card.html`) demonstrating mastery of the CSS Box Model.

**Requirements:**
1. Apply `* { box-sizing: border-box; }` globally.
2. Create a `.card` container with `width: 320px`, `padding: 24px`, `border: 2px solid #e5e7eb`, `border-radius: 12px`, `margin: 40px auto`, `background-color: #ffffff`, and a subtle `box-shadow`.
3. Inside the card, include a plan title, price (`$29/mo`), a short description, and a `.btn` button with `padding: 12px 20px`, `margin-top: 16px`, and `border-radius: 8px`.

**Expected Output:**
A crisp, centered card with balanced internal spacing (padding), rounded corners, shadow, and a cleanly spaced call-to-action button.

---

### Problem 6: Responsive Navbar & Feature Row (Lesson: Intermediate 02 — Flexbox Layout)
Build a navigation bar and a 3-card feature row (`flexbox-page.html`) using Flexbox.

**Requirements:**
1. Create a `<nav class="navbar">` using `display: flex`, `justify-content: space-between`, and `align-items: center` with a brand logo on the left and 3 links on the right (spaced with `gap: 20px`).
2. Below the navbar, create a `<section class="features">` using `display: flex`, `gap: 20px`, and `flex-wrap: wrap`.
3. Place 3 `.feature-box` items inside `.features`, each with `flex: 1 1 220px` so they sit side-by-side on wide screens and wrap cleanly on narrow screens.

**Expected Output:**
A single-row header with left-aligned brand and right-aligned links, plus 3 equal-width feature boxes that wrap automatically when the browser window is resized smaller.

---

### Problem 7: Responsive Photo & Article Grid (Lesson: Intermediate 03 — CSS Grid & Responsive Design)
Create a 3-column dashboard/gallery layout (`grid-layout.html`) that adapts to mobile screens.

**Requirements:**
1. Create a `.grid-container` using `display: grid`, `grid-template-columns: repeat(3, 1fr)`, and `gap: 20px`.
2. Add 6 `.grid-item` cards inside it.
3. Add a `@media (max-width: 768px)` rule that changes `.grid-container` to `grid-template-columns: repeat(2, 1fr)`.
4. Add a `@media (max-width: 480px)` rule that changes `.grid-container` to `grid-template-columns: 1fr`.

**Expected Output:**
6 cards arranged in 3 columns on desktop, 2 columns on tablet (`<= 768px`), and 1 column on mobile (`<= 480px`).

---

## Advanced (3 Problems)

### Problem 8: Semantic Blog Article Layout (Lesson: Advanced 01 — Semantic HTML & SEO)
Refactor a generic `<div>` page into a clean, SEO-friendly Semantic HTML5 blog post (`semantic-blog.html`).

**Requirements:**
1. Include `<meta name="description" content="...">` in `<head>`.
2. Use semantic landmark tags: `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, and `<footer>` (avoid unnecessary `<div>` wrappers for layout landmarks).
3. Inside `<article>`, use `<time datetime="2026-05-01">` for the publish date and `<figure>` + `<figcaption>` for an embedded image.
4. Use CSS Grid or Flexbox to place `<article>` (main content) and `<aside>` (related links) side-by-side on desktop.

**Expected Output:**
A semantic, accessible blog page with a header, navigation, main article with figure/caption and publish date, a sidebar, and a footer.

---

### Problem 9: Themeable Animated Button & Card (Lesson: Advanced 02 — CSS Variables & Animations)
Create an interactive UI showcase (`animated-ui.html`) powered by CSS Custom Properties and animations.

**Requirements:**
1. Define CSS variables in `:root` (`--primary: #2563eb`, `--primary-dark: #1d4ed8`, `--surface: #ffffff`, `--text: #111827`, `--radius: 10px`).
2. Style a `.card` and `.btn` using `var(--...)` instead of hardcoded colors/radii.
3. Add smooth `transition: transform 0.25s ease, background-color 0.25s ease;` to `.btn` and `.card` with `:hover` effects (e.g., `translateY(-4px)`).
4. Create a `@keyframes pulse` animation and apply it to a `.status-dot` badge (`animation: pulse 1.5s infinite`).

**Expected Output:**
A themed card with a pulsing live status indicator and smooth lift/color animations when hovering over the card and button.

---

### Problem 10: Mini Personal Portfolio Page (Lesson: Advanced 03 — Final Project: Portfolio)
Combine everything from Lessons 1–9 to build a complete, single-page **Personal Portfolio** (`portfolio.html`).

**Requirements:**
1. **Semantic Structure**: `<header>` with `<nav>`, `<main>` with Hero, Skills, Projects, and Contact `<section>`s, plus `<footer>`.
2. **Design System**: Use `:root` CSS variables for colors, fonts, and spacing.
3. **Layouts**: Use Flexbox for the navbar and hero alignment, and CSS Grid (`repeat(auto-fit, minmax(260px, 1fr))`) for the Projects grid.
4. **Interactivity & Responsiveness**: Include hover transitions on project cards/buttons and at least one `@media` query for mobile screens.
5. **Contact Form**: Include a working HTML5 contact form (name, email, message, submit button).

**Expected Output:**
A polished, responsive personal portfolio webpage that looks great on both desktop and mobile viewports.
