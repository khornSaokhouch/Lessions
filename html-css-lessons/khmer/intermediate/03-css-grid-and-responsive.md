# កម្រិតមធ្យម ០៣: CSS Grid និង Responsive Design

## ពន្យល់ឱ្យងាយយល់
ខណៈពេលដែល Flexbox ល្អសម្រាប់ ១ វិមាត្រ (ជួរដេក ឬជួរឈរ) **CSS Grid** គឺជាប្រព័ន្ធ ២ វិមាត្រ—វាអាចគ្រប់គ្រង **ជួរដេក និងជួរឈរក្នុងពេលតែមួយ** ដូចតារាង Excel។ រួមជាមួយ **Media Queries** (`@media`) អ្នកអាចធ្វើឱ្យវេបសាយស្អាតលើទាំងទូរស័ព្ទ ថេប្លេត និងកុំព្យូទ័រ។

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ១. ការបង្កើត Grid ៣ ជួរឈរ
ប្រើ `display: grid` និង `grid-template-columns` ជាមួយឯកតា `fr` (fractional) ដើម្បីចែកទំហំស្មើគ្នា៖

```css
.gallery {
  display: grid;
  /* ៣ ជួរឈរដែលមានទំហំស្មើគ្នា */
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.gallery-item {
  background: #e2e8f0;
  padding: 24px;
  border-radius: 8px;
  text-align: center;
}
```

### ២. Responsive Grid ដោយមិនបាច់ប្រើ Media Queries (`auto-fit`)
បន្ទាត់តែមួយនេះបង្កើត Grid ដែលដាក់ជួរឈរទំហំ `250px` ឱ្យបានច្រើនបំផុតតាមអេក្រង់ ហើយចុះជួរដោយស្វ័យប្រវត្តិ៖

```css
.responsive-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}
```

### ៣. Media Queries សម្រាប់ទូរស័ព្ទ និងកុំព្យូទ័រ
**Media query** អនុវត្តកូដ CSS លុះត្រាតែទទឹងអេក្រង់ត្រូវតាមលក្ខខណ្ឌ (ឧ. `max-width: 768px`)៖

```css
/* លើកុំព្យូទ័រ៖ Sidebar (250px) + ខ្លឹមសារមេ */
.page-layout {
  display: grid;
  grid-template-columns: 250px 1fr;
  gap: 24px;
}

/* លើទូរស័ព្ទ៖ តម្រៀបជា ១ ជួរឈរពេលអេក្រង់តូចជាង ឬស្មើ 768px */
@media (max-width: 768px) {
  .page-layout {
    grid-template-columns: 1fr;
  }
}
```

---

## តារាងសង្ខេប៖ Grid និង Responsive

| មុខងារ | ទម្រង់សរសេរ | មុខងារ |
| :--- | :--- | :--- |
| `display: grid` | `display: grid;` | បើកដំណើរការ CSS Grid |
| ឯកតា `fr` | `1fr 2fr` | ចែកចន្លោះដែលនៅសល់តាមសមាមាត្រ |
| `repeat()` | `repeat(3, 1fr)` | សរសេរកាត់នៃ `1fr 1fr 1fr` |
| `minmax()` | `minmax(250px, 1fr)` | កំណត់ទំហំអប្បបរមា និងអតិបរមា |
| `grid-column` | `grid-column: span 2;` | ឱ្យធាតុមួយលាតសន្ធឹង ២ ជួរឈរ |
| `@media` | `@media (max-width: 600px)` | អនុវត្ត CSS សម្រាប់អេក្រង់តូច |

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** ត្រូវដាក់ `<meta name="viewport" content="width=device-width, initial-scale=1.0" />` ក្នុង `<head>` ជានិច្ច។ បើគ្មានវា Browser លើទូរស័ព្ទនឹងមិនអនុវត្ត `@media` របស់អ្នកទេ!

> **Tip:** ប្រើ **Flexbox** សម្រាប់ផ្នែកតូចៗ (Navbar, ប៊ូតុង) និង **CSS Grid** សម្រាប់រចនាសម្ព័ន្ធទំព័រទាំងមូល។ អ្នកអាចប្រើទាំងពីររួមគ្នាបាន!

> **Tip:** សាកល្បងអេក្រង់ទូរស័ព្ទក្នុង Browser DevTools ដោយចុច `Cmd+Shift+M` (Mac) ឬ `Ctrl+Shift+M` (Windows)។

---

## លំហាត់អនុវត្ត
បង្កើត Gallery រូបភាព/គម្រោងដែលអាចបត់បែនតាមអេក្រង់៖
១. បង្កើត `<div class="grid">` ដែលមាន `<div class="item">` ចំនួន ៦ នៅខាងក្នុង។
២. កំណត់ `.grid` មាន `display: grid`, `grid-template-columns: repeat(3, 1fr)`, និង `gap: 16px`។
៣. បន្ថែម `@media (max-width: 768px)` ដើម្បីប្តូរ `.grid` ទៅជា `repeat(2, 1fr)`។
៤. បន្ថែម `@media (max-width: 480px)` ដើម្បីប្តូរ `.grid` ទៅជា `1fr` (១ ជួរឈរ)។
៥. បង្រួមទំហំ Browser ដើម្បីពិនិត្យមើលការប្តូរពី ៣ → ២ → ១ ជួរឈរ!
