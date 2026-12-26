# កម្រិតខ្ពស់ ០៣: ល្បឿន (`useMemo`, `useCallback`) និង `useReducer`

## ពន្យល់ឱ្យងាយយល់
នៅពេល State របស់ Component កាន់តែស្មុគស្មាញ (ឧ. កន្ត្រកទំនិញដែលមានការបន្ថែម លុប កែចំនួន និងសម្អាត) `useReducer` ជួយរៀបចំការកែ State ទាំងអស់ឱ្យទៅជា function តែមួយដែលមានរបៀបរៀបរយ។

ចំណែក `useMemo` និង `useCallback` គឺជា **Hooks សម្រាប់បង្កើនល្បឿន**។ សូមគិតថាវាដូចជា Cache អញ្ចឹង៖ `useMemo` ចងចាំ *លទ្ធផល* នៃការគណនាដែលធ្ងន់ ហើយ `useCallback` ចងចាំ *function* ដើម្បីកុំឱ្យ Component កូន re-render ដោយមិនចាំបាច់។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ការគ្រប់គ្រង State ស្មុគស្មាញជាមួយ `useReducer`
```jsx
import { useReducer } from "react";

const initialState = { count: 0, step: 1 };

function counterReducer(state, action) {
  switch (action.type) {
    case "INCREMENT":
      return { ...state, count: state.count + state.step };
    case "DECREMENT":
      return { ...state, count: state.count - state.step };
    case "SET_STEP":
      return { ...state, step: action.payload };
    case "RESET":
      return initialState;
    default:
      return state;
  }
}

function StepCounter() {
  const [state, dispatch] = useReducer(counterReducer, initialState);

  return (
    <div>
      <h2>ចំនួន: {state.count}</h2>
      <button onClick={() => dispatch({ type: "DECREMENT" })}>-</button>
      <button onClick={() => dispatch({ type: "INCREMENT" })}>+</button>
      <button onClick={() => dispatch({ type: "RESET" })}>សូន្យ</button>
      <input
        type="number"
        value={state.step}
        onChange={(e) => dispatch({ type: "SET_STEP", payload: Number(e.target.value) })}
      />
    </div>
  );
}
```

### ២. ការរក្សាទុកលទ្ធផលគណនាជាមួយ `useMemo`
```jsx
import { useMemo, useState } from "react";

function ProductFilter({ products }) {
  const [search, setSearch] = useState("");
  const [darkMode, setDarkMode] = useState(false);

  // គណនាឡើងវិញតែពេល `products` ឬ `search` ប្តូរប៉ុណ្ណោះ (មិនគណនាពេលប្តូរ darkMode ទេ)
  const filteredProducts = useMemo(() => {
    return products.filter((p) =>
      p.name.toLowerCase().includes(search.toLowerCase())
    );
  }, [products, search]);

  return (
    <div className={darkMode ? "dark" : "light"}>
      <input value={search} onChange={(e) => setSearch(e.target.value)} />
      <button onClick={() => setDarkMode((d) => !d)}>ប្តូរផ្ទៃ</button>
      <p>បង្ហាញ {filteredProducts.length} មុខ</p>
    </div>
  );
}
```

### ៣. ការរក្សា Function ជាមួយ `useCallback` និង `React.memo`
```jsx
import { memo, useCallback, useState } from "react";

const ExpensiveButton = memo(function ExpensiveButton({ onAdd }) {
  console.log("Button rendered");
  return <button onClick={onAdd}>បន្ថែមទំនិញ</button>;
});

function Cart() {
  const [items, setItems] = useState(0);
  const [note, setNote] = useState("");

  // រក្សា function ដដែលកុំឱ្យ ExpensiveButton render ឡើងវិញពេលវាយ note
  const handleAdd = useCallback(() => {
    setItems((prev) => prev + 1);
  }, []);

  return (
    <div>
      <input value={note} onChange={(e) => setNote(e.target.value)} placeholder="កំណត់ចំណាំ" />
      <p>ទំនិញ: {items}</p>
      <ExpensiveButton onAdd={handleAdd} />
    </div>
  );
}
```

---

## តារាងសង្ខេប Hooks បង្កើនល្បឿន និង Reducer

| Hook | អ្វីដែលវាធ្វើ | ពេលណាគួរប្រើ |
| :--- | :--- | :--- |
| `useReducer` | ប្រមូលផ្តុំការកែ State ក្នុង reducer តែមួយ | ពេលមាន State ពាក់ព័ន្ធគ្នាច្រើន |
| `useMemo` | ចងចាំតម្លៃដែលបានគណនា | ការ filter/sort លើទិន្នន័យធំៗ |
| `useCallback` | ចងចាំ function reference | បញ្ជូន callback ទៅ `React.memo` child |
| `React.memo` | រំលងការ render កូនបើ props មិនប្តូរ | Component កូនធំៗដែលទទួល props ដដែល |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** កុំប្រើ `useMemo` ឬ `useCallback` លើគ្រប់យ៉ាងដោយមិនចាំបាច់! ការចងចាំក៏ត្រូវការអង្គចងចាំដែរ។ ប្រើវាតែពេលមានការគណនាធ្ងន់ ឬពេលប្រើជាមួយ `React.memo`។

> **គន្លឹះ:** Function `reducer` ត្រូវតែជា **pure function**—ហាមកែ `state` ដោយផ្ទាល់ (`state.count++`) ឬហៅ API នៅក្នុងវា។ ត្រូវ return object ថ្មីជានិច្ច។

---

## លំហាត់អនុវត្ត
បង្កើត `ShoppingCart` ដោយប្រើ `useReducer` និង `useMemo`:
1. បង្កើត `cartReducer` ដែលគ្រប់គ្រង `"ADD_ITEM"`, `"REMOVE_ITEM"`, និង `"CLEAR_CART"`។
2. ប្រើ `useMemo` ដើម្បីគណនា `totalPrice` (តម្លៃសរុប) ពី Array `cart`។
3. បង្ហាញបញ្ជីទំនិញ ប៊ូតុង "លុប" សម្រាប់ទំនិញនីមួយៗ និង `totalPrice`។
