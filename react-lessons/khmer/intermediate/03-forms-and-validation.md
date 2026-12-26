# កម្រិតមធ្យម ០៣: Forms និងការត្រួតពិនិត្យទិន្នន័យ (Validation)

## ពន្យល់ឱ្យងាយយល់
នៅក្នុង HTML ធម្មតា `<input>` គ្រប់គ្រងអក្សរដោយខ្លួនឯង។ ប៉ុន្តែនៅក្នុង React យើងនិយមប្រើ **Controlled Components**៖ React រក្សាទុកតម្លៃរបស់ input នៅក្នុង `useState` ហើយធ្វើបច្ចុប្បន្នភាពរាល់ពេលអ្នកប្រើប្រាស់វាយអក្សរតាមរយៈ `onChange`។

ហេតុអ្វីត្រូវធ្វើដូច្នេះ? ព្រោះនៅពេល React គ្រប់គ្រង input អ្នកអាចពិនិត្យមើលភាពត្រឹមត្រូវ (validate) ភ្លាមៗ បង្ហាញសារកំហុស ឬសម្អាត form បន្ទាប់ពីបញ្ជូនរួចបានយ៉ាងងាយ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. Controlled Form ជាមួយ Object State តែមួយ
ជំនួសឱ្យការបង្កើត `useState` ច្រើន អ្នកអាចរក្សាទុកទិន្នន័យទាំងអស់ក្នុង object តែមួយ ហើយកែប្រែដោយប្រើ `[e.target.name]`។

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
      newErrors.username = "ឈ្មោះត្រូវមានយ៉ាងតិច ៣ តួអក្សរ។";
    }
    if (!form.email.includes("@")) {
      newErrors.email = "សូមបញ្ចូលអ៊ីមែលឱ្យបានត្រឹមត្រូវ។";
    }
    if (form.password.length < 6) {
      newErrors.password = "ពាក្យសម្ងាត់ត្រូវមានយ៉ាងតិច ៦ តួអក្សរ។";
    }
    return newErrors;
  }

  function handleSubmit(e) {
    e.preventDefault(); // ការពារកុំឱ្យទំព័រ Refresh!
    const validationErrors = validate();
    setErrors(validationErrors);

    if (Object.keys(validationErrors).length === 0) {
      setSubmitted(true);
      console.log("ទិន្នន័យបានបញ្ជូន:", form);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>ឈ្មោះអ្នកប្រើ:</label>
        <input name="username" value={form.username} onChange={handleChange} />
        {errors.username && <p style={{ color: "red" }}>{errors.username}</p>}
      </div>

      <div>
        <label>អ៊ីមែល:</label>
        <input name="email" type="email" value={form.email} onChange={handleChange} />
        {errors.email && <p style={{ color: "red" }}>{errors.email}</p>}
      </div>

      <div>
        <label>ពាក្យសម្ងាត់:</label>
        <input name="password" type="password" value={form.password} onChange={handleChange} />
        {errors.password && <p style={{ color: "red" }}>{errors.password}</p>}
      </div>

      <button type="submit">បង្កើតគណនី</button>
      {submitted && <p style={{ color: "green" }}>បង្កើតគណនីជោគជ័យ!</p>}
    </form>
  );
}
```

### ២. Checkbox និង Select Dropdown
Checkbox ប្រើ `checked` និង `e.target.checked` ជំនួស `value`។

```jsx
import { useState } from "react";

function PreferencesForm() {
  const [role, setRole] = useState("student");
  const [agree, setAgree] = useState(false);

  return (
    <div>
      <select value={role} onChange={(e) => setRole(e.target.value)}>
        <option value="student">សិស្ស</option>
        <option value="developer">អ្នកអភិវឌ្ឍន៍</option>
        <option value="designer">អ្នករចនា</option>
      </select>

      <label>
        <input
          type="checkbox"
          checked={agree}
          onChange={(e) => setAgree(e.target.checked)}
        />
        ខ្ញុំយល់ព្រមតាមលក្ខខណ្ឌ
      </label>
    </div>
  );
}
```

---

## តារាងសង្ខេប Controlled Inputs

| ប្រភេទ Input | Prop តម្លៃ | Event កែប្រែ |
| :--- | :--- | :--- |
| Text / Email / Password | `value={text}` | `onChange={(e) => setText(e.target.value)}` |
| Textarea | `value={bio}` | `onChange={(e) => setBio(e.target.value)}` |
| Select dropdown | `value={choice}` | `onChange={(e) => setChoice(e.target.value)}` |
| Checkbox | `checked={isChecked}` | `onChange={(e) => setIsChecked(e.target.checked)}` |
| ការបញ្ជូន Form | `<form onSubmit={handleSubmit}>` | ត្រូវហៅ `e.preventDefault()` ជាមុន |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** ត្រូវហៅ `e.preventDefault()` នៅក្នុង `handleSubmit` ជានិច្ច។ បើមិនដូច្នោះទេ Browser នឹង Refresh ទំព័រទាំងមូល ហើយលុប State របស់អ្នកចោល។

> **គន្លឹះ:** កុំចាប់ផ្តើម state របស់ input ដោយ `undefined` (`useState()`)។ ត្រូវដាក់អក្សរទទេ `useState("")` ជានិច្ច។

> **គន្លឹះ:** ដាក់ `onSubmit` លើ `<form>` ជំនួសឱ្យ `onClick` លើប៊ូតុង ដើម្បីឱ្យការចុចគ្រាប់ចុច `Enter` អាចបញ្ជូន Form បានដែរ។

---

## លំហាត់អនុវត្ត
បង្កើត `ContactForm`:
1. បង្កើត controlled inputs សម្រាប់ `name`, `email`, និង `message` (`<textarea>`)។
2. ត្រួតពិនិត្យពេល submit៖ `name` មិនអាចទទេ, `email` ត្រូវមាន `@`, និង `message` ត្រូវមានយ៉ាងតិច ១០ តួអក្សរ។
3. បង្ហាញសារកំហុសពណ៌ក្រហមនៅខាងក្រោមប្រអប់នីមួយៗដែលខុស។
4. ពេលត្រឹមត្រូវទាំងអស់ បង្ហាញសារជោគជ័យ និងសម្អាតប្រអប់ input ទាំងអស់។
