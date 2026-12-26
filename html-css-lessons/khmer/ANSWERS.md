# ចម្លើយកិច្ចការផ្ទះ HTML & CSS

ចម្លើយពេញលេញសម្រាប់លំហាត់ទាំង **១០** ក្នុង [HOMEWORK.md](./HOMEWORK.md)។ រក្សាទុកកូដណាមួយជា `.html` ហើយបើកក្នុង Browser ដើម្បីមើលលទ្ធផល។

---

## កម្រិតដំបូង

### ចម្លើយទី ១: ទំព័រប្រវត្តិរូបផ្ទាល់ខ្លួន (`bio.html`)

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>សុខា ចាន់ — ប្រវត្តិរូបផ្ទាល់ខ្លួន</title>
</head>
<body>
  <h1>សុខា ចាន់</h1>

  <h2>អំពីខ្ញុំ</h2>
  <p>
    សួស្តី! ខ្ញុំជានិស្សិត <strong>អភិវឌ្ឍន៍វេបសាយ</strong> ដែលចូលចិត្តបង្កើតគេហទំព័រ
    <em>ស្អាត និងងាយស្រួលប្រើប្រាស់</em> ចាប់ពីចំណុចសូន្យ។
  </p>

  <hr />

  <h2>គោលដៅ</h2>
  <p>
    គោលដៅរបស់ខ្ញុំឆ្នាំនេះ គឺរៀនឱ្យស្ទាត់ <strong>HTML, CSS, និង JavaScript</strong>
    ដើម្បីបង្កើត Portfolio ដំបូងរបស់ខ្ញុំ។
  </p>
  <p>
    ពាក្យដាស់តឿនដែលខ្ញុំចូលចិត្ត៖<br />
    <em>"ការអនុវត្តជាប់លាប់ ឈ្នះការខំប្រឹងប្រែងមួយភ្លែតៗ។"</em>
  </p>
</body>
</html>
```

**ការពន្យល់៖** ប្រើគ្រោងឆ្អឹង HTML5 ត្រឹមត្រូវ (`<!DOCTYPE html>`, `UTF-8`, viewport), `<h1>` មួយ, `<h2>` ពីរ, `<hr>` សម្រាប់បន្ទាត់ខណ្ឌ, `<br>` សម្រាប់ចុះបន្ទាត់ និង `<strong>`/`<em>` សម្រាប់សង្កត់ធ្ងន់អត្ថបទ។

---

### ចម្លើយទី ២: ទំព័រធនធានសិក្សា និងទម្លាប់ពេលព្រឹក (`resources.html`)

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ធនធានសិក្សា និងទម្លាប់ពេលព្រឹក</title>
</head>
<body>
  <h1>មជ្ឈមណ្ឌលសិក្សារបស់ខ្ញុំ</h1>

  <img
    src="https://via.placeholder.com/300x180"
    alt="រូបភាពតុសិក្សាសម្រាប់ការរៀនអភិវឌ្ឍន៍វេបសាយ"
    width="300"
  />

  <h2>គេហទំព័រមានប្រយោជន៍</h2>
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

  <h2>ទម្លាប់សិក្សាពេលព្រឹក</h2>
  <ol>
    <li>រំលឹកមេរៀនកាលពីម្សិលមិញ ១០ នាទី។</li>
    <li>អានមេរៀនថ្មីមួយដោយយកចិត្តទុកដាក់។</li>
    <li>សរសេរកូដឧទាហរណ៍ដោយខ្លួនឯង។</li>
    <li>ធ្វើលំហាត់កិច្ចការផ្ទះឱ្យបានមួយ។</li>
  </ol>
</body>
</html>
```

**ការពន្យល់៖** ផ្សំ `<img>` ជាមួយ `alt` និង `width`, បញ្ជី `<ul>` ជាមួយតំណភ្ជាប់ `target="_blank" rel="noopener noreferrer"` សម្រាប់សុវត្ថិភាព និងបញ្ជីលេខរៀង `<ol>`។

---

