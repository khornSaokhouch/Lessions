# Advanced 03: Final Project — Weather App

## In Simple Words
Let's bring together **DOM manipulation, Events, `async/await`, `fetch`, and Error Handling** to build a real **Weather App**! The user types a city name, clicks "Search", and the app fetches live weather data from a public API and displays the temperature and conditions on the page.

---

## Step-by-Step Project Blueprint

### 1. HTML Structure (`index.html`)
Create a clean card with a form, input, button, and a result container:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Weather App</title>
  <link rel="stylesheet" href="style.css" />
  <script src="app.js" defer></script>
</head>
<body>
  <main class="weather-card">
    <h1>Weather Finder</h1>
    <form id="weatherForm">
      <input type="text" id="cityInput" placeholder="Enter city (e.g. Phnom Penh)" required />
      <button type="submit">Search</button>
    </form>
    <div id="result" class="result"></div>
  </main>
</body>
</html>
```

### 2. Fetching Live Weather (`app.js`)
We use the free **Open-Meteo Geocoding + Weather API** (no API key required!):
1. Convert the city name to latitude/longitude.
2. Fetch the current temperature and wind speed.
3. Update the DOM safely with `textContent` (or clear/create elements).

```js
const form = document.querySelector("#weatherForm");
const cityInput = document.querySelector("#cityInput");
const resultDiv = document.querySelector("#result");

async function getWeather(city) {
  resultDiv.textContent = "Loading...";

  try {
    // Step 1: Find city coordinates
    const geoRes = await fetch(
      `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(city)}&count=1`
    );
    if (!geoRes.ok) throw new Error("Could not reach location service.");
    const geoData = await geoRes.json();

    if (!geoData.results || geoData.results.length === 0) {
      throw new Error("City not found. Try another name.");
    }

    const { name, country, latitude, longitude } = geoData.results[0];

    // Step 2: Fetch current weather for those coordinates
    const weatherRes = await fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current_weather=true`
    );
    if (!weatherRes.ok) throw new Error("Could not fetch weather data.");
    const weatherData = await weatherRes.json();

    const { temperature, windspeed } = weatherData.current_weather;

    // Step 3: Display result
    resultDiv.textContent = `${name}, ${country}: ${temperature}°C (Wind: ${windspeed} km/h)`;
  } catch (err) {
    resultDiv.textContent = `Error: ${err.message}`;
  }
}

form.addEventListener("submit", (event) => {
  event.preventDefault();
  const city = cityInput.value.trim();
  if (city) getWeather(city);
});
```

---

## Project Checklist

- [ ] **Events**: Uses `form.addEventListener("submit", ...)` with `event.preventDefault()`.
- [ ] **Async/Await**: Uses `async` / `await` with `fetch()`.
- [ ] **Error Handling**: Checks `response.ok`, handles missing cities, and catches network errors in `try / catch`.
- [ ] **Security**: Uses `encodeURIComponent(city)` in the URL and `textContent` when rendering output.

---

## Common Mistakes & Tips

> **Tip:** Always use `encodeURIComponent(city)` when putting user input into a URL—cities with spaces like `"Phnom Penh"` or `"New York"` would break an unencoded URL.

> **Tip:** Always show a `"Loading..."` state before `await fetch(...)` so the user knows the app is working.

---

## Mini Exercise
Extend the Weather App with these features:
1. Add basic CSS styling in `style.css` using Flexbox to center `.weather-card` on the screen.
2. Disable the Search button (`button.disabled = true`) while loading, and re-enable it in a `finally { ... }` block.
3. Save the last searched city in `localStorage.setItem("lastCity", city)` and load it automatically when the page opens!
