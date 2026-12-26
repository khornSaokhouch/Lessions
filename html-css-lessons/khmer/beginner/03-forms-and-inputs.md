# កម្រិតដំបូង ០៣: ទម្រង់បែបបទ (Forms) និង Inputs

## ពន្យល់ឱ្យងាយយល់
**Forms** (`<form>`) គឺជាវិធីដែលវេបសាយប្រមូលទិន្នន័យពីអ្នកប្រើប្រាស់ ដូចជា ទម្រង់ចូលប្រើ (Login) ប្រអប់ស្វែងរក និងទម្រង់ទំនាក់ទំនង។ នៅក្នុង Form អ្នកដាក់ **Inputs** (ប្រអប់បញ្ចូលអក្សរ ពាក្យសម្ងាត់ ប្រអប់ធីក និងប៊ូតុង) ដើម្បីឱ្យអ្នកប្រើវាយបញ្ចូល ឬជ្រើសរើសចម្លើយ។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. ទម្រង់ទំនាក់ទំនងសាមញ្ញ
គ្រប់ Input គួរមាន `<label>` ភ្ជាប់ជាមួយវាដោយប្រើ `for` និង `id` (ឱ្យត្រូវគ្នា)៖

```html
<form action="/submit" method="POST">
  <!-- ប្រអប់បញ្ចូលអក្សរ -->
  <label for="fullname">ឈ្មោះពេញ៖</label>
  <input type="text" id="fullname" name="fullname" placeholder="ឧ. តារា" required />

  <br /><br />

  <!-- ប្រអប់អ៊ីមែល (Browser ពិនិត្យសញ្ញា @ ដោយស្វ័យប្រវត្តិ) -->
  <label for="email">អ៊ីមែល៖</label>
  <input type="email" id="email" name="email" placeholder="you@example.com" required />

  <br /><br />

  <!-- ប៊ូតុងបញ្ជូន -->
  <button type="submit">ផ្ញើសារ</button>
</form>
```

### ២. ពាក្យសម្ងាត់, Checkboxes, និង Radio Buttons
Attribute `type` ខុសៗគ្នាបង្កើតបានប្រអប់ជ្រើសរើសខុសៗគ្នា៖

```html
<form>
  <!-- ប្រអប់ពាក្យសម្ងាត់លាក់អក្សរជាចំណុចមូល -->
  <label for="pass">ពាក្យសម្ងាត់៖</label>
  <input type="password" id="pass" name="password" minlength="6" required />

  <p>ជ្រើសរើសកម្រិតរបស់អ្នក (រើសបានតែ ១)៖</p>
  <!-- Radio buttons ដែលមាន "name" ដូចគ្នា អនុញ្ញាតឱ្យរើសបានតែ ១ ប៉ុណ្ណោះ -->
  <input type="radio" id="beg" name="level" value="beginner" checked />
  <label for="beg">កម្រិតដំបូង</label>

  <input type="radio" id="int" name="level" value="intermediate" />
  <label for="int">កម្រិតមធ្យម</label>

  <p>ចំណាប់អារម្មណ៍ (រើសបានច្រើន)៖</p>
  <!-- Checkboxes អាចរើសបានច្រើន -->
  <input type="checkbox" id="html" name="topic" value="html" />
  <label for="html">HTML</label>

  <input type="checkbox" id="css" name="topic" value="css" />
  <label for="css">CSS</label>
</form>
```

### ៣. បញ្ជីទម្លាក់ចុះ (`<select>`) និងប្រអប់អក្សរច្រើនបន្ទាត់ (`<textarea>`)
សម្រាប់សារវែងៗ ឬជម្រើសច្រើន៖

```html
<form>
  <label for="country">ប្រទេស៖</label>
  <select id="country" name="country">
    <option value="kh">កម្ពុជា</option>
    <option value="th">ថៃ</option>
    <option value="jp">ជប៉ុន</option>
  </select>

  <br /><br />

  <label for="bio">អំពីខ្លួនអ្នក៖</label><br />
  <textarea id="bio" name="bio" rows="4" cols="30" placeholder="សរសេរអំពីខ្លួនអ្នក..."></textarea>
</form>
```

---

## តារាងសង្ខេប៖ ប្រភេទ Input និង Attributes

| Tag / Attribute | មុខងារ | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| `<label for="x">` | ពិពណ៌នា Input (`for` ត្រូវដូច `id`) | `<label for="age">អាយុ</label>` |
| `type="text"` / `email` / `password` | អក្សរធម្មតា អ៊ីមែល ឬពាក្យសម្ងាត់ | `<input type="email" />` |
| `type="radio"` | រើសបាន ១ ក្នុងក្រុម (`name` ដូចគ្នា) | `<input type="radio" name="plan" />` |
| `type="checkbox"` | រើសបានច្រើន ឬមិនរើស | `<input type="checkbox" name="agree" />` |
| `<select>` + `<option>` | បញ្ជីទម្លាក់ចុះ (Dropdown) | `<select><option>A</option></select>` |
| `<textarea>` | ប្រអប់សរសេរអក្សរច្រើនបន្ទាត់ | `<textarea rows="4"></textarea>` |
| `required` / `placeholder` | បង្ខំឱ្យបំពេញ / អក្សរណែនាំ | `<input required placeholder="ឈ្មោះ" />` |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** ត្រូវដាក់ Attribute `name` ឱ្យគ្រប់ `<input>` ជានិច្ច! បើគ្មាន `name` ទេ Browser នឹងមិនបញ្ជូនទិន្នន័យនោះពេលចុច Submit ឡើយ។

> **Tip:** សម្រាប់ Radio buttons គ្រប់ជម្រើសក្នុងក្រុមតែមួយ **ត្រូវតែមាន `name` ដូចគ្នាបេះបិទ** (ឧ. `name="gender"`)។

> **Tip:** ប្រើ `type="email"` ឬ `type="number"` ជំនួស `type="text"` តាមប្រភេទទិន្នន័យ ដើម្បីឱ្យលើទូរស័ព្ទបង្ហាញក្តារចុច `@` ឬលេខដោយស្វ័យប្រវត្តិ។

---

## លំហាត់អនុវត្ត
បង្កើតទម្រង់ចុះឈ្មោះ `register.html` ដែលមាន៖
១. ប្រអប់បញ្ចូល **Username** (`type="text"`, `required`)។
២. ប្រអប់បញ្ចូល **Email** (`type="email"`, `required`)។
៣. ប្រអប់បញ្ចូល **Password** (`type="password"`, `minlength="8"`)។
៤. បញ្ជីទម្លាក់ចុះ `<select>` សម្រាប់ **ភាសាដែលចូលចិត្ត** (`HTML`, `CSS`, `JavaScript`)។
៥. Checkbox សម្រាប់ **"ខ្ញុំយល់ព្រមតាមលក្ខខណ្ឌ"** (`required`)។
៦. ប៊ូតុង `<button type="submit">បង្កើតគណនី</button>`។