### ចម្លើយទី ៣: ទម្រង់ចុះឈ្មោះចូលរៀន (`register.html`)

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ទម្រង់ចុះឈ្មោះចូលរៀន</title>
</head>
<body>
  <h1>ចុះឈ្មោះវគ្គសិក្សា</h1>

  <form action="#" method="post">
    <div>
      <label for="full-name">ឈ្មោះពេញ៖</label><br />
      <input type="text" id="full-name" name="fullName" placeholder="ឧ. តារា មាស" required />
    </div>
    <br />

    <div>
      <label for="email">អ៊ីមែល៖</label><br />
      <input type="email" id="email" name="email" placeholder="you@example.com" required />
    </div>
    <br />

    <div>
      <label for="password">ពាក្យសម្ងាត់៖</label><br />
      <input type="password" id="password" name="password" minlength="6" required />
    </div>
    <br />

    <div>
      <label for="track">ជ្រើសរើសមុខវិជ្ជា៖</label><br />
      <select id="track" name="track">
        <option value="html-css">HTML &amp; CSS</option>
        <option value="javascript">JavaScript</option>
        <option value="typescript">TypeScript</option>
      </select>
    </div>
    <br />

    <div>
      <label for="reason">ហេតុអ្វីអ្នកចង់ចូលរៀន?</label><br />
      <textarea id="reason" name="reason" rows="4" cols="35" placeholder="សរសេរគោលដៅរបស់អ្នក..."></textarea>
    </div>
    <br />

    <div>
      <input type="checkbox" id="terms" name="terms" required />
      <label for="terms">ខ្ញុំយល់ព្រមតាមលក្ខខណ្ឌនៃវគ្គសិក្សា</label>
    </div>
    <br />

    <button type="submit">ចុះឈ្មោះ</button>
  </form>
</body>
</html>
```

**ការពន្យល់៖** Input នីមួយៗភ្ជាប់ជាមួយ `<label for="...">` តាមរយៈ `id`។ Attribute ដូចជា `required`, `type="email"`, និង `minlength="6"` ជួយផ្ទៀងផ្ទាត់ទិន្នន័យមុនពេលបញ្ជូន។

---

### ចម្លើយទី ៤: បដាប្រកាសដែលតុបតែងដោយ CSS (`styled-banner.html`)

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>បដាប្រកាស</title>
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
  <span class="badge">វគ្គថ្មី ២០២៦</span>
  <h1>កសាងអនាគតរបស់អ្នកលើវេបសាយ</h1>
  <p class="quote">
    "អ្នកអភិវឌ្ឍន៍ជំនាញគ្រប់រូបសុទ្ធតែធ្លាប់សរសេរ &lt;h1&gt; ដំបូងរបស់គេ។ ចាប់ផ្តើមពីតូច ហើយបន្តអនុវត្ត។"
  </p>
</body>
</html>
```

**ការពន្យល់៖** ប្រើ CSS មូលដ្ឋាន (`font-family`, `font-size`, `line-height`, `color`, `background-color`) តាមរយៈ element selector និង class selector។

---

## កម្រិតមធ្យម

### ចម្លើយទី ៥: កាតតម្លៃផលិតផល (`pricing-card.html`)

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>កាតតម្លៃផលិតផល</title>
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
    <h2>គម្រោង Pro</h2>
    <p class="price">$29/mo</p>
    <p class="desc">ចូលរៀនគ្រប់មេរៀន HTML, CSS, JavaScript និង TypeScript ពេញលេញ។</p>
    <button class="btn">ចាប់ផ្តើមឥឡូវនេះ</button>
  </div>
</body>
</html>
```

**ការពន្យល់៖** `box-sizing: border-box` ធានាថា `width: 320px` រាប់បញ្ចូលទាំង padding និង border ហើយ `margin: 40px auto` ដាក់កាតនៅកណ្តាលទំព័រ។

---

### ចម្លើយទី ៦: Navbar និងជួរ Feature Cards (`flexbox-page.html`)

```html
<!DOCTYPE html>
<html lang="km">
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
      <li><a href="#">វគ្គសិក្សា</a></li>
      <li><a href="#">តម្លៃ</a></li>
      <li><a href="#">ទំនាក់ទំនង</a></li>
    </ul>
  </nav>

  <section class="features">
    <div class="feature-box">
      <h3>រៀនឆាប់យល់</h3>
      <p>មេរៀនជាជំហានៗ សម្រាប់អ្នកចាប់ផ្តើមពីដំបូង។</p>
    </div>
    <div class="feature-box">
      <h3>គម្រោងជាក់ស្តែង</h3>
      <p>បង្កើត Portfolio និងកម្មវិធីដែលអាចបង្ហាញដល់និយោជក។</p>
    </div>
    <div class="feature-box">
      <h3>ពីរភាសា</h3>
      <p>មានទាំងភាសាអង់គ្លេស និងភាសាខ្មែរ។</p>
    </div>
  </section>
