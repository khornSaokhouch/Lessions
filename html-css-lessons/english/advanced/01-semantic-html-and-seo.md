# Advanced 01: Semantic HTML & SEO

## In Simple Words
**Semantic HTML** means using tags that describe the *meaning* of your content instead of generic `<div>` tags everywhere. For example, `<header>`, `<nav>`, `<main>`, and `<footer>` tell both **search engines (SEO)** and **screen readers (accessibility)** exactly how your page is structured.

---

## Step-by-Step Code Examples

### 1. Semantic Page Layout
Replace generic `<div class="header">` and `<div class="footer">` with meaningful HTML5 tags:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Learn Web Dev — Semantic HTML Guide</title>
  <meta name="description" content="A beginner-friendly guide to semantic HTML and SEO best practices." />
</head>
<body>
  <header>
    <h1>DevBlog</h1>
    <nav aria-label="Main navigation">
      <a href="/">Home</a>
      <a href="/articles">Articles</a>
    </nav>
  </header>

  <main>
    <article>
      <h2>Why Semantic HTML Matters</h2>
      <p>Published on <time datetime="2026-05-01">May 1, 2026</time></p>
      <p>Semantic tags improve accessibility and search engine rankings.</p>
    </article>

    <aside>
      <h3>Related Links</h3>
      <ul>
        <li><a href="#seo">SEO Basics</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 DevBlog. All rights reserved.</p>
  </footer>
</body>
</html>
```

### 2. Figures with Captions
Use `<figure>` and `<figcaption>` when an image or chart needs a visible caption:

```html
<figure>
  <img src="layout-diagram.png" alt="Diagram showing header, main, and footer" />
  <figcaption>Figure 1: Standard semantic HTML5 page layout.</figcaption>
</figure>
```

### 3. Essential SEO Meta Tags in `<head>`
Search engines and social media platforms read `<meta>` tags to display your page title and preview card:

```html
<head>
  <title>Best Coffee Shops in Phnom Penh | CityGuide</title>
  <meta name="description" content="Discover the top 10 cozy coffee shops in Phnom Penh for studying and remote work." />
  <!-- Open Graph tags for Facebook / Telegram link previews -->
  <meta property="og:title" content="Best Coffee Shops in Phnom Penh" />
  <meta property="og:description" content="Top 10 cozy spots for studying and remote work." />
</head>
```

---

## Quick Reference: Semantic Tags

| Tag | Meaning / Use Case |
| :--- | :--- |
| `<header>` | Top banner, logo, or introductory content |
| `<nav>` | Primary navigation links |
| `<main>` | Unique main content of the page (use only once!) |
| `<article>` | Self-contained content (blog post, news card) |
| `<section>` | Thematic group of content (usually with a heading) |
| `<aside>` | Sidebar, related links, or callout box |
| `<footer>` | Bottom copyright, contact info, or footer links |

---

## Common Mistakes & Tips

> **Tip:** Never use `<div>` when a semantic tag fits! Screen readers let blind users jump directly to `<main>` or `<nav>`—they cannot do that with `<div>`.

> **Tip:** Keep `<meta name="description">` under ~155 characters so Google doesn't cut it off in search results.

> **Tip:** Don't skip heading levels (e.g., jumping from `<h1>` straight to `<h4>`). Keep a logical order: `h1` → `h2` → `h3`.

---

## Mini Exercise
Refactor a "div soup" blog page into Semantic HTML:
1. Create `blog-post.html` with `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, and `<footer>`.
2. Add a descriptive `<title>` and `<meta name="description">` in `<head>`.
3. Inside `<article>`, include an `<h1>`, a `<time datetime="...">` element, and a `<figure>` with an `<img>` and `<figcaption>`.
4. Verify your heading order has no skipped levels (`h1` → `h2` → `h3`).
