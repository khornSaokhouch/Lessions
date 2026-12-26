# Advanced 02: Final Project — Movie Search App

## In Simple Words
In this final project, you will combine everything you've learned—**Components, Props, Lists, Conditional Rendering, State, `useEffect`, Controlled Forms, and Custom Hooks**—into a real, interactive **Movie Search App**.

Users will be able to type a movie title, wait briefly while typing (debouncing) so we don't spam the API on every keystroke, see loading and error states, and browse movie cards cleanly.

---

## Step-by-Step Implementation

### 1. Create a `useDebounce` Custom Hook (`src/hooks/useDebounce.js`)
Debouncing delays updating a value until the user stops typing for a short time (e.g., 400ms).

```jsx
import { useEffect, useState } from "react";

export function useDebounce(value, delay = 400) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    // Cancel the previous timer if value changes before delay finishes
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}
```

### 2. Build the `MovieCard` Component (`src/components/MovieCard.jsx`)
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
      <p>Year: {movie.Year}</p>
    </div>
  );
}
```

### 3. Assemble the Main `App.jsx`
(Replace `YOUR_API_KEY` with a free key from `omdbapi.com`, or use any movie/TV API like TVMaze `https://api.tvmaze.com/search/shows?q=${query}` which needs no key!)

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
        // Using TVMaze public API (no API key required)
        const res = await fetch(
          `https://api.tvmaze.com/search/shows?q=${encodeURIComponent(debouncedQuery)}`,
          { signal: controller.signal }
        );
        if (!res.ok) throw new Error("Failed to fetch shows");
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
      <h1>Movie & Show Search</h1>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search for a movie or show..."
        style={{ width: "100%", padding: "10px", fontSize: "16px", marginBottom: "20px" }}
      />

      {loading && <p>Searching...</p>}
      {error && <p style={{ color: "red" }}>{error}</p>}
      {!loading && !error && movies.length === 0 && <p>No results found.</p>}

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

## Quick Reference: Project Architecture

| Piece | Role | Concepts Practiced |
| :--- | :--- | :--- |
| `useDebounce` | Waits 400ms after typing stops | Custom Hooks, `useEffect` cleanup |
| `AbortController` | Cancels outdated API requests | Preventing race conditions |
| `MovieCard` | Displays poster, title, year | Props, fallback UI |
| `App` | Connects search input to API & grid | Controlled input, `.map()`, conditional rendering |

---

## Common Mistakes & Tips

> **Tip:** Always use `encodeURIComponent(query)` when putting user input into a URL so spaces and special characters (like `&` or `?`) don't break the request.

> **Tip:** Using `AbortController` in `useEffect` cleanup prevents an older, slower network request from overwriting newer search results.

---

## Mini Exercise
Extend the Movie Search App with two features:
1. Add a **Favorites** list stored in `localStorage` (using a `useLocalStorage` hook) so users can click a "Save" button on any `MovieCard`.
2. Add a filter toggle (`All Results` vs `Favorites Only`) to switch views using conditional rendering.