</body>
</html>
```

**ការពន្យល់៖** `justify-content: space-between` រុញ Logo និង Link ទៅម្ខាងម្នាក់។ `flex: 1 1 220px` និង `flex-wrap: wrap` ធ្វើឱ្យកាតទាំង ៣ ចុះជួរដោយស្វ័យប្រវត្តិពេលអេក្រង់តូច។

---

### ចម្លើយទី ៧: ក្រឡាបង្ហាញគម្រោង Responsive (`grid-layout.html`)

```html
<!DOCTYPE html>
<html lang="km">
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
  <h1>គម្រោងទាំងអស់</h1>
  <div class="grid-container">
    <div class="grid-item">គម្រោងទី ១</div>
    <div class="grid-item">គម្រោងទី ២</div>
    <div class="grid-item">គម្រោងទី ៣</div>
    <div class="grid-item">គម្រោងទី ៤</div>
    <div class="grid-item">គម្រោងទី ៥</div>
    <div class="grid-item">គម្រោងទី ៦</div>
  </div>
</body>
</html>
```

**ការពន្យល់៖** `repeat(3, 1fr)` បង្កើត ៣ ជួរឈរស្មើគ្នា ហើយ `@media` បន្ថយចំនួនជួរឈរមក ២ និង ១ តាមទំហំអេក្រង់។

---

## កម្រិតខ្ពស់

### ចម្លើយទី ៨: ទំព័រអត្ថបទប្លុកបែប Semantic HTML (`semantic-blog.html`)

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="ស្វែងយល់ពីមូលហេតុដែល Semantic HTML ជួយដល់ SEO និង Accessibility។" />
  <title>ហេតុអ្វី Semantic HTML សំខាន់ | Tech Blog</title>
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
      <a href="#">ទំព័រដើម</a>
      <a href="#">អត្ថបទ</a>
      <a href="#">អំពីយើង</a>
    </nav>
  </header>

  <main>
    <article>
      <h2>ហេតុអ្វី Semantic HTML សំខាន់ក្នុងឆ្នាំ ២០២៦</h2>
      <p><small>បោះពុម្ពផ្សាយថ្ងៃទី <time datetime="2026-05-01">១ ឧសភា ២០២៦</time></small></p>
      <figure>
        <img src="https://via.placeholder.com/600x260" alt="ដ្យាក្រាមបង្ហាញរចនាសម្ព័ន្ធ Semantic HTML5" />
        <figcaption>Semantic tags ជួយឱ្យ Search Engines និង Screen Readers យល់ពីរចនាសម្ព័ន្ធទំព័រ។</figcaption>
      </figure>
      <p>
        ការប្រើប្រាស់ Tags ដែលមានន័យដូចជា <code>&lt;article&gt;</code>, <code>&lt;main&gt;</code> និង
        <code>&lt;nav&gt;</code> ធ្វើឱ្យគេហទំព័រកាន់តែងាយស្រួលប្រើ និងល្អសម្រាប់ SEO។
      </p>
    </article>

    <aside>
      <h3>អត្ថបទពាក់ព័ន្ធ</h3>
      <ul>
        <li><a href="#">CSS Grid ក្នុង ៥ នាទី</a></li>
        <li><a href="#">មគ្គុទ្ទេសក៍ Forms</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 DevInsights Blog. រក្សាសិទ្ធិគ្រប់យ៉ាង។</p>
  </footer>
</body>
</html>
```

