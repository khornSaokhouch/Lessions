# Advanced 03: Final Project — Personal Portfolio Page

Combine semantic HTML, Flexbox, Grid, and CSS variables into a clean `index.html`:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Portfolio</title>
  <style>
    body { font-family: system-ui, sans-serif; margin: 0; background: #f8fafc; color: #0f172a; }
    header { background: white; padding: 16px 32px; display: flex; justify-content: space-between; border-bottom: 1px solid #e2e8f0; }
    .hero { text-align: center; padding: 64px 20px; }
    .projects { max-width: 900px; margin: 0 auto 64px; display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 16px; padding: 0 20px; }
    .card { background: white; padding: 20px; border-radius: 12px; border: 1px solid #e2e8f0; }
  </style>
</head>
<body>
  <header><strong>MyPortfolio</strong><nav>Projects | Contact</nav></header>
  <section class="hero"><h1>Hi, I'm a Web Developer</h1><p>Building clean web & mobile apps.</p></section>
  <section class="projects">
    <div class="card"><h3>Task Manager</h3><p>Built with Next.js & Tailwind.</p></div>
    <div class="card"><h3>Notes API</h3><p>Built with Node.js & Express.</p></div>
  </section>
</body>
</html>
```
