# កម្រិតខ្ពស់ ០១: Context និង Custom Hooks

## ពន្យល់ឱ្យងាយយល់
នៅពេលកម្មវិធីធំឡើង ការបញ្ជូន props កាត់តាម Components ៤ ឬ ៥ ជាន់ដើម្បីទៅដល់ប៊ូតុងតូចមួយនៅខាងក្រោមបំផុត ធ្វើឱ្យកូដរញ៉េរញ៉ៃ—គេហៅថា **Prop Drilling**។ **React Context** បង្កើតជា "ផ្លូវកាត់ទិន្នន័យរួម" ដើម្បីឱ្យ Component ណាក៏ដោយអាចអានទិន្នន័យ (ដូចជា Theme, ភាសា ឬព័ត៌មានអ្នកប្រើប្រាស់) ដោយផ្ទាល់។

ចំណែក **Custom Hooks** អនុញ្ញាតឱ្យអ្នកទាញយក logic ដែលមាន `useState` ឬ `useEffect` មកបង្កើតជា function ផ្ទាល់ខ្លួន (ផ្តើមដោយ `use...`) ដើម្បីប្រើឡើងវិញក្នុង Components ច្រើន។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ការបង្កើត និងប្រើប្រាស់ Context (`ThemeContext`)
មាន ៣ ជំហាន៖ **Create** (បង្កើត), **Provide** (ផ្តល់ឱ្យ) និង **Consume** (ទាញយកមកប្រើ)។

```jsx
import { createContext, useContext, useState } from "react";

// ១. បង្កើត Context
const ThemeContext = createContext();

// ២. បង្កើត Provider សម្រាប់ខ្ចប់កម្មវិធី
export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  function toggleTheme() {
    setTheme((prev) => (prev === "light" ? "dark" : "light"));
  }

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// ៣. បង្កើត Custom Hook ដើម្បីងាយស្រួលប្រើ និងពិនិត្យសុវត្ថិភាព
export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error("useTheme ត្រូវតែប្រើនៅក្នុង ThemeProvider");
  }
  return context;
}
```

```jsx
function ThemeButton() {
  const { theme, toggleTheme } = useTheme();
  return (
    <button onClick={toggleTheme}>
      ផ្ទៃបច្ចុប្បន្ន: {theme} (ចុចដើម្បីប្តូរ)
    </button>
  );
}
```

### ២. ការសរសេរ Custom Hook (`useLocalStorage`)
```jsx
import { useEffect, useState } from "react";

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const saved = localStorage.getItem(key);
    return saved !== null ? JSON.parse(saved) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// ការប្រើប្រាស់ក្នុង Component:
function UsernameInput() {
  const [name, setName] = useLocalStorage("username", "");
  return (
    <input
      value={name}
      onChange={(e) => setName(e.target.value)}
      placeholder="រក្សាទុកដោយស្វ័យប្រវត្តិ..."
    />
  );
}
```

---

## តារាងសង្ខេប Context និង Custom Hooks

| ឧបករណ៍ | តួនាទី | ច្បាប់សំខាន់ |
| :--- | :--- | :--- |
| `createContext()` | បង្កើត Context object រួម | គួរ export custom hook ដូចជា `useTheme()` |
| `<Context.Provider value={...}>` | ផ្តល់ទិន្នន័យទៅ Components ខាងក្រោម | ខ្ចប់នៅកម្រិតខ្ពស់ (ដូចជា `App`) |
| `useContext(Context)` | អានតម្លៃពី Provider ដែលជិតបំផុត | នឹង re-render ពេល `value` ផ្លាស់ប្តូរ |
| Custom Hook (`use...`) | ប្រើ stateful logic ឡើងវិញ | ឈ្មោះត្រូវតែផ្តើមដោយ `use` |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** កុំដាក់ទិន្នន័យ *គ្រប់យ៉ាង* ក្នុង Context តែមួយ! រាល់ Component ដែលប្រើ Context នោះនឹង re-render ពេល `value` ផ្លាស់ប្តូរ។ គួរបំបែកតាមមុខងារ (ដូចជា `AuthContext`, `ThemeContext`)។

> **គន្លឹះ:** ឈ្មោះ Custom Hook ត្រូវតែផ្តើមដោយ `use` (ឧ. `useAuth`, `useFetch`) ដើម្បីឱ្យ React ដឹង និងពិនិត្យច្បាប់ Hooks បាន។

> **គន្លឹះ:** Custom hooks ចែករំលែក **logic** មិនមែន **state** ទេ។ ការហៅ `useLocalStorage` ក្នុង Component ២ ផ្សេងគ្នា នឹងបង្កើត state ដាច់ដោយឡែកពីគ្នា។

---

## លំហាត់អនុវត្ត
បង្កើត `AuthContext` និង `useAuth` hook:
1. បង្កើត `AuthContext` ដែលមាន state `user` (ចាប់ផ្តើមពី `null`), function `login(username)` និង `logout()`។
2. ខ្ចប់ `App` របស់អ្នកនៅក្នុង `<AuthProvider>`។
3. បង្កើត `Navbar` ដែលហៅ `useAuth()` ដើម្បីបង្ហាញ `"សូមស្វាគមន៍, <name>"` និងប៊ូតុង Logout ពេលបាន login ឬ `"សូមចូលគណនី"` ពេលមិនទាន់ login។
4. បង្កើត `LoginPanel` ដែលមាន input និងប៊ូតុងសម្រាប់ហៅ `login(name)`។
