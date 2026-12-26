# មេរៀនទី ១: តើ Node.js ជាអ្វី និងការដំឡើង

## 1. តើ Node.js ជាអ្វី? (ពន្យល់ឱ្យងាយយល់)

ជាធម្មតា **JavaScript** ដំណើរការតែនៅក្នុង Browser (Chrome, Safari) ប៉ុណ្ណោះ។
**Node.js** អនុញ្ញាតឱ្យអ្នកដំណើរការ JavaScript **ផ្ទាល់នៅលើកុំព្យូទ័រ ឬ Server**!

ជាមួយ Node.js អ្នកអាចបង្កើត៖
- Backend APIs (សម្រាប់ Next.js, កម្មវិធីទូរស័ព្ទ ។ល។)
- កម្មវិធី Terminal និង Script ស្វ័យប្រវត្តិកម្ម
- កម្មវិធី Real-time (Chat, ការជូនដំណឹង)

---

## 2. ពិនិត្យការដំឡើងរបស់អ្នក

បើក Terminal ហើយវាយ៖
```bash
node -v
npm -v
```
- `node` សម្រាប់ដំណើរការឯកសារ JavaScript របស់អ្នក។
- `npm` (Node Package Manager) សម្រាប់ដំឡើងកញ្ចប់កម្មវិធីជំនួយផ្សេងៗ។

---

## 3. កម្មវិធី Node.js ដំបូងរបស់អ្នក

1. បង្កើត Folder ហើយចូលទៅក្នុងវា៖
   ```bash
   mkdir my-node-app
   cd my-node-app
   ```
2. បង្កើតឯកសារឈ្មោះ `index.js`៖
   ```js
   const name = "Developer";
   console.log(`សួស្តី ${name}! សូមស្វាគមន៍មកកាន់ Node.js!`);
   ```
3. ដំណើរការវាក្នុង Terminal៖
   ```bash
   node index.js
   ```

---

## 4. បង្កើត `package.json`

រាល់គម្រោង Node.js មានឯកសារ `package.json` ដែលពិពណ៌នាពីគម្រោង និងបញ្ជីកញ្ចប់កម្មវិធីដែលបានដំឡើង៖
```bash
npm init -y
```
ដើម្បីប្រើ `import` / `export` ទំនើប សូមបើក `package.json` ហើយបន្ថែម៖
```json
"type": "module"
```

---

## លំហាត់អនុវត្ត (Mini Exercise)

1. បង្កើត `hello.js` ដែលបង្ហាញថ្ងៃខែ និងម៉ោងបច្ចុប្បន្នដោយប្រើ `new Date().toLocaleString()`។
2. ដំណើរការវាដោយ `node hello.js`។
