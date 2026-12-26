# កម្រិតដំបូង ០១: តើ Node.js ជាអ្វី និងការដំឡើង

## 1. តើ Node.js ជាអ្វី?

ជាធម្មតា **JavaScript** ដំណើរការតែនៅក្នុង Browser ប៉ុណ្ណោះ។ **Node.js** អនុញ្ញាតឱ្យអ្នកដំណើរការ JavaScript **ផ្ទាល់នៅលើកុំព្យូទ័រ ឬ Server** ដើម្បីបង្កើត Backend APIs, កម្មវិធី CLI និង Script ស្វ័យប្រវត្តិកម្ម។

## 2. ពិនិត្យការដំឡើង

```bash
node -v
npm -v
```

## 3. កម្មវិធីដំបូងរបស់អ្នក (`index.js`)

```js
const name = "Developer";
console.log(`សួស្តី ${name}! សូមស្វាគមន៍មកកាន់ Node.js!`);
```
ដំណើរការ៖
```bash
node index.js
```

## 4. បង្កើត `package.json`

```bash
npm init -y
```
បន្ថែម `"type": "module"` ក្នុង `package.json` ដើម្បីប្រើ `import` / `export` ទំនើប។

## លំហាត់អនុវត្ត
បង្កើត `hello.js` ដែលបង្ហាញ `new Date().toLocaleString()` ហើយដំណើរការដោយ `node hello.js`។
