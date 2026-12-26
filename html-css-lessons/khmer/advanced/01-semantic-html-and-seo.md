# កម្រិតខ្ពស់ ០១: Semantic HTML និង SEO

## ពន្យល់ឱ្យងាយយល់
**Semantic HTML** មានន័យថា ការប្រើ Tags ដែលបង្ហាញពី *អត្ថន័យ* នៃខ្លឹមសារ ជំនួសឱ្យការប្រើ `<div>` គ្រប់កន្លែង។ ឧទាហរណ៍ `<header>`, `<nav>`, `<main>`, និង `<footer>` ជួយឱ្យទាំង **ម៉ាស៊ីនស្វែងរក (SEO / Google)** និង **កម្មវិធីអានអេក្រង់ (Accessibility)** យល់ច្បាស់ពីរចនាសម្ព័ន្ធទំព័ររបស់អ្នក។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. រចនាសម្ព័ន្ធទំព័រ Semantic HTML5
ជំនួស `<div class="header">` និង `<div class="footer">` ដោយ Tags ដែលមានន័យ៖

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>រៀនបង្កើតវេបសាយ — មគ្គុទ្ទេសក៍ Semantic HTML</title>
  <meta name="description" content="មេរៀនងាយយល់អំពី Semantic HTML និង SEO សម្រាប់អ្នកចាប់ផ្តើម។" />
</head>
<body>
  <header>
    <h1>DevBlog</h1>
    <nav aria-label="ម៉ឺនុយមេ">
      <a href="/">ទំព័រដើម</a>
      <a href="/articles">អត្ថបទ</a>
    </nav>
  </header>

  <main>
    <article>
      <h2>ហេតុអ្វី Semantic HTML សំខាន់?</h2>
      <p>ផ្សាយថ្ងៃទី <time datetime="2026-05-01">១ ឧសភា ២០២៦</time></p>
      <p>Semantic tags ជួយឱ្យទំព័រងាយចូលប្រើ និងមានចំណាត់ថ្នាក់ល្អលើ Google។</p>
    </article>

    <aside>
      <h3>តំណភ្ជាប់ពាក់ព័ន្ធ</h3>
      <ul>
        <li><a href="#seo">មូលដ្ឋាន SEO</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 DevBlog. រក្សាសិទ្ធិគ្រប់យ៉ាង។</p>
  </footer>
</body>
</html>
```

### ២. រូបភាពជាមួយចំណងជើង (`<figure>` & `<figcaption>`)
ប្រើ `<figure>` និង `<figcaption>` ពេលរូបភាពត្រូវការអក្សរពន្យល់នៅខាងក្រោម៖

```html
<figure>
  <img src="layout-diagram.png" alt="ដ្យាក្រាមបង្ហាញ header, main, និង footer" />
  <figcaption>រូបភាពទី ១៖ រចនាសម្ព័ន្ធ Semantic HTML5 ស្តង់ដារ។</figcaption>
</figure>
```

### ៣. Meta Tags សំខាន់ៗសម្រាប់ SEO ក្នុង `<head>`
Google និងបណ្តាញសង្គមអាន `<meta>` tags ដើម្បីបង្ហាញចំណងជើង និងផ្ទាំងមើលជាមុន (Preview)៖

```html
<head>
  <title>ហាងកាហ្វេល្អបំផុតនៅភ្នំពេញ | CityGuide</title>
  <meta name="description" content="ស្វែងរកហាងកាហ្វេស្ងប់ស្ងាត់ទាំង ១០ នៅភ្នំពេញសម្រាប់សិក្សា និងធ្វើការ។" />
  <!-- Open Graph tags សម្រាប់ Facebook / Telegram -->
  <meta property="og:title" content="ហាងកាហ្វេល្អបំផុតនៅភ្នំពេញ" />
  <meta property="og:description" content="ហាងកាហ្វេស្ងប់ស្ងាត់ទាំង ១០ សម្រាប់សិក្សា និងធ្វើការ។" />
</head>
```

---

## តារាងសង្ខេប៖ Semantic Tags

| Tag | អត្ថន័យ / ការប្រើប្រាស់ |
| :--- | :--- |
| `<header>` | ផ្នែកក្បាលទំព័រ Logo ឬចំណងជើងណែនាំ |
| `<nav>` | តំណភ្ជាប់ម៉ឺនុយមេ |
| `<main>` | ខ្លឹមសារចម្បងរបស់ទំព័រ (ប្រើតែម្តងគត់!) |
| `<article>` | ខ្លឹមសារឯករាជ្យ (អត្ថបទប្លុក ព័ត៌មាន) |
| `<section>` | ក្រុមខ្លឹមសារតាមប្រធានបទ |
| `<aside>` | របារចំហៀង ឬតំណភ្ជាប់បន្ថែម |
| `<footer>` | ផ្នែកបាតទំព័រ ព័ត៌មានទំនាក់ទំនង |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** កុំប្រើ `<div>` បើមាន Semantic tag ដែលសមរម្យ! កម្មវិធីអានអេក្រង់អនុញ្ញាតឱ្យអ្នកប្រើលោតទៅ `<main>` ឬ `<nav>` ដោយផ្ទាល់។

> **Tip:** សរសេរ `<meta name="description">` ឱ្យខ្លីក្រោម ~១៥៥ តួអក្សរ ដើម្បីកុំឱ្យ Google កាត់ផ្តាច់ពាក្យក្នុងលទ្ធផលស្វែងរក។

> **Tip:** កុំរំលងលំដាប់ចំណងជើង (ឧ. លោតពី `<h1>` ទៅ `<h4>` ភ្លាមៗ)។ គួររក្សាលំដាប់ `h1` → `h2` → `h3`។

---

## លំហាត់អនុវត្ត
បង្កើតទំព័រប្លុក `blog-post.html` ដោយប្រើ Semantic HTML៖
១. ដាក់ `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, និង `<footer>`។
២. បន្ថែម `<title>` និង `<meta name="description">` ក្នុង `<head>`។
៣. នៅក្នុង `<article>` ដាក់ `<h1>`, `<time datetime="...">`, និង `<figure>` ដែលមាន `<img>` និង `<figcaption>`។
៤. ពិនិត្យមើលថាលំដាប់ចំណងជើងមិនមានការរំលង (`h1` → `h2` → `h3`)។
