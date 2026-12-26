# កម្រិតដំបូង ០១: Components និង JSX

## 1. តើ React ជាអ្វី?
**React** គឺជា JavaScript library សម្រាប់សាងសង់ UI ដោយបំបែកជាផ្នែកតូចៗដែលប្រើឡើងវិញបាន ហៅថា **Components**។

## 2. បង្កើត React App ជាមួយ Vite
```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

## 3. Component ដំបូង (`src/App.jsx`)
```jsx
function Greeting() {
  const name = "Alex";
  return (
    <div>
      <h1>សួស្តី {name}!</h1>
      <p>សូមស្វាគមន៍មកកាន់ React។</p>
    </div>
  );
}

export default Greeting;
```
- **JSX** មើលទៅដូច HTML នៅក្នុង JavaScript។
- ប្រើ `{}` ដើម្បីដាក់អថេរ JavaScript ក្នុង JSX។
- ប្រើ `className` ជំនួសឱ្យ `class`។

## លំហាត់អនុវត្ត
បង្កើត `ProfileCard` component ដែលបង្ហាញឈ្មោះ តួនាទី និងចំណង់ចំណូលចិត្តរបស់អ្នក។
