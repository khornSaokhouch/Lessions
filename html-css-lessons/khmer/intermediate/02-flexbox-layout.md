# កម្រិតមធ្យម ០២: Flexbox Layout

## ពន្យល់ឱ្យងាយយល់
**Flexbox** (Flexible Box Layout) គឺជាប្រព័ន្ធរៀបចំ Layout ១ វិមាត្រក្នុង CSS ដែលជួយឱ្យអ្នកតម្រៀបធាតុនានាជា **ជួរដេក (row)** ឬ **ជួរឈរ (column)** បានយ៉ាងងាយ។ ដោយគ្រាន់តែដាក់ `display: flex` លើធាតុមេ (Parent) វានឹងគ្រប់គ្រងការតម្រឹម និងគម្លាតរបស់ធាតុកូនខាងក្នុងដោយស្វ័យប្រវត្តិ។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. ការបង្កើតរបារម៉ឺនុយ (Navigation Bar)
ដាក់ `display: flex` លើ `<nav>` ដើម្បីឱ្យ Logo និងតំណភ្ជាប់តម្រៀបជាជួរដេក៖

```html
<nav class="navbar">
  <div class="logo">MySite</div>
  <ul class="nav-links">
    <li><a href="#">ទំព័រដើម</a></li>
    <li><a href="#">មេរៀន</a></li>
    <li><a href="#">ទំនាក់ទំនង</a></li>
  </ul>
</nav>
```

```css
.navbar {
  display: flex;
  justify-content: space-between; /* រុញ Logo ទៅឆ្វេង តំណភ្ជាប់ទៅស្តាំ */
  align-items: center;            /* តម្រឹមកណ្តាលតាមបញ្ឈរ */
  padding: 16px 24px;
  background-color: #1e293b;
  color: white;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 20px; /* គម្លាតស្អាតរវាងតំណភ្ជាប់ */
  margin: 0;
  padding: 0;
}
```

### ២. ការដាក់នៅកណ្តាលអេក្រង់ទាំងស្រុង
ការដាក់ធាតុមួយនៅកណ្តាលអេក្រង់ (ទាំងផ្ដេក និងបញ្ឈរ) ប្រើតែ ៣ បន្ទាត់ប៉ុណ្ណោះ៖

```css
.center-screen {
  display: flex;
  justify-content: center; /* កណ្តាលតាមផ្ដេក */
  align-items: center;     /* កណ្តាលតាមបញ្ឈរ */
  min-height: 100vh;       /* កម្ពស់ពេញអេក្រង់ */
}
```

### ៣. កាតដែលបត់បែនចុះបន្ទាត់ (Responsive Wrapping)
ប្រើ `flex-wrap: wrap` ដើម្បីឱ្យកាតធ្លាក់ចុះជួរថ្មីលើអេក្រង់តូច៖

```css
.card-row {
  display: flex;
  flex-wrap: wrap; /* អនុញ្ញាតឱ្យធាតុចុះជួរថ្មី */
  gap: 16px;
}

.card {
  flex: 1 1 250px; /* រីក, រួម, និងទទឹងអប្បបរមា 250px */
  padding: 20px;
  background: #f1f5f9;
  border-radius: 8px;
}
```

---

## តារាងសង្ខេប៖ Flexbox Properties

| Property (លើធាតុមេ) | តម្លៃទូទៅ | ឥទ្ធិពល |
| :--- | :--- | :--- |
| `display` | `flex` | បើកដំណើរការ Flexbox |
| `flex-direction` | `row` (លំនាំដើម), `column` | កំណត់ទិសដៅមេ (ផ្តេក ឬបញ្ឈរ) |
| `justify-content` | `flex-start`, `center`, `space-between` | តម្រឹមតាម **ទិសដៅមេ** |
| `align-items` | `stretch`, `center`, `flex-start`, `flex-end` | តម្រឹមតាម **ទិសដៅកាត់** |
| `flex-wrap` | `nowrap`, `wrap` | អនុញ្ញាតឱ្យចុះជួរថ្មី |
| `gap` | `16px`, `1rem` | បន្ថែមគម្លាតរវាងធាតុកូន |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** `display: flex` មានឥទ្ធិពលតែលើ **កូនផ្ទាល់ (Direct children)** ប៉ុណ្ណោះ។ ចៅៗខាងក្នុងមិនទទួលឥទ្ធិពលទេ លុះត្រាតែធាតុមេរបស់វាមាន `display: flex` ដែរ។

> **Tip:** ពេលអ្នកប្តូរទៅ `flex-direction: column` នោះ `justify-content` និង `align-items` នឹងប្តូរទិសដៅគ្នា!

> **Tip:** ប្រើ `gap` ជំនួស `margin` លើធាតុ Flex ព្រោះវាបន្ថែមគម្លាតតែ *រវាង* ធាតុប៉ុណ្ណោះ មិនប៉ះពាល់គែមខាងក្រៅទេ។

---

## លំហាត់អនុវត្ត
បង្កើតផ្នែកតម្លៃ (Pricing) ដែលមាន ៣ កាតដោយប្រើ Flexbox៖
១. បង្កើត `<div class="pricing">` ដែលមាន `<div class="plan">` ចំនួន ៣ ខាងក្នុង (Basic, Pro, Team)។
២. កំណត់ `.pricing` មាន `display: flex`, `flex-wrap: wrap`, `gap: 20px`, និង `justify-content: center`។
៣. ដាក់ `.plan` នីមួយៗមាន `flex: 1 1 220px`, `padding: 24px`, និងស៊ុមស្តើងមួយ។
៤. បង្រួមទំហំ Browser ដើម្បីមើលកាតទាំង ៣ ចុះជួរដោយស្វ័យប្រវត្តិ!
