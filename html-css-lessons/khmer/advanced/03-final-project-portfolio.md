# កម្រិតខ្ពស់ ០៣: គម្រោងចុងក្រោយ — ទំព័រ Portfolio

បូកបញ្ចូល Semantic HTML, Flexbox, Grid និង CSS ទៅជា `index.html`៖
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
  <header><strong>MyPortfolio</strong><nav>គម្រោង | ទំនាក់ទំនង</nav></header>
  <section class="hero"><h1>សួស្តី! ខ្ញុំជា Web Developer</h1><p>បង្កើតកម្មវិធីវេបសាយ និងទូរស័ព្ទ។</p></section>
  <section class="projects">
    <div class="card"><h3>Task Manager</h3><p>សាងសង់ដោយ Next.js & Tailwind។</p></div>
    <div class="card"><h3>Notes API</h3><p>សាងសង់ដោយ Node.js & Express។</p></div>
  </section>
</body>
</html>
```
