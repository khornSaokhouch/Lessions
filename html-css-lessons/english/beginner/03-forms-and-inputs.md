# Beginner 03: Forms & Inputs

## In Simple Words
**Forms** (`<form>`) are how websites collect information from users—such as login screens, search bars, contact forms, and sign-up pages. Inside a form, you place **inputs** (text boxes, password fields, checkboxes, and buttons) so users can type or choose answers and submit them.

---

## Step-by-Step Code Examples

### 1. A Simple Contact Form
Every input should have a `<label>` connected to it using `for` and `id`. Clicking the label will focus the input automatically:

```html
<form action="/submit" method="POST">
  <!-- Text input -->
  <label for="fullname">Full Name:</label>
  <input type="text" id="fullname" name="fullname" placeholder="e.g. Dara" required />

  <br /><br />

  <!-- Email input (browser checks for @ symbol) -->
  <label for="email">Email Address:</label>
  <input type="email" id="email" name="email" placeholder="you@example.com" required />

  <br /><br />

  <!-- Submit button -->
  <button type="submit">Send Message</button>
</form>
```

### 2. Passwords, Checkboxes, and Radio Buttons
Different `type` attributes give you different controls:

```html
<form>
  <!-- Password input hides characters with dots -->
  <label for="pass">Password:</label>
  <input type="password" id="pass" name="password" minlength="6" required />

  <p>Choose your skill level (pick one):</p>
  <!-- Radio buttons with the same "name" allow only ONE selection -->
  <input type="radio" id="beg" name="level" value="beginner" checked />
  <label for="beg">Beginner</label>

  <input type="radio" id="int" name="level" value="intermediate" />
  <label for="int">Intermediate</label>

  <p>Interests (pick any):</p>
  <!-- Checkboxes allow MULTIPLE selections -->
  <input type="checkbox" id="html" name="topic" value="html" />
  <label for="html">HTML</label>

  <input type="checkbox" id="css" name="topic" value="css" />
  <label for="css">CSS</label>
</form>
```

### 3. Dropdowns (`<select>`) and Multi-line Text (`<textarea>`)
For long messages or long lists of options, use `<textarea>` and `<select>`:

```html
<form>
  <label for="country">Country:</label>
  <select id="country" name="country">
    <option value="kh">Cambodia</option>
    <option value="th">Thailand</option>
    <option value="jp">Japan</option>
  </select>

  <br /><br />

  <label for="bio">Short Bio:</label><br />
  <textarea id="bio" name="bio" rows="4" cols="30" placeholder="Tell us about yourself..."></textarea>
</form>
```

---

## Quick Reference: Common Input Types & Attributes

| Tag / Attribute | Purpose | Example |
| :--- | :--- | :--- |
| `<label for="x">` | Describes an input (`for` matches `id`) | `<label for="age">Age</label>` |
| `type="text"` / `email` / `password` | Single-line text, email, or hidden password | `<input type="email" />` |
| `type="radio"` | Pick one option from a group (same `name`) | `<input type="radio" name="plan" />` |
| `type="checkbox"` | Pick zero or more options | `<input type="checkbox" name="agree" />` |
| `<select>` + `<option>` | Dropdown menu | `<select><option>A</option></select>` |
| `<textarea>` | Multi-line text box | `<textarea rows="4"></textarea>` |
| `required` / `placeholder` | Makes field mandatory / shows hint text | `<input required placeholder="Name" />` |

---

## Common Mistakes & Tips

> **Tip:** Always give every `<input>` a `name` attribute! Without `name`, the browser won't include that field's data when the form is submitted.

> **Tip:** For radio buttons, all choices in the same group **must share the exact same `name`** (e.g., `name="gender"`). Otherwise, users will be able to select all of them at once.

> **Tip:** Use `type="email"` or `type="number"` instead of `type="text"` when appropriate—on mobile phones, this automatically shows the `@` key or number keypad!

---

## Mini Exercise
Create a `register.html` sign-up form with:
1. A text input for **Username** (`required`).
2. An email input for **Email** (`required`).
3. A password input for **Password** (`minlength="8"`).
4. A `<select>` dropdown for **Favorite Language** (`HTML`, `CSS`, `JavaScript`).
5. A checkbox for **"I agree to the terms"** (`required`).
6. A `<button type="submit">Create Account</button>`.
