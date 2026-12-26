# HTML & CSS Homework Answers

Complete working solutions for all **10 homework problems** in [HOMEWORK.md](./HOMEWORK.md). Save any solution as an `.html` file and open it in your browser to see it in action.

---

## Beginner

### Answer 1: Personal Bio Page (`bio.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sokha Chan — Personal Bio</title>
</head>
<body>
  <h1>Sokha Chan</h1>

  <h2>About Me</h2>
  <p>
    Hello! I am a <strong>web development student</strong> passionate about building
    <em>clean and accessible</em> websites from scratch.
  </p>

  <hr />

  <h2>Goals</h2>
  <p>
    My goal this year is to master <strong>HTML, CSS, and JavaScript</strong> and
    launch my first portfolio project.
  </p>
  <p>
    Favorite reminder:<br />
    <em>"Consistency beats intensity every single day."</em>
  </p>
</body>
</html>
```

**Explanation:** Uses the standard HTML5 boilerplate (`<!DOCTYPE html>`, `UTF-8`, viewport), a single `<h1>` for the main title, two `<h2>` headings, `<hr>` as a thematic divider, `<br>` for a line break, and `<strong>` / `<em>` for semantic emphasis.

---

### Answer 2: Favorite Resources & Recipe Page (`resources.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Learning Resources & Routine</title>
</head>
<body>
  <h1>My Learning Hub</h1>

  <img
    src="https://via.placeholder.com/300x180"
    alt="Workspace desk illustration for web development study"
    width="300"
  />

  <h2>Useful Websites</h2>
  <ul>
    <li>
      <a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer">
        MDN Web Docs
      </a>
    </li>
    <li>
      <a href="https://css-tricks.com" target="_blank" rel="noopener noreferrer">
        CSS-Tricks
      </a>
    </li>
    <li>
      <a href="https://freecodecamp.org" target="_blank" rel="noopener noreferrer">
        freeCodeCamp
      </a>
    </li>
  </ul>

  <h2>Morning Study Routine</h2>
  <ol>
    <li>Review yesterday's notes for 10 minutes.</li>
    <li>Read one new lesson carefully.</li>
    <li>Write code examples without copy-pasting.</li>
    <li>Complete one homework exercise.</li>
  </ol>
</body>
</html>
```

**Explanation:** Combines `<img>` with `alt` and `width`, an unordered list (`<ul>`) of external links with `target="_blank" rel="noopener noreferrer"` for security, and an ordered list (`<ol>`) for sequential steps.

---

### Answer 3: Course Registration Form (`register.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bootcamp Registration</title>
</head>
<body>
  <h1>Course Registration</h1>

  <form action="#" method="post">
    <div>
      <label for="full-name">Full Name:</label><br />
      <input type="text" id="full-name" name="fullName" placeholder="e.g. Dara Meas" required />
    </div>
    <br />

    <div>
      <label for="email">Email:</label><br />
      <input type="email" id="email" name="email" placeholder="you@example.com" required />
    </div>
    <br />

    <div>
      <label for="password">Password:</label><br />
      <input type="password" id="password" name="password" minlength="6" required />
    </div>
    <br />

    <div>
      <label for="track">Choose a Track:</label><br />
      <select id="track" name="track">
        <option value="html-css">HTML &amp; CSS</option>
        <option value="javascript">JavaScript</option>
        <option value="typescript">TypeScript</option>
      </select>
    </div>
    <br />

    <div>
      <label for="reason">Why do you want to join?</label><br />
      <textarea id="reason" name="reason" rows="4" cols="35" placeholder="Tell us your goals..."></textarea>
    </div>
    <br />

    <div>
      <input type="checkbox" id="terms" name="terms" required />
      <label for="terms">I agree to the course terms and conditions</label>
    </div>
    <br />

    <button type="submit">Register</button>
  </form>
</body>
</html>
```

**Explanation:** Every input is paired with a `<label for="...">` matching its `id` for accessibility. Built-in HTML5 attributes (`required`, `type="email"`, `minlength="6"`) validate input before submission.

---

### Answer 4: Styled Quote & Announcement Banner (`styled-banner.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Styled Banner</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f4f6f9;
      color: #1f2937;
      padding: 40px;
      text-align: center;
    }

    h1 {
      color: #1d4ed8;
      font-size: 32px;
      text-align: center;
    }

    .quote {
      font-size: 18px;
      line-height: 1.6;
      font-style: italic;
      color: #4b5563;
      max-width: 600px;
      margin: 16px auto;
    }

    .badge {
      background-color: #111827;
      color: #ffffff;
      font-weight: bold;
      padding: 6px 14px;
      border-radius: 6px;
      display: inline-block;
    }
  </style>
