# កម្រិតមធ្យម ០១: State និង Events

## ពន្យល់ឱ្យងាយយល់
**Props** គឺជាទិន្នន័យដែលបញ្ជូនមកពីខាងក្រៅ ហើយមិនអាចកែប្រែក្នុង Component កូនបានទេ។ ចំណែក **State** គឺជា "ការចងចាំផ្ទាល់ខ្លួន" របស់ Component។ រាល់ពេល State ផ្លាស់ប្តូរ (ឧ. អ្នកប្រើប្រាស់ចុចប៊ូតុង វាយអក្សរ ឬបិទ/បើក Dark Mode) នោះ React នឹងគូរ (re-render) អេក្រង់ឡើងវិញដោយស្វ័យប្រវត្តិ។

**Events** គឺជាវិធីដែល React ចាប់យកសកម្មភាពរបស់អ្នកប្រើប្រាស់ ដូចជា `onClick`, `onChange`, ឬ `onSubmit`។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. កម្មវិធីរាប់លេខ (Counter) ជាមួយ `useState` និង `onClick`
`useState(initialValue)` ត្រឡប់ Array ដែលមានធាតុ ២ គឺ៖ តម្លៃបច្ចុប្បន្ន និង function សម្រាប់កែតម្លៃនោះ។

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function handleIncrement() {
    // ប្រើ (prev => prev + 1) ពេលតម្លៃថ្មីពឹងផ្អែកលើតម្លៃចាស់
    setCount((prev) => prev + 1);
  }

  return (
    <div>
      <h2>ចំនួន: {count}</h2>
      {/* បញ្ជូនឈ្មោះ function កុំដាក់ () តាមក្រោយ */}
      <button onClick={handleIncrement}>+1</button>
      <button onClick={() => setCount(0)}>សូន្យ (Reset)</button>
    </div>
  );
}
```

### ២. ការកែប្រែ Array State ដោយមិនប៉ះពាល់ទិន្នន័យដើម (Immutably)
កុំកែ Array ឬ Object ក្នុង State ដោយផ្ទាល់ (ដូចជា `items.push()`)។ ត្រូវបង្កើត Array ថ្មីជានិច្ចដោយប្រើ spread operator (`...`) ឬ `.filter()`។

```jsx
import { useState } from "react";

function TodoApp() {
  const [todos, setTodos] = useState(["រៀន useState", "ធ្វើលំហាត់"]);
  const [input, setInput] = useState("");

  function addTodo() {
    if (!input.trim()) return;
    setTodos((prev) => [...prev, input.trim()]);
    setInput("");
  }

  function removeTodo(indexToRemove) {
    setTodos((prev) => prev.filter((_, index) => index !== indexToRemove));
  }

  return (
    <div>
      <input
        value={input}
        onChange={(e) => setInput(e.target.value)}
        placeholder="កិច្ចការថ្មី..."
      />
      <button onClick={addTodo}>បន្ថែម</button>
      <ul>
        {todos.map((todo, i) => (
          <li key={i}>
            {todo} <button onClick={() => removeTodo(i)}>លុប</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### ៣. ការបិទ/បើក (Toggle) Boolean State
```jsx
import { useState } from "react";

function Spoiler({ text }) {
  const [isVisible, setIsVisible] = useState(false);

  return (
    <div>
      <button onClick={() => setIsVisible((prev) => !prev)}>
        {isVisible ? "លាក់" : "បង្ហាញ"} ចម្លើយ
      </button>
      {isVisible && <p>{text}</p>}
    </div>
  );
}
```

---

## តារាងសង្ខេប State និង Events

| គោលគំនិត | ឧទាហរណ៍ | ច្បាប់សំខាន់ |
| :--- | :--- | :--- |
| បង្កើត State | `const [val, setVal] = useState(0);` | ហៅ `useState` នៅខាងលើបង្អស់នៃ Component |
| កែពីតម្លៃចាស់ | `setVal((prev) => prev + 1)` | សុវត្ថិភាពបំផុតពេលបូក/ដកលើតម្លៃចាស់ |
| បន្ថែមក្នុង Array | `setList([...list, newItem])` | ហាមប្រើ `.push()` ឬ `.splice()` លើ State |
| កែ Object | `setUser({ ...user, name: "Bo" })` | ចម្លងតម្លៃចាស់ដោយ `...` រួចសរសេរជាន់ |
| Event ចុច | `onClick={handleClick}` | បញ្ជូន function មិនមែន `handleClick()` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** ការសរសេរ `onClick={handleClick()}` (មានវង់ក្រចក) នឹងធ្វើឱ្យ function ដំណើរការភ្លាមៗពេល render មិនមែនពេលចុចទេ! ត្រូវសរសេរ `onClick={handleClick}` ឬ `onClick={() => handleClick(id)}`។

> **គន្លឹះ:** ការកែ State មានលក្ខណៈ asynchronous។ បើអ្នក `console.log(count)` ភ្លាមៗបន្ទាប់ពី `setCount(count + 1)` អ្នកនឹងនៅតែឃើញតម្លៃចាស់ដដែល រហូតដល់ការ render បន្ទាប់។

---

## លំហាត់អនុវត្ត
បង្កើត `LikeButton` និង `CommentBox`:
1. បង្កើត state `likes` (ចាប់ផ្តើមពី `0`) និង `isLiked` (ចាប់ផ្តើមពី `false`)។
2. ពេលចុចប៊ូតុង សូមប្តូរ `isLiked` (true/false) ហើយបូក `1` ឬដក `1` ពី `likes`។
3. បន្ថែមប្រអប់បញ្ចូលអក្សរ និងប៊ូតុង "Post" ដើម្បីបន្ថែមមតិយោបល់ចូលក្នុង Array `comments` រួចសម្អាតប្រអប់អក្សរ។
