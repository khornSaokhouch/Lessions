# Advanced 03: Final Project — Personal Portfolio

## In Simple Words
Now it's time to combine **everything** you learned in HTML & CSS into one real-world project: a responsive **Personal Portfolio Website**. A portfolio showcases who you are, your skills, and your best projects—and it's the first thing employers or clients look at.

---

## Step-by-Step Project Blueprint

### 1. Semantic HTML Structure (`index.html`)
Build a clean, accessible layout with `<header>`, `<main>`, `<section>`, and `<footer>`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sokha — Web Developer Portfolio</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="site-header">
    <nav class="container nav-bar">
      <a href="#" class="logo">Sokha.dev</a>
      <ul class="nav-links">
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main class="container">
    <section class="hero">
      <h1>Hi, I'm Sokha</h1>
      <p>Beginner Front-End Developer building clean, responsive websites.</p>
      <a href="#projects" class="btn">View My Work</a>
    </section>

    <section id="projects" class="projects">
      <h2>Projects</h2>
      <div class="project-grid">
        <article class="card">
          <h3>Recipe Page</h3>
          <p>Built with Semantic HTML and CSS Grid.</p>
        </article>
        <article class="card">
          <h3>Login Form</h3>
          <p>Accessible form with validation and Flexbox.</p>
        </article>
        <article class="card">
          <h3>Landing Page</h3>
          <p>Responsive layout with CSS variables and hover transitions.</p>
        </article>
      </div>
    </section>
  </main>

  <footer id="contact" class="site-footer">
    <p>Contact: <a href="mailto:sokha@example.com">sokha@example.com</a></p>
  </footer>
</body>
</html>
```

### 2. Styling with Variables, Flexbox & Grid (`style.css`)
Combine CSS Variables, Flexbox (for the navbar), and Grid (for the project cards):

```css
:root {
  --primary: #2563eb;
  --bg: #f8fafc;
  --surface: #ffffff;
  --text: #0f172a;
  --muted: #475569;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: system-ui, -apple-system, sans-serif;
  background: var(--bg);
  color: var(--text);
  line-height: 1.6;
}

.container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 20px;
}

.nav-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 20px;
}

.hero {
  text-align: center;
  padding: 64px 0;
}

.btn {
  display: inline-block;
  margin-top: 16px;
  padding: 12px 24px;
  background: var(--primary);
  color: white;
  text-decoration: none;
  border-radius: 8px;
  transition: transform 0.2s ease;
}

.btn:hover {
  transform: translateY(-2px);
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.card {
  background: var(--surface);
  padding: 24px;
  border-radius: 12px;
  border: 1px solid #e2e8f0;
}

.site-footer {
  text-align: center;
  padding: 40px 20px;
  color: var(--muted);
}
```

---

## Project Checklist

- [ ] **Semantic HTML**: Uses `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`.
- [ ] **Box Model**: Includes `* { box-sizing: border-box; }` and clean padding/margins.
- [ ] **Flexbox**: Navbar aligns logo and links cleanly.
- [ ] **CSS Grid**: Project cards use `repeat(auto-fit, minmax(260px, 1fr))` to adapt to mobile.
- [ ] **Variables & Motion**: Uses `:root` variables and smooth `:hover` transitions.

---

## Common Mistakes & Tips

> **Tip:** Keep your max content width around `1000px`–`1200px` with `margin: 0 auto;`. Ultra-wide lines of text are hard to read on large monitors.

> **Tip:** Test your portfolio on both desktop and mobile sizes in browser DevTools before sharing it.

---

## Mini Exercise
Customize this portfolio to make it yours:
1. Replace `"Sokha"` with your own name, bio, and email address.
2. Add a `"Skills"` section (`<section id="skills">`) using a Flexbox `<ul>` of pill-shaped skill badges (HTML, CSS, Flexbox, Grid).
3. Add a working contact `<form>` inside the footer with Name, Email, and Message fields.
4. Change the `:root` `--primary` color to your favorite accent color!
