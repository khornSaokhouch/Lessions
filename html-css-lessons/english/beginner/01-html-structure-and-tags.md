# Beginner 01: HTML Structure & Tags

## In Simple Words
**HTML** (HyperText Markup Language) is the skeleton of every web page. Think of it like the frame of a house: before you paint the walls or add furniture, you need walls, doors, and rooms. HTML uses **tags** (like `<h1>` and `<p>`) to tell the browser what each piece of content is—whether it is a heading, a paragraph, or a button.

---

## Step-by-Step Code Examples

### 1. The Basic HTML5 Page Skeleton
Every HTML page starts with the same core structure. Save this as `index.html` and open it in any web browser:

```html
<!DOCTYPE html> <!-- Tells the browser this is a modern HTML5 document -->
<html lang="en"> <!-- Root element; "en" sets the page language to English -->
<head>
  <meta charset="UTF-8" /> <!-- Supports all characters, including Khmer & emojis -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0" /> <!-- Makes the page mobile-friendly -->
  <title>My First Page</title> <!-- Shown on the browser tab -->
</head>
<body>
  <!-- Everything inside <body> is visible on the web page -->
  <h1>Hello, World!</h1>
  <p>This is my very first web page.</p>
</body>
</html>
```

### 2. Headings, Paragraphs, and Text Formatting
Use headings (`<h1>` to `<h6>`) to organize your page like a book outline, and `<p>` for normal text:

```html
<body>
  <h1>Main Book Title</h1>        <!-- Biggest heading (use once per page) -->
  <h2>Chapter 1: Getting Started</h2>
  <h3>Section 1.1: Why Learn HTML?</h3>

  <p>
    HTML is <strong>easy to learn</strong> and <em>fun to practice</em>.
  </p>

  <p>
    Line one.<br /> <!-- <br /> creates a single line break -->
    Line two.
  </p>

  <hr /> <!-- Draws a horizontal divider line -->
</body>
```

### 3. Nested Tags (Tags Inside Tags)
HTML elements can live inside other elements. Always close the inner tag before closing the outer tag:

```html
<div>
  <h2>About Me</h2>
  <p>
    Hi! My name is <strong>Sokha</strong> and I am learning
    <mark>web development</mark>.
  </p>
</div>
```

---

## Quick Reference: Essential HTML Tags

| Tag | Meaning | Example |
| :--- | :--- | :--- |
| `<!DOCTYPE html>` | Declares HTML5 document | First line of every `.html` file |
| `<head>` | Page settings & metadata (not visible) | `<title>`, `<meta>` |
| `<body>` | Visible page content | Headings, paragraphs, images |
| `<h1>` – `<h6>` | Headings (`<h1>` largest, `<h6>` smallest) | `<h1>Welcome</h1>` |
| `<p>` | Paragraph of text | `<p>Hello!</p>` |
| `<strong>` / `<em>` | Bold (important) / Italic (emphasis) | `<strong>Note:</strong>` |
| `<br />` / `<hr />` | Line break / Horizontal rule (self-closing) | `<br />` |

---

## Common Mistakes & Tips

> **Tip:** Always close your tags! Writing `<p>Hello` without `</p>` can break the layout of everything below it. Most code editors (like VS Code) auto-close tags for you.

> **Tip:** Use only **one `<h1>`** per page for the main title. Use `<h2>` and `<h3>` for subheadings—this helps both readers and search engines understand your page.

> **Tip:** Don't use `<br />` multiple times just to add space between paragraphs. Use separate `<p>` tags or CSS margins instead.

---

## Mini Exercise
Create a file named `about-me.html` on your computer and complete these steps:
1. Add the full HTML5 skeleton (`<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`).
2. Set the `<title>` to `"About Me - [Your Name]"`.
3. Inside `<body>`, add an `<h1>` with your name, an `<h2>` titled `"My Hobbies"`, and two `<p>` paragraphs describing what you like to do.
4. Use `<strong>` on one important word and `<em>` on another, then add an `<hr />` at the bottom.
5. Open `about-me.html` in your browser to see your work!
