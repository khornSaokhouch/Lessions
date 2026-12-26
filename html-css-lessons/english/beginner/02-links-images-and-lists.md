# Beginner 02: Links, Images & Lists

## In Simple Words
A web page isn't very useful if it's just plain text. **Links** (`<a>`) connect your page to other pages or websites, **Images** (`<img>`) display pictures, and **Lists** (`<ul>`, `<ol>`) organize items cleanly—like a shopping list or step-by-step recipe.

---

## Step-by-Step Code Examples

### 1. Creating Links with `<a>`
The `<a>` (anchor) tag uses the `href` attribute to tell the browser where to go when clicked:

```html
<!-- External link: opens in a new tab with target="_blank" -->
<a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer">
  Learn More on MDN
</a>

<!-- Internal link: goes to another HTML file in your project -->
<a href="about.html">About Us</a>

<!-- Email link: opens the user's email app -->
<a href="mailto:hello@example.com">Send Email</a>
```

### 2. Adding Images with `<img>`
The `<img>` tag is self-closing (it has no `</img>`). It needs two important attributes: `src` (where the image is) and `alt` (text description if the image fails to load):

```html
<!-- Image from a local folder -->
<img src="images/cat.jpg" alt="An orange cat sleeping on a sofa" width="300" />

<!-- Image from an online URL -->
<img
  src="https://via.placeholder.com/400x200"
  alt="Sample placeholder banner"
/>
```

### 3. Unordered (`<ul>`) and Ordered (`<ol>`) Lists
Use `<ul>` for bullet points (order doesn't matter) and `<ol>` for numbered steps (order matters). Each item inside uses `<li>`:

```html
<h3>Shopping List (Unordered)</h3>
<ul>
  <li>Coffee</li>
  <li>Bread</li>
  <li>Apples</li>
</ul>

<h3>Morning Routine (Ordered)</h3>
<ol>
  <li>Wake up</li>
  <li>Brush teeth</li>
  <li>Eat breakfast</li>
</ol>
```

---

## Quick Reference: Attributes & Tags

| Element / Attribute | Purpose | Example |
| :--- | :--- | :--- |
| `<a href="...">` | Clickable link to URL or file | `<a href="contact.html">Contact</a>` |
| `target="_blank"` | Opens link in a new browser tab | `<a href="..." target="_blank">` |
| `<img src="..." alt="...">` | Displays an image with fallback text | `<img src="logo.png" alt="Logo" />` |
| `<ul>` + `<li>` | Bulleted list | `<ul><li>Item</li></ul>` |
| `<ol>` + `<li>` | Numbered list | `<ol><li>Step 1</li></ol>` |

---

## Common Mistakes & Tips

> **Tip:** Always include `https://` for external links! Writing `href="google.com"` makes the browser look for a local file named `google.com` instead of going to the website.

> **Tip:** Never skip the `alt` attribute on `<img>`. Screen readers use it for visually impaired users, and it shows helpful text if the image link breaks.

> **Tip:** Only put `<li>` tags directly inside `<ul>` or `<ol>`. Putting a `<p>` or `<div>` directly inside `<ul>` without an `<li>` is invalid HTML.

---

## Mini Exercise
Build a `favorites.html` page that includes:
1. An `<h1>` heading titled `"My Favorite Things"`.
2. An **ordered list** (`<ol>`) of your top 3 favorite movies or foods.
3. An **unordered list** (`<ul>`) of 3 websites you visit often, where each `<li>` contains a clickable `<a>` link that opens in a new tab (`target="_blank"`).
4. At least one `<img>` tag with a clear `alt` description and a `width` of `250`.
