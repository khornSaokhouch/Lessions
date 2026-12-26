# Intermediate 03: Forms & Validation

## In Simple Words
In plain HTML, `<input>` elements manage their own text internally. In React, we usually use **Controlled Components**: React stores the input's value in `useState` and updates it on every keystroke via `onChange`.

Why do this? Because when React controls the input, you can instantly validate what the user types, show helpful error messages, disable the submit button until the form is valid, or clear the form after submission.

---

## Step-by-Step Examples

### 1. Controlled Form with Single State Object
Instead of creating 5 separate `useState` calls for 5 inputs, you can store all fields in one object and update them dynamically using `[e.target.name]`.

```jsx
import { useState } from "react";

function SignupForm() {
  const [form, setForm] = useState({
    username: "",
    email: "",
    password: "",
  });
  const [errors, setErrors] = useState({});
  const [submitted, setSubmitted] = useState(false);

  function handleChange(e) {
    const { name, value } = e.target;
    setForm((prev) => ({ ...prev, [name]: value }));
  }

  function validate() {
    const newErrors = {};
    if (form.username.trim().length < 3) {
      newErrors.username = "Username must be at least 3 characters.";
    }
    if (!form.email.includes("@")) {
      newErrors.email = "Please enter a valid email address.";
    }
    if (form.password.length < 6) {
      newErrors.password = "Password must be at least 6 characters.";
    }
    return newErrors;
  }

  function handleSubmit(e) {
    e.preventDefault(); // Prevent full page reload!
    const validationErrors = validate();
    setErrors(validationErrors);

    if (Object.keys(validationErrors).length === 0) {
      setSubmitted(true);
      console.log("Form submitted:", form);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Username:</label>
        <input name="username" value={form.username} onChange={handleChange} />
        {errors.username && <p style={{ color: "red" }}>{errors.username}</p>}
      </div>

      <div>
        <label>Email:</label>
        <input name="email" type="email" value={form.email} onChange={handleChange} />
        {errors.email && <p style={{ color: "red" }}>{errors.email}</p>}
      </div>

      <div>
        <label>Password:</label>
        <input name="password" type="password" value={form.password} onChange={handleChange} />
        {errors.password && <p style={{ color: "red" }}>{errors.password}</p>}
      </div>

      <button type="submit">Create Account</button>
      {submitted && <p style={{ color: "green" }}>Account created successfully!</p>}
    </form>
  );
}
```

### 2. Handling Checkboxes and Select Dropdowns
Checkboxes use `checked` and `e.target.checked` instead of `value`.

```jsx
import { useState } from "react";

function PreferencesForm() {
  const [role, setRole] = useState("student");
  const [agree, setAgree] = useState(false);

  return (
    <div>
      <select value={role} onChange={(e) => setRole(e.target.value)}>
        <option value="student">Student</option>
        <option value="developer">Developer</option>
        <option value="designer">Designer</option>
      </select>

      <label>
        <input
          type="checkbox"
          checked={agree}
          onChange={(e) => setAgree(e.target.checked)}
        />
        I agree to the terms
      </label>
    </div>
  );
}
```

---

## Quick Reference: Controlled Inputs

| Input Type | Value Prop | Change Event |
| :--- | :--- | :--- |
| Text / Email / Password | `value={text}` | `onChange={(e) => setText(e.target.value)}` |
| Textarea | `value={bio}` | `onChange={(e) => setBio(e.target.value)}` |
| Select dropdown | `value={choice}` | `onChange={(e) => setChoice(e.target.value)}` |
| Checkbox | `checked={isChecked}` | `onChange={(e) => setIsChecked(e.target.checked)}` |
| Form submit | `<form onSubmit={handleSubmit}>` | Call `e.preventDefault()` first |

---

## Common Mistakes & Tips

> **Tip:** Always call `e.preventDefault()` inside `handleSubmit`. Without it, the browser refreshes the entire page and wipes out your React state.

> **Tip:** Never initialize a controlled input with `undefined` (`useState()`). Always pass an empty string `useState("")` so React doesn't warn about switching from an uncontrolled to a controlled input.

> **Tip:** Put `onSubmit` on the `<form>` tag rather than `onClick` on the submit button—that way pressing the `Enter` key inside an input also submits the form naturally.

---

## Mini Exercise
Build a `ContactForm` component:
1. Create controlled inputs for `name`, `email`, and `message` (a `<textarea>`).
2. Add validation on submit: `name` cannot be empty, `email` must include `@`, and `message` must be at least 10 characters.
3. Display field-specific error messages in red below each invalid input.
4. When valid, show a success banner with the user's name and clear all inputs.
