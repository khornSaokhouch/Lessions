# Beginner 04: CSS Basics (Colors & Fonts)

## In Simple Words
If HTML is the skeleton of a house, **CSS** (Cascading Style Sheets) is the paint, lighting, and decoration. CSS controls how your HTML looks: text colors, background colors, font styles, text sizes, and spacing.

---

## Step-by-Step Code Examples

### 1. Linking a CSS File to HTML
The cleanest way to use CSS is to put your styles in a separate `style.css` file and link it inside your HTML `<head>`:

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Styled Page</title>
  <!-- Connects style.css to this HTML page -->
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <h1 class="title">Welcome to CSS</h1>
  <p id="intro">CSS makes plain HTML look great.</p>
</body>
</html>
```

### 2. Selectors, Colors, and Backgrounds
In `style.css`, you pick an element using a **selector** (tag name, `.class`, or `#id`) and apply `property: value;` rules inside `{ }`:

```css
/* Tag selector: styles ALL <p> elements */
p {
  color: #333333;            /* Dark gray text using Hex code */
  background-color: #f4f4f4; /* Light gray background */
}

/* Class selector (starts with a dot): reusable on many elements */
.title {
  color: rgb(37, 99, 235);   /* Blue text using RGB */
  background-color: #eff6ff;
}

/* ID selector (starts with #): used for ONE unique element */
#intro {
  color: darkgreen;          /* Named color */
}
```

### 3. Styling Fonts & Text
Make text readable and attractive by setting font family, size, weight, and alignment:

```css
body {
  /* Browser tries Arial first, then Helvetica, then any sans-serif font */
  font-family: Arial, Helvetica, sans-serif;
  font-size: 16px;
  line-height: 1.6; /* Space between lines for easy reading */
}

h1 {
  font-size: 32px;
  font-weight: bold;
  text-align: center;
  text-transform: uppercase; /* Makes text ALL CAPS */
}
```

---

## Quick Reference: CSS Selectors & Properties

| Concept | Syntax | Purpose |
| :--- | :--- | :--- |
| Tag Selector | `p { ... }` | Targets all `<p>` tags |
| Class Selector | `.card { ... }` | Targets any tag with `class="card"` |
| ID Selector | `#header { ... }` | Targets the unique tag with `id="header"` |
| `color` | `color: #1e293b;` | Sets text color |
| `background-color` | `background-color: #fff;` | Sets background color |
| `font-family` | `font-family: sans-serif;` | Sets the typeface |
| `font-size` / `line-height` | `font-size: 18px;` | Sets text size and line spacing |

---

## Common Mistakes & Tips

> **Tip:** Never forget the semicolon `;` at the end of every CSS line! Missing one semicolon can cause the browser to ignore the next rule too.

> **Tip:** Prefer **`.class` selectors** over `#id` selectors for styling. Classes can be reused on multiple elements and are much easier to maintain as your project grows.

> **Tip:** Always end `font-family` with a generic fallback like `sans-serif` or `serif` so the page still looks clean if the user doesn't have your primary font installed.

---

## Mini Exercise
Create `profile.html` and `style.css` in the same folder:
1. Link `style.css` inside `profile.html` using `<link rel="stylesheet" href="style.css" />`.
2. Add an `<h1>` with your name and a `<p class="bio">` describing yourself.
3. In `style.css`, set the `body` background color to `#f8fafc` and `font-family` to `Arial, sans-serif`.
4. Style `h1` with a color of `#0f172a`, `font-size: 36px`, and `text-align: center`.
5. Style `.bio` with `color: #475569`, `font-size: 18px`, and `line-height: 1.6`.
