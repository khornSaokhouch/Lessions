# កម្រិតដំបូង ០៤: ការរចនា (Styling) និង Assets

## ពន្យល់ឱ្យងាយយល់
កម្មវិធី React ត្រូវការពណ៌ គម្លាត ពុម្ពអក្សរ និងរូបភាពដូចគេហទំព័រទូទៅដែរ។ នៅក្នុង React អ្នកអាចរចនាម៉ូដ (Style) បាន ៣ វិធីសំខាន់ៗ៖
1. **ឯកសារ CSS ធម្មតា** (`import "./Button.css"`) — ងាយស្រួល និងធ្លាប់ស្គាល់ស្រាប់។
2. **CSS Modules** (`import styles from "./Button.module.css"`) — ដាក់ឈ្មោះ class ដាច់ដោយឡែកសម្រាប់ Component នីមួយៗ កុំឱ្យជាន់គ្នា។
3. **Inline `style` objects** (`style={{ color: "blue" }}`) — ល្អសម្រាប់តម្លៃដែលផ្លាស់ប្តូរតាម JavaScript។

សម្រាប់ **រូបភាព (Images)** ការ `import` វាផ្ទាល់នៅក្នុង JavaScript ជួយឱ្យ Vite ខ្ចប់ និងបង្កើនល្បឿនរូបភាពបានត្រឹមត្រូវ។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. CSS ធម្មតា និង `className` តាមលក្ខខណ្ឌ
```css
/* src/components/Alert.css */
.alert {
  padding: 12px 16px;
  border-radius: 8px;
  font-weight: 500;
}
.alert-success {
  background-color: #dcfce7;
  color: #166534;
}
.alert-error {
  background-color: #fee2e2;
  color: #991b1b;
}
```

```jsx
// src/components/Alert.jsx
import "./Alert.css";

function Alert({ type = "success", message }) {
  return <div className={`alert alert-${type}`}>{message}</div>;
}

export default Alert;
```

### ២. CSS Modules (Scoped Styles)
ឯកសារដែលបញ្ចប់ដោយ `.module.css` នឹងបង្កើតឈ្មោះ class ពិសេសដោយស្វ័យប្រវត្តិ ដើម្បីកុំឱ្យប៉ះពាល់ Component ផ្សេង។

```css
/* src/components/Card.module.css */
.card {
  border: 1px solid #e5e7eb;
  padding: 20px;
  border-radius: 12px;
}
.title {
  font-size: 1.25rem;
  color: #111827;
}
```

```jsx
// src/components/Card.jsx
import styles from "./Card.module.css";

function Card({ title, children }) {
  return (
    <div className={styles.card}>
      <h3 className={styles.title}>{title}</h3>
      <div>{children}</div>
    </div>
  );
}
```

### ៣. ការ Import រូបភាព និងប្រើ Inline Styles
នៅក្នុង Inline `style` ឈ្មោះ property របស់ CSS ត្រូវសរសេរជា **camelCase** (`backgroundColor` មិនមែន `background-color` ទេ)។

```jsx
import avatarImg from "../assets/avatar.png";

function UserBadge({ name, highlightColor = "#3b82f6" }) {
  return (
    <div
      style={{
        display: "flex",
        alignItems: "center",
        gap: "12px",
        borderLeft: `4px solid ${highlightColor}`,
        paddingLeft: "12px",
      }}
    >
      <img src={avatarImg} alt={`រូបភាពរបស់ ${name}`} width={48} height={48} />
      <span>{name}</span>
    </div>
  );
}
```

---

## តារាងសង្ខេបវិធី Styling និង Assets

| វិធីសាស្ត្រ | ទម្រង់កូដ | ស័ក្តិសមសម្រាប់ |
| :--- | :--- | :--- |
| CSS ធម្មតា | `import "./App.css"` + `className="box"` | Styles រួម និងគម្រោងតូចៗ |
| CSS Modules | `import s from "./Box.module.css"` + `className={s.box}` | Styles ដាច់ដោយឡែកមិនជាន់ឈ្មោះគ្នា |
| Inline `style` | `style={{ backgroundColor: color }}` | តម្លៃប្តូរតាម props ឬ state |
| រូបភាពក្នុង `src` | `import img from "./assets/photo.jpg"` | រូបភាពក្នុង `src/assets/` |
| ឯកសារក្នុង `public` | `<img src="/favicon.ico" />` | ឯកសារដាក់ក្នុង folder `public/` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** នៅក្នុង `style={{ ... }}` សញ្ញា `{}` ខាងក្រៅគឺជាកូដ JS ក្នុង JSX ចំណែក `{}` ខាងក្នុងគឺជា JavaScript object។ ត្រូវប្រើ camelCase (`fontSize`, `marginTop`) ហើយដាក់តម្លៃអក្សរក្នុងសញ្ញា `"..."`។

> **គន្លឹះ:** កុំសរសេរ `<img src="./assets/logo.png" />` ដោយមិនបាន `import` ព្រោះពេល Build ទៅជាផលិតផលពិត ផ្លូវនោះអាចនឹងបាត់រូបភាព។ ត្រូវ `import` ពី `src/assets/` ឬដាក់ក្នុង `public/`។

> **គន្លឹះ:** ត្រូវដាក់ `alt` លើ `<img>` ជានិច្ចដើម្បីជួយដល់ SEO និងអ្នកប្រើប្រាស់ Screen Reader។

---

## លំហាត់អនុវត្ត
រចនាកាត `TeamMember`:
1. បង្កើត `TeamMember.module.css` ដែលមាន class `.card`, `.avatar`, និង `.role`។
2. បង្កើត `TeamMember.jsx` ហើយ import CSS module ជា `styles`។
3. Import រូបភាព (ឬប្រើ URL រូបភាពគំរូ) សម្រាប់ `<img>` ហើយដាក់ class `styles.avatar`។
4. បន្ថែម inline `style` ដើម្បីប្តូរពណ៌ស៊ុម (border) តាម `color` prop ដែលបញ្ជូនពី `App`។
