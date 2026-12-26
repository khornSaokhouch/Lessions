# កម្រិតខ្ពស់ ០២: គម្រោងចុងក្រោយ — កម្មវិធីស្វែងរកភាពយន្ត

បូកបញ្ចូល `useState`, `useEffect`, input និង API fetch ទៅជា **Movie Search App**!

```jsx
import { useState } from "react";

export default function MovieSearch() {
  const [query, setQuery] = useState("");
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);

  const searchMovies = async (e) => {
    e.preventDefault();
    if (!query.trim()) return;
    setLoading(true);
    const res = await fetch(`https://api.tvmaze.com/search/shows?q=${encodeURIComponent(query)}`);
    const data = await res.json();
    setResults(data);
    setLoading(false);
  };

  return (
    <div style={{ maxWidth: 600, margin: "40px auto", fontFamily: "sans-serif" }}>
      <h1>ស្វែងរកភាពយន្ត និងកម្មវិធីទូរទស្សន៍</h1>
      <form onSubmit={searchMovies} style={{ display: "flex", gap: 8 }}>
        <input
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          placeholder="ស្វែងរកឈ្មោះរឿង (ឧ. Batman)..."
          style={{ flex: 1, padding: 8 }}
        />
        <button type="submit">ស្វែងរក</button>
      </form>

      {loading && <p>កំពុងស្វែងរក...</p>}

      <div style={{ marginTop: 20, display: "grid", gap: 12 }}>
        {results.map(({ show }) => (
          <div key={show.id} style={{ border: "1px solid #ddd", padding: 12, borderRadius: 8 }}>
            <h3>{show.name}</h3>
            <p>{show.genres?.join(", ") || "មិនមានប្រភេទ"}</p>
          </div>
        ))}
      </div>
    </div>
  );
}
```
