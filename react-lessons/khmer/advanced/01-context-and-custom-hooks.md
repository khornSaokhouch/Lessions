# កម្រិតខ្ពស់ ០១: Context API និង Custom Hooks

## 1. ការចែករំលែក State រួមដោយ Context
```jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext();

export function ThemeProvider({ children }) {
  const [dark, setDark] = useState(false);
  return (
    <ThemeContext.Provider value={{ dark, toggle: () => setDark(!dark) }}>
      {children}
    </ThemeContext.Provider>
  );
}

export const useTheme = () => useContext(ThemeContext);
```

## 2. Custom Hooks (`useLocalStorage`)
```jsx
import { useState, useEffect } from "react";

export function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const saved = localStorage.getItem(key);
    return saved ? JSON.parse(saved) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}
```

## លំហាត់អនុវត្ត
ប្រើ `useTheme()` ក្នុង `Navbar` component ដើម្បីប្តូររវាង Light និង Dark mode។