**ការពន្យល់៖** ប្រើ `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>`, `<figure>`, `<figcaption>`, និង `<time>` ជំនួស `<div>` ទូទៅ។

---

### ចម្លើយទី ៩: កាត និងប៊ូតុងមានចលនាជាមួយ CSS Variables (`animated-ui.html`)

```html
<!DOCTYPE html>
<html lang="km">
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
      <span>កំពុងបើកទទួលសិស្ស</span>
    </div>
    <h2>វគ្គសិក្សា Frontend</h2>
    <p>រៀន CSS Variables, Transitions និង Responsive Layouts។</p>
    <button class="btn">ចុះឈ្មោះឥឡូវនេះ</button>
  </div>
</body>
</html>
```

**ការពន្យល់៖** ប្រមូលផ្តុំតម្លៃពណ៌ និងជ្រុងមូលក្នុង `:root`, ប្រើ `transition` សម្រាប់ hover និង `@keyframes pulse` សម្រាប់ចលនាបន្ត។

---

### ចម្លើយទី ១០: គម្រោងចុងក្រោយ — គេហទំព័រ Portfolio ផ្ទាល់ខ្លួន (`portfolio.html`)

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="គេហទំព័រ Portfolio របស់ Alex Kim — អ្នកអភិវឌ្ឍន៍ Frontend" />
  <title>Alex Kim — Portfolio</title>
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
      <a href="#skills">ជំនាញ</a>
      <a href="#projects">គម្រោង</a>
      <a href="#contact">ទំនាក់ទំនង</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <h1>សួស្តី! ខ្ញុំឈ្មោះ Alex — អ្នកអភិវឌ្ឍន៍ Frontend</h1>
      <p>ខ្ញុំបង្កើតគេហទំព័រដែលលឿន Responsive និងងាយស្រួលប្រើប្រាស់ដោយប្រើ HTML5 និង CSS3។</p>
      <a href="#projects" class="btn">មើលគម្រោងរបស់ខ្ញុំ</a>
    </section>

    <section id="skills">
      <h2>ជំនាញ</h2>
      <ul class="skills-list">
        <li>Semantic HTML5</li>
        <li>CSS Box Model</li>
        <li>Flexbox &amp; Grid</li>
        <li>Responsive Design</li>
        <li>CSS Variables</li>
      </ul>
    </section>

    <section id="projects">
      <h2>គម្រោង</h2>
      <div class="projects-grid">
        <article class="project-card">
          <h3>Pricing UI</h3>
          <p>កាតតម្លៃ SaaS ដែលបង្កើតដោយ Box Model និង Flexbox។</p>
        </article>
        <article class="project-card">
          <h3>Tech Blog</h3>
          <p>ប្លុកបែប Semantic HTML ល្អសម្រាប់ SEO និងអេក្រង់គ្រប់ទំហំ។</p>
        </article>
        <article class="project-card">
          <h3>Animated Dashboard</h3>
          <p>សមាសភាគ UI ដែលប្រើ CSS Variables និង Keyframe Animations។</p>
        </article>
      </div>
    </section>

    <section id="contact">
      <h2>ទំនាក់ទំនង</h2>
      <form action="#" method="post">
        <div>
          <label for="name">ឈ្មោះ</label>
          <input type="text" id="name" required placeholder="ឈ្មោះរបស់អ្នក" />
        </div>
        <div>
          <label for="email">អ៊ីមែល</label>
          <input type="email" id="email" required placeholder="you@example.com" />
        </div>
        <div>
          <label for="message">សារ</label>
          <textarea id="message" rows="4" required placeholder="តើអ្នកចង់សហការលើគម្រោងអ្វី?"></textarea>
        </div>
        <button type="submit" class="btn">ផ្ញើសារ</button>
      </form>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Alex Kim. បង្កើតដោយ HTML5 &amp; CSS3។</p>
  </footer>
</body>
</html>
```

**ការពន្យល់៖** បញ្ចូល Semantic HTML5, `:root` CSS variables, Flexbox, Responsive `auto-fit` CSS Grid, hover transitions, ទម្រង់ទំនាក់ទំនង និង `@media` query សម្រាប់ទូរស័ព្ទ។
