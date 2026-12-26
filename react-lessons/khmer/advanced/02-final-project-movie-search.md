# កម្រិតខ្ពស់ ០២: គម្រោងបញ្ចប់ — កម្មវិធីស្វែងរកភាពយន្ត (Movie Search)

## ពន្យល់ឱ្យងាយយល់
នៅក្នុងគម្រោងបញ្ចប់នេះ អ្នកនឹងផ្គុំចំណេះដឹងទាំងអស់ដែលបានរៀន—**Components, Props, Lists, Conditional Rendering, State, `useEffect`, Controlled Forms និង Custom Hooks**—បង្កើតជាកម្មវិធីស្វែងរកភាពយន្តពិតប្រាកដមួយ។

អ្នកប្រើប្រាស់អាចវាយឈ្មោះភាពយន្ត កម្មវិធីនឹងរង់ចាំបន្តិចក្រោយឈប់វាយ (Debouncing) ដើម្បីកុំឱ្យហៅ API ញឹកញាប់ពេក បង្ហាញស្ថានភាព Loading/Error និងបង្ហាញកាតភាពយន្តជាក្រឡា (Grid)។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. បង្កើត `useDebounce` Custom Hook (`src/hooks/useDebounce.js`)
Debouncing ពន្យារពេលការធ្វើបច្ចុប្បន្នភាពតម្លៃ រហូតដល់អ្នកប្រើប្រាស់ឈប់វាយអក្សរមួយភ្លែត (ឧ. 400ms)។

```jsx
import { useEffect, useState } from "react";

export function useDebounce(value, delay = 400) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    // បោះបង់ timer ចាស់ បើអ្នកប្រើប្រាស់វាយអក្សរថ្មីមុនពេល 400ms
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}
```

### ២. បង្កើត Component `MovieCard` (`src/components/MovieCard.jsx`)
```jsx
export function MovieCard({ movie }) {
  return (
    <div style={{ border: "1px solid #ddd", borderRadius: "10px", padding: "12px" }}>
      <img
        src={movie.Poster !== "N/A" ? movie.Poster : "https://via.placeholder.com/150"}
        alt={movie.Title}
        style={{ width: "100%", height: "240px", objectFit: "cover", borderRadius: "6px" }}
      />
      <h3>{movie.Title}</h3>
      <p>ឆ្នាំ: {movie.Year}</p>
    </div>
  );
}
```

### ៣. ផ្គុំនៅក្នុង `App.jsx`
(ប្រើ TVMaze API ដែលមិនចាំបាច់មាន API Key សម្រាប់សាកល្បងភ្លាមៗ)

```jsx
import { useEffect, useState } from "react";
import { useDebounce } from "./hooks/useDebounce";
import { MovieCard } from "./components/MovieCard";

function App() {
  const [query, setQuery] = useState("batman");
  const debouncedQuery = useDebounce(query, 400);

  const [movies, setMovies] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  useEffect(() => {
    if (!debouncedQuery.trim()) {
      setMovies([]);
      return;
    }

    const controller = new AbortController();

    async function searchMovies() {
      setLoading(true);
      setError("");
      try {
        const res = await fetch(
          `https://api.tvmaze.com/search/shows?q=${encodeURIComponent(debouncedQuery)}`,
          { signal: controller.signal }
        );
        if (!res.ok) throw new Error("មិនអាចទាញទិន្នន័យបានទេ");
        const data = await res.json();
        const formatted = data.map((item) => ({
          imdbID: item.show.id,
          Title: item.show.name,
          Year: item.show.premiered?.slice(0, 4) || "N/A",
          Poster: item.show.image?.medium || "N/A",
        }));
        setMovies(formatted);
      } catch (err) {
        if (err.name !== "AbortError") setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    searchMovies();
    return () => controller.abort();
  }, [debouncedQuery]);

  return (
    <div style={{ maxWidth: "900px", margin: "0 auto", padding: "20px" }}>
      <h1>ស្វែងរកភាពយន្ត និងកម្មវិធីទូរទស្សន៍</h1>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="វាយឈ្មោះភាពយន្ត..."
        style={{ width: "100%", padding: "10px", fontSize: "16px", marginBottom: "20px" }}
      />

      {loading && <p>កំពុងស្វែងរក...</p>}
      {error && <p style={{ color: "red" }}>{error}</p>}
      {!loading && !error && movies.length === 0 && <p>រកមិនឃើញលទ្ធផលទេ។</p>}

      <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(180px, 1fr))", gap: "16px" }}>
        {movies.map((movie) => (
          <MovieCard key={movie.imdbID} movie={movie} />
        ))}
      </div>
    </div>
  );
}

export default App;
```

---

## តារាងសង្ខេបរចនាសម្ព័ន្ធគម្រោង

| ផ្នែក | តួនាទី | មេរៀនដែលបានអនុវត្ត |
| :--- | :--- | :--- |
| `useDebounce` | រង់ចាំ 400ms ក្រោយឈប់វាយ | Custom Hooks, `useEffect` cleanup |
| `AbortController` | បោះបង់សំណើ API ចាស់ | ការពារ Race Conditions |
| `MovieCard` | បង្ហាញរូបភាព ចំណងជើង និងឆ្នាំ | Props, Fallback UI |
| `App` | ភ្ជាប់ input ទៅ API និងបង្ហាញ Grid | Controlled input, `.map()`, Conditional rendering |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** ត្រូវប្រើ `encodeURIComponent(query)` ជានិច្ចពេលដាក់អក្សរស្វែងរកចូលក្នុង URL ដើម្បីកុំឱ្យដកឃ្លា ឬសញ្ញាពិសេស (`&`, `?`) ធ្វើឱ្យខូច URL។

> **គន្លឹះ:** ការប្រើ `AbortController` ក្នុង `useEffect` cleanup ជួយការពារកុំឱ្យលទ្ធផល API ចាស់ដែលមកដល់យឺត ជាន់លើលទ្ធផលថ្មី។

---

## លំហាត់អនុវត្ត
ពង្រីកកម្មវិធី Movie Search App ដោយបន្ថែមមុខងារ ២ ទៀត៖
1. បន្ថែមបញ្ជី **Favorites (ចូលចិត្ត)** រក្សាទុកក្នុង `localStorage` ដោយប្រើ `useLocalStorage` hook និងដាក់ប៊ូតុង "រក្សាទុក" លើ `MovieCard`។
2. បន្ថែមប៊ូតុងប្តូរទិដ្ឋភាព (`ទាំងអស់` ទល់នឹង `ចូលចិត្តប៉ុណ្ណោះ`) ដោយប្រើ Conditional Rendering។
