# កម្រិតខ្ពស់ ០៣: គម្រោងបញ្ចប់ — វេបសាយ Portfolio ផ្ទាល់ខ្លួន

## ពន្យល់ឱ្យងាយយល់
ដល់ពេលរួមបញ្ចូល **អ្វីៗទាំងអស់** ដែលអ្នកបានរៀនក្នុង HTML & CSS ទៅជាគម្រោងជាក់ស្តែងមួយ៖ **វេបសាយ Portfolio ផ្ទាល់ខ្លួន**។ Portfolio បង្ហាញពីអត្តសញ្ញាណ ជំនាញ និងគម្រោងល្អៗរបស់អ្នកទៅកាន់និយោជក ឬអតិថិជន។

---

## គម្រោងជាជំហានៗ

### ១. រចនាសម្ព័ន្ធ Semantic HTML (`index.html`)
បង្កើត Layout ស្អាតដោយប្រើ `<header>`, `<main>`, `<section>`, និង `<footer>`៖

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>សុខា — Web Developer Portfolio</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="site-header">
    <nav class="container nav-bar">
      <a href="#" class="logo">Sokha.dev</a>
      <ul class="nav-links">
        <li><a href="#projects">គម្រោង</a></li>
        <li><a href="#contact">ទំនាក់ទំនង</a></li>
      </ul>
    </nav>
  </header>

  <main class="container">
    <section class="hero">
      <h1>សួស្តី! ខ្ញុំឈ្មោះ សុខា</h1>
      <p>អ្នកអភិវឌ្ឍន៍ Front-End កម្រិតដំបូង ដែលបង្កើតវេបសាយស្អាត និងបត់បែនតាមអេក្រង់។</p>
      <a href="#projects" class="btn">មើលស្នាដៃរបស់ខ្ញុំ</a>
    </section>

    <section id="projects" class="projects">
      <h2>គម្រោង</h2>
      <div class="project-grid">
        <article class="card">
          <h3>ទំព័រមុខម្ហូប</h3>
          <p>បង្កើតដោយប្រើ Semantic HTML និង CSS Grid។</p>
        </article>
        <article class="card">
          <h3>ទម្រង់ Login</h3>
          <p>ទម្រង់ដែលមានសុពលភាព និង Flexbox។</p>
        </article>
        <article class="card">
          <h3>Landing Page</h3>
          <p>ប្រើ CSS Variables និងចលនា Hover រលូន។</p>
        </article>
      </div>
    </section>
  </main>

  <footer id="contact" class="site-footer">
    <p>ទំនាក់ទំនង៖ <a href="mailto:sokha@example.com">sokha@example.com</a></p>
  </footer>
</body>
</html>
```

### ២. ការតុបតែងដោយ CSS Variables, Flexbox និង Grid (`style.css`)
រួមបញ្ចូល CSS Variables, Flexbox (សម្រាប់ Navbar) និង Grid (សម្រាប់កាតគម្រោង)៖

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

## បញ្ជីត្រួតពិនិត្យគម្រោង

- [ ] **Semantic HTML**: ប្រើ `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`។
- [ ] **Box Model**: មាន `* { box-sizing: border-box; }` និងគម្លាតស្អាត។
- [ ] **Flexbox**: Navbar តម្រឹម Logo និងតំណភ្ជាប់បានត្រឹមត្រូវ។
- [ ] **CSS Grid**: កាតគម្រោងប្រើ `repeat(auto-fit, minmax(260px, 1fr))` សម្រាប់ទូរស័ព្ទ។
- [ ] **Variables & Motion**: ប្រើ `:root` variables និងចលនា `:hover`។

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** កំណត់ទទឹងអតិបរមា (`max-width`) ប្រហែល `1000px`–`1200px` ជាមួយ `margin: 0 auto;` ដើម្បីកុំឱ្យអក្សរវែងពេកលើអេក្រង់ធំ។

> **Tip:** ត្រូវសាកល្បង Portfolio របស់អ្នកលើទាំងទំហំកុំព្យូទ័រ និងទូរស័ព្ទក្នុង Browser DevTools មុនពេលចែករំលែក។

---

## លំហាត់អនុវត្ត
កែប្រែ Portfolio នេះឱ្យក្លាយជារបស់អ្នក៖
១. ប្តូរឈ្មោះ `"សុខា"` ទៅជាឈ្មោះ ប្រវត្តិសង្ខេប និងអ៊ីមែលរបស់អ្នក។
២. បន្ថែមផ្នែក `"ជំនាញ"` (`<section id="skills">`) ដោយប្រើ Flexbox `<ul>` សម្រាប់បង្ហាញជំនាញ (HTML, CSS, Flexbox, Grid)។
៣. បន្ថែម `<form>` ទំនាក់ទំនងក្នុង Footer ដែលមានឈ្មោះ អ៊ីមែល និងសារ។
៤. ប្តូរពណ៌ `--primary` ក្នុង `:root` ទៅជាពណ៌ដែលអ្នកចូលចិត្ត!
