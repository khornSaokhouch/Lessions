# កម្រិតដំបូង ០១: Components និង JSX

## ពន្យល់ឱ្យងាយយល់
សូមស្រមៃថាការសរសេរកម្មវិធី React គឺដូចជាការផ្គុំដុំ LEGO អញ្ចឹង។ **Component** នីមួយៗគឺជាដុំ LEGO តូចមួយដែលអាចប្រើឡើងវិញបាន ដូចជា ប៊ូតុង (Button), របារម៉ឺនុយ (Navbar) ឬ កាតព័ត៌មានអ្នកប្រើប្រាស់។ ជំនួសឱ្យការសរសេរកូដ HTML វែងអន្លាយក្នុងឯកសារតែមួយ អ្នកអាចបង្កើត Component តូចៗ រួចផ្គុំវាចូលគ្នា។

**JSX (JavaScript XML)** គឺជាទម្រង់សរសេរកូដដែលមើលទៅដូច HTML ប៉ុន្តែវាស្ថិតនៅក្នុង JavaScript ដើម្បីឱ្យអ្នកអាចបញ្ចូលអថេរ (variables) និងលក្ខខណ្ឌផ្សេងៗបានយ៉ាងងាយស្រួល។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ការបង្កើតគម្រោង React ជាមួយ Vite
```bash
# បង្កើតគម្រោង React ថ្មី
npm create vite@latest my-react-app -- --template react

# ចូលទៅក្នុង folder គម្រោង និងដំឡើង packages
cd my-react-app
npm install

# បើកដំណើរការម៉ាស៊ីនមេសម្រាប់អភិវឌ្ឍន៍
npm run dev
```

### ២. Component ដំបូងរបស់អ្នក (`src/App.jsx`)
Component នៅក្នុង React គឺជា function របស់ JavaScript ដែលឈ្មោះរបស់វា **ត្រូវតែផ្តើមដោយអក្សរធំ** ហើយត្រឡប់ (return) ជា JSX។

```jsx
// ឈ្មោះ Component ត្រូវតែផ្តើមដោយអក្សរធំ (ឧ. Greeting មិនមែន greeting ទេ)
function Greeting() {
  const name = "សុខា";
  const lessonNumber = 1;

  return (
    // ប្រើ className ជំនួស class នៅក្នុង JSX
    <div className="greeting-box">
      {/* ប្រើសញ្ញា {} ដើម្បីបញ្ចូលអថេរ ឬកូដ JavaScript */}
      <h1>សួស្តី, {name}!</h1>
      <p>សូមស្វាគមន៍មកកាន់មេរៀន React ទី {lessonNumber}។</p>
    </div>
  );
}

export default Greeting;
```

### ៣. ការផ្គុំ Components ច្រើនចូលគ្នា
អ្នកអាចហៅ Component មួយមកប្រើនៅក្នុង Component មួយទៀតបានដូច tag HTML ដែរ។

```jsx
function Header() {
  return <h1>ផ្ទាំងគ្រប់គ្រងការសិក្សា</h1>;
}

function Footer() {
  return <p>© 2025 មេរៀន React សម្រាប់អ្នកចាប់ផ្តើម</p>;
}

function App() {
  return (
    <>
      {/* <>...</> គឺជា Fragment សម្រាប់ខ្ចប់ elements ដោយមិនបង្កើត <div> បន្ថែម */}
      <Header />
      <main>
        <p>ថ្ងៃនេះយើងរៀនអំពី Components និង JSX!</p>
      </main>
      <Footer />
    </>
  );
}

export default App;
```

---

## តារាងសង្ខេបច្បាប់ JSX

| គោលគំនិត | HTML ធម្មតា | JSX នៅក្នុង React |
| :--- | :--- | :--- |
| CSS classes | `class="box"` | `className="box"` |
| បញ្ចូលតម្លៃ JS | មិនមានផ្ទាល់ទេ | `{variableName}` ឬ `{1 + 1}` |
| Tag បិទខ្លួនឯង | `<img src="...">` ឬ `<br>` | `<img src="..." />` ឬ `<br />` (ត្រូវមាន `/`) |
| Root element | សរសេរច្រើនជាប់គ្នាបាន | ត្រូវខ្ចប់ក្នុង `<div>` ឬ `<>...</>` តែមួយ |
| Comment | `<!-- comment -->` | `{/* comment */}` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** ត្រូវផ្តើមឈ្មោះ Component ដោយអក្សរធំជានិច្ច (`UserCard`, `Navbar`)។ បើអ្នកសរសេរ `function userCard()` នោះ React នឹងគិតថាវាជា HTML tag ធម្មតា ហើយមិនបង្ហាញអ្វីឡើយ។

> **គន្លឹះ:** ការត្រឡប់ tags ពីរជាប់គ្នាដោយគ្មានអ្វីខ្ចប់ (ដូចជា `<h1>សួស្តី</h1><p>លាហើយ</p>`) នឹងធ្វើឱ្យមាន Error។ សូមប្រើ `<>...</>` ខ្ចប់វាជាមួយគ្នា។

> **គន្លឹះ:** នៅក្នុង `{}` នៃ JSX អ្នកអាចដាក់បានតែ **expressions** (អ្វីដែលផលិតជាតម្លៃ ដូចជា `name`, `2 + 2`, `isOnline ? "បាទ" : "ទេ"`) មិនអាចដាក់ `if` ឬ `for` ផ្ទាល់បានទេ។

---

## លំហាត់អនុវត្ត
បង្កើត Component ឈ្មោះ `ProfileCard` នៅក្នុង `src/App.jsx`:
1. បង្កើត function component ឈ្មោះ `ProfileCard`។
2. នៅខាងក្នុង function នោះ សូមបង្កើតអថេរសម្រាប់ `name` (ឈ្មោះ), `role` (តួនាទី) និង `hobby` (ចំណង់ចំណូលចិត្ត)។
3. Return `<div>` ដែលមាន `<h2>` សម្រាប់ឈ្មោះ និង `<p>` សម្រាប់តួនាទី និងចំណង់ចំណូលចិត្ត ដោយប្រើ `{}`។
4. ហៅ `<ProfileCard />` មកបង្ហាញក្នុង `App` ចំនួន ២ ដង។