</head>
<body>
  <span class="badge">NEW COHORT 2026</span>
  <h1>Build Your Future on the Web</h1>
  <p class="quote">
    "Every expert developer once wrote their first &lt;h1&gt; tag. Start small, stay curious, and keep shipping."
  </p>
</body>
</html>
```

**Explanation:** Applies basic CSS typography and color properties (`font-family`, `font-size`, `line-height`, `color`, `background-color`) using element and class selectors.

---

## Intermediate

### Answer 5: Product Pricing Card (`pricing-card.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pricing Card</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background-color: #f3f4f6;
      color: #111827;
    }

    .card {
      width: 320px;
      padding: 24px;
      border: 2px solid #e5e7eb;
      border-radius: 12px;
      margin: 40px auto;
      background-color: #ffffff;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
    }

    .card h2 {
      font-size: 22px;
      margin-bottom: 8px;
    }

    .price {
      font-size: 32px;
      font-weight: bold;
      color: #2563eb;
      margin-bottom: 12px;
    }

    .desc {
      color: #4b5563;
      line-height: 1.5;
    }

    .btn {
      display: inline-block;
      width: 100%;
      padding: 12px 20px;
      margin-top: 16px;
      border: none;
      border-radius: 8px;
      background-color: #2563eb;
      color: #ffffff;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="card">
    <h2>Pro Plan</h2>
    <p class="price">$29/mo</p>
    <p class="desc">Full access to all HTML, CSS, JavaScript, and TypeScript courses plus code reviews.</p>
    <button class="btn">Get Started</button>
  </div>
</body>
</html>
```

**Explanation:** `box-sizing: border-box` ensures `width: 320px` includes padding and border. `margin: 40px auto` centers the block card horizontally.

---

### Answer 6: Responsive Navbar & Feature Row (`flexbox-page.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Flexbox Navbar & Features</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background-color: #f9fafb;
      color: #111827;
    }

    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 16px 32px;
      background-color: #111827;
      color: #ffffff;
    }

    .nav-links {
      display: flex;
      gap: 20px;
      list-style: none;
    }

    .nav-links a {
      color: #d1d5db;
      text-decoration: none;
    }

    .features {
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
      max-width: 1000px;
      margin: 40px auto;
      padding: 0 20px;
    }

    .feature-box {
      flex: 1 1 220px;
      background-color: #ffffff;
      padding: 24px;
      border-radius: 10px;
      border: 1px solid #e5e7eb;
    }

    .feature-box h3 {
      margin-bottom: 8px;
      color: #1d4ed8;
    }
  </style>
</head>
<body>
  <nav class="navbar">
    <div class="logo"><strong>DevAcademy</strong></div>
    <ul class="nav-links">
      <li><a href="#">Courses</a></li>
      <li><a href="#">Pricing</a></li>
      <li><a href="#">Contact</a></li>
    </ul>
  </nav>

  <section class="features">
    <div class="feature-box">
      <h3>Fast Learning</h3>
      <p>Step-by-step lessons designed for absolute beginners.</p>
    </div>
    <div class="feature-box">
      <h3>Real Projects</h3>
      <p>Build portfolios, apps, and components you can show employers.</p>
    </div>
    <div class="feature-box">
      <h3>Bilingual Support</h3>
      <p>Available in both English and Khmer for clear understanding.</p>
    </div>
  </section>
