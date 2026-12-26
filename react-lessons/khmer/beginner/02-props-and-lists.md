# កម្រិតដំបូង ០២: Props និង Lists

## ពន្យល់ឱ្យងាយយល់
បើ Components គឺជាដុំ LEGO នោះ **Props** (មកពីពាក្យ *properties*) គឺជាការកំណត់ឬទិន្នន័យដែលអ្នកបញ្ជូនចូលទៅក្នុងដុំ LEGO នីមួយៗ—ដូចជាការបញ្ជូន arguments ចូលទៅក្នុង function ដែរ។ ជំនួសឱ្យការសរសេរឈ្មោះ `"សុខា"` ជាប់នៅក្នុង `UserCard` អ្នកអាចបញ្ជូន `name="សុខា"` ពី Component មេ ដើម្បីឱ្យកាតតែមួយអាចបង្ហាញអ្នកប្រើប្រាស់ផ្សេងៗគ្នាបាន។

នៅពេលអ្នកមានទិន្នន័យជា Array (ឧ. ទំនិញ ១០ មុខ) អ្នកមិនបាច់ copy-paste `<ProductCard />` ១០ ដងទេ។ អ្នកអាចប្រើ `.map()` របស់ JavaScript ដើម្បីបម្លែង Array ទៅជា **List** នៃ JSX elements។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ការបញ្ជូន និងការអាន Props
```jsx
// ទាញយក { name, role } ផ្ទាល់ពី props object
function UserCard({ name, role = "សិស្ស" }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      {/* បើមិនមានការបញ្ជូន role មកទេ វានឹងប្រើតម្លៃដើម "សិស្ស" */}
      <p>តួនាទី: {role}</p>
    </div>
  );
}

function App() {
  return (
    <div>
      <UserCard name="សុភា" role="អ្នកអភិវឌ្ឍន៍ Frontend" />
      <UserCard name="តារា" />
    </div>
  );
}

export default App;
```

### ២. ការបង្ហាញ List ជាមួយ `.map()` និង `key`
រាល់ element ដែលបង្កើតក្នុង `.map()` ត្រូវតែមាន `key` ដែលមានតម្លៃខុសៗគ្នា ដើម្បីឱ្យ React តាមដានបានថា element ណាត្រូវបានបន្ថែម លុប ឬផ្លាស់ប្តូរ។

```jsx
function TaskList() {
  const tasks = [
    { id: 1, title: "រៀន JSX" },
    { id: 2, title: "អនុវត្ត Props" },
    { id: 3, title: "បង្កើតកម្មវិធី Todo" },
  ];

  return (
    <ul>
      {tasks.map((task) => (
        // ប្រើ ID ដែលមិនស្ទួនសម្រាប់ key
        <li key={task.id}>{task.title}</li>
      ))}
    </ul>
  );
}

export default TaskList;
```

### ៣. ការប្រើប្រាស់ `children` Prop
អ្វីគ្រប់យ៉ាងដែលដាក់នៅ *ចន្លោះ* tag បើក និង tag បិទរបស់ Component នឹងត្រូវបានបញ្ជូនមកជា prop ឈ្មោះ `children` ដោយស្វ័យប្រវត្តិ។

```jsx
function AlertBox({ children }) {
  return <div className="alert-box">{children}</div>;
}

function App() {
  return (
    <AlertBox>
      <h4>សេចក្តីជូនដំណឹង!</h4>
      <p>អ្នកមានសារថ្មីចំនួន ៣ មិនទាន់អាន។</p>
    </AlertBox>
  );
}
```

---

## តារាងសង្ខេប Props និង Lists

| គោលគំនិត | ទម្រង់កូដ | គោលបំណង |
| :--- | :--- | :--- |
| បញ្ជូនអក្សរ | `<Card title="សួស្តី" />` | បញ្ជូនទិន្នន័យអក្សរទៅ Component កូន |
| បញ្ជូនតម្លៃ JS | `<Card count={5} active={true} />` | បញ្ជូនលេខ, boolean, object ឬ function |
| អាន Props | `function Card({ title, count })` | Destructure props ក្នុង Component កូន |
| តម្លៃដើម (Default) | `function Card({ role = "ភ្ញៀវ" })` | តម្លៃជំនួសពេលមិនបានបញ្ជូន prop |
| បង្ហាញ List | `items.map((item) => <Item key={item.id} />)` | បម្លែង Array ទៅជា JSX |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** កុំព្យាយាមកែប្រែតម្លៃ prop នៅក្នុង Component កូន (ឧ. `props.name = "ថ្មី"`) ព្រោះ Props គឺ **សម្រាប់អានប៉ុណ្ណោះ (read-only)**។ បើទិន្នន័យត្រូវផ្លាស់ប្តូរ សូមប្រើ `useState` ជំនួសវិញ។

> **គន្លឹះ:** ត្រូវដាក់ `key` នៅលើ element ខាងក្រៅបំផុតដែល return ចេញពី `.map()` ជានិច្ច។ បើភ្លេចដាក់ `key` នោះ React នឹងបង្ហាញការព្រមាននៅក្នុង Console។

> **គន្លឹះ:** ប្រយ័ត្នរវាងវង់ក្រចក `=> (...)` និងសញ្ញា `{ ... }` នៅក្នុង `.map()`។ បើអ្នកប្រើ `{}` ដោយភ្លេចសរសេរ `return` នោះវានឹងមិនបង្ហាញអ្វីឡើយ!

---

## លំហាត់អនុវត្ត
បង្កើតកម្មវិធី `ProductList`:
1. បង្កើត Array ឈ្មោះ `products` ដែលមានទំនិញ ៣ មុខ (មាន `id`, `name`, និង `price`)។
2. បង្កើត Component ឈ្មោះ `ProductCard` ដែលទទួល `name` និង `price` ជា props រួចបង្ហាញវា។
3. នៅក្នុង `App` សូមប្រើ `products.map()` ដើម្បីបង្ហាញ `<ProductCard />` សម្រាប់ទំនិញនីមួយៗ ដោយដាក់ `key={product.id}`។
4. បន្ថែម: បង្កើត Component ឈ្មោះ `Container` ដែលប្រើ `children` prop ដើម្បីខ្ចប់បញ្ជីទំនិញរបស់អ្នក។