</body>
</html>
```

**Explanation:** `justify-content: space-between` pushes the brand and links to opposite ends of the navbar. `flex: 1 1 220px` combined with `flex-wrap: wrap` allows the 3 boxes to share space equally and wrap when narrower than `220px`.

---

### Answer 7: Responsive Photo & Article Grid (`grid-layout.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Responsive CSS Grid</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background-color: #f3f4f6;
      padding: 32px;
    }

    h1 {
      text-align: center;
      margin-bottom: 24px;
    }

    .grid-container {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
      max-width: 1000px;
      margin: 0 auto;
    }

    .grid-item {
      background-color: #ffffff;
      padding: 24px;
      border-radius: 10px;
      border: 1px solid #e5e7eb;
      text-align: center;
      font-weight: bold;
    }

    @media (max-width: 768px) {
      .grid-container {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 480px) {
      .grid-container {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <h1>Project Gallery</h1>
  <div class="grid-container">
    <div class="grid-item">Project 1</div>
    <div class="grid-item">Project 2</div>
    <div class="grid-item">Project 3</div>
    <div class="grid-item">Project 4</div>
    <div class="grid-item">Project 5</div>
    <div class="grid-item">Project 6</div>
  </div>
</body>
</html>
```

**Explanation:** CSS Grid handles 2D rows and columns with `repeat(3, 1fr)`. Media queries progressively reduce columns to 2 at `<= 768px` and 1 at `<= 480px`.

---

## Advanced

### Answer 8: Semantic Blog Article Layout (`semantic-blog.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Learn why Semantic HTML improves SEO, accessibility, and code maintainability." />
  <title>Why Semantic HTML Matters | Tech Blog</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Arial, sans-serif; line-height: 1.6; color: #1f2937; background: #f9fafb; }
    header, footer { background: #111827; color: #fff; padding: 20px 32px; }
    nav { margin-top: 8px; display: flex; gap: 16px; }
    nav a { color: #93c5fd; text-decoration: none; }
    main {
      max-width: 1000px;
      margin: 32px auto;
      padding: 0 20px;
      display: grid;
      grid-template-columns: 2fr 1fr;
      gap: 24px;
    }
    article, aside { background: #fff; padding: 24px; border-radius: 8px; border: 1px solid #e5e7eb; }
    figure { margin: 16px 0; }
    figure img { width: 100%; border-radius: 6px; }
    figcaption { font-size: 14px; color: #6b7280; margin-top: 6px; }
    @media (max-width: 768px) {
      main { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <header>
    <h1>DevInsights Blog</h1>
    <nav aria-label="Main navigation">
      <a href="#">Home</a>
      <a href="#">Articles</a>
      <a href="#">About</a>
    </nav>
  </header>

  <main>
    <article>
      <h2>Why Semantic HTML Matters in 2026</h2>
      <p><small>Published on <time datetime="2026-05-01">May 1, 2026</time></small></p>
      <figure>
        <img src="https://via.placeholder.com/600x260" alt="Diagram showing semantic HTML5 page landmarks" />
        <figcaption>Semantic tags help search engines and screen readers understand page structure.</figcaption>
      </figure>
      <p>
        Using meaningful tags like <code>&lt;article&gt;</code>, <code>&lt;main&gt;</code>, and
        <code>&lt;nav&gt;</code> makes your website more accessible and easier to rank on search engines.
      </p>
    </article>

    <aside>
      <h3>Related Posts</h3>
      <ul>
        <li><a href="#">CSS Grid in 5 Minutes</a></li>
        <li><a href="#">Accessible Forms Guide</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 DevInsights Blog. All rights reserved.</p>
  </footer>
</body>
</html>
```

**Explanation:** Replaces generic `<div>` landmarks with `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>`, `<figure>`, `<figcaption>`, and `<time>`, plus an SEO meta description.

---

### Answer 9: Themeable Animated Button & Card (`animated-ui.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CSS Variables & Animations</title>
  <style>
    :root {
      --primary: #2563eb;
      --primary-dark: #1d4ed8;
      --surface: #ffffff;
      --text: #111827;
      --radius: 10px;
    }

    body {
      font-family: Arial, sans-serif;
      background-color: #f3f4f6;
      color: var(--text);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
    }

    .card {
      background-color: var(--surface);
      padding: 28px;
      border-radius: var(--radius);
      width: 320px;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .card:hover {
      transform: translateY(-6px);
      box-shadow: 0 12px 26px rgba(0, 0, 0, 0.14);
    }

    .status {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 14px;
      margin-bottom: 12px;
    }

    .status-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background-color: #10b981;
      animation: pulse 1.5s infinite;
    }

    @keyframes pulse {
      0% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.4); opacity: 0.5; }
      100% { transform: scale(1); opacity: 1; }
    }

    .btn {
      margin-top: 16px;
      padding: 12px 20px;
      border: none;
      border-radius: var(--radius);
      background-color: var(--primary);
      color: #ffffff;
      font-weight: bold;
      cursor: pointer;
      transition: transform 0.25s ease, background-color 0.25s ease;
    }

    .btn:hover {
      background-color: var(--primary-dark);
      transform: translateY(-2px);
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="status">
      <span class="status-dot"></span>
      <span>Live Cohort Open</span>
    </div>
    <h2>Frontend Bootcamp</h2>
    <p>Master modern CSS variables, transitions, and responsive layouts.</p>
    <button class="btn">Enroll Now</button>
  </div>
</body>
</html>
```

**Explanation:** Centralizes theme tokens in `:root`, uses `transition` for smooth hover lifts, and defines `@keyframes pulse` for continuous status indicator animation.

---

### Answer 10: Mini Personal Portfolio Page (`portfolio.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Personal portfolio of Alex Kim, Frontend Web Developer." />
  <title>Alex Kim — Web Developer Portfolio</title>
  <style>
    :root {
      --bg: #f8fafc;
      --surface: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --primary: #2563eb;
      --primary-dark: #1d4ed8;
      --radius: 10px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: system-ui, -apple-system, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    header {
      background: var(--surface);
      border-bottom: 1px solid #e2e8f0;
      padding: 16px 32px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    nav { display: flex; gap: 20px; }
    nav a { text-decoration: none; color: var(--text); font-weight: 500; }
    nav a:hover { color: var(--primary); }

    main { max-width: 1000px; margin: 0 auto; padding: 40px 20px; }
    section { margin-bottom: 56px; }

    .hero {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 16px;
      padding: 40px;
      background: var(--surface);
      border-radius: var(--radius);
      border: 1px solid #e2e8f0;
    }

    .hero h1 { font-size: 36px; }
    .hero p { color: var(--muted); max-width: 600px; }

    .btn {
      display: inline-block;
      padding: 12px 22px;
      background: var(--primary);
      color: #fff;
      text-decoration: none;
      border: none;
      border-radius: var(--radius);
      font-weight: 600;
      cursor: pointer;
      transition: background-color 0.2s ease, transform 0.2s ease;
    }

    .btn:hover { background: var(--primary-dark); transform: translateY(-2px); }

    h2 { margin-bottom: 20px; font-size: 26px; }

    .skills-list {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      list-style: none;
    }

    .skills-list li {
      background: var(--surface);
      border: 1px solid #cbd5e1;
      padding: 8px 16px;
      border-radius: 999px;
      font-weight: 500;
    }

    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
    }

    .project-card {
      background: var(--surface);
      padding: 24px;
      border-radius: var(--radius);
      border: 1px solid #e2e8f0;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .project-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 10px 24px rgba(15, 23, 42, 0.08);
    }

    form {
      background: var(--surface);
      padding: 24px;
      border-radius: var(--radius);
      border: 1px solid #e2e8f0;
      display: grid;
      gap: 14px;
      max-width: 520px;
    }

    input, textarea {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 6px;
      font: inherit;
    }

    footer {
      text-align: center;
      padding: 24px;
      color: var(--muted);
      border-top: 1px solid #e2e8f0;
    }

    @media (max-width: 600px) {
      header { flex-direction: column; gap: 12px; }
      .hero { padding: 24px; }
      .hero h1 { font-size: 28px; }
    }
  </style>
</head>
<body>
  <header>
    <strong>Alex Kim</strong>
    <nav>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <h1>Hi, I'm Alex — Frontend Developer</h1>
      <p>I build fast, responsive, and accessible web interfaces using clean HTML5 and modern CSS.</p>
      <a href="#projects" class="btn">View My Work</a>
    </section>

    <section id="skills">
      <h2>Skills</h2>
      <ul class="skills-list">
        <li>Semantic HTML5</li>
        <li>CSS Box Model</li>
        <li>Flexbox &amp; Grid</li>
        <li>Responsive Design</li>
        <li>CSS Variables</li>
      </ul>
    </section>

    <section id="projects">
      <h2>Projects</h2>
      <div class="projects-grid">
        <article class="project-card">
          <h3>Pricing UI</h3>
          <p>Clean SaaS pricing cards built with the CSS Box Model and Flexbox.</p>
        </article>
        <article class="project-card">
          <h3>Tech Blog</h3>
          <p>SEO-friendly semantic layout with responsive grid and sidebar.</p>
        </article>
        <article class="project-card">
          <h3>Animated Dashboard</h3>
          <p>Themeable components powered by CSS variables and keyframe animations.</p>
        </article>
      </div>
    </section>

    <section id="contact">
      <h2>Contact Me</h2>
      <form action="#" method="post">
        <div>
          <label for="name">Name</label>
          <input type="text" id="name" required placeholder="Your name" />
        </div>
        <div>
          <label for="email">Email</label>
          <input type="email" id="email" required placeholder="you@example.com" />
        </div>
        <div>
          <label for="message">Message</label>
          <textarea id="message" rows="4" required placeholder="How can we work together?"></textarea>
        </div>
        <button type="submit" class="btn">Send Message</button>
      </form>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Alex Kim. Built with HTML5 &amp; CSS3.</p>
  </footer>
</body>
</html>
```

**Explanation:** Integrates semantic HTML5 landmarks, `:root` design tokens, Flexbox navigation/hero, responsive `auto-fit` CSS Grid for projects, smooth hover transitions, a validated contact form, and a mobile media query.
