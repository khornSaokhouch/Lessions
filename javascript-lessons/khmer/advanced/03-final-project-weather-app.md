# កម្រិតខ្ពស់ ០៣: គម្រោងបញ្ចប់ — កម្មវិធីអាកាសធាតុ (Weather App)

## ពន្យល់ឱ្យងាយយល់
សូមរួមបញ្ចូល **DOM manipulation, Events, `async/await`, `fetch`, និង Error Handling** ដើម្បីបង្កើត **កម្មវិធីអាកាសធាតុ (Weather App)** ពិតប្រាកដ! អ្នកប្រើវាយឈ្មោះទីក្រុង ចុច "ស្វែងរក" នោះកម្មវិធីនឹងទាញទិន្នន័យអាកាសធាតុផ្ទាល់ពី API ហើយបង្ហាញសីតុណ្ហភាពលើទំព័រ។

---

## គម្រោងជាជំហានៗ

### ១. រចនាសម្ព័ន្ធ HTML (`index.html`)
បង្កើតកាតស្អាតដែលមាន Form, Input, ប៊ូតុង និងប្រអប់បង្ហាញលទ្ធផល៖

```html
<!DOCTYPE html>
<html lang="km">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>កម្មវិធីអាកាសធាតុ</title>
  <link rel="stylesheet" href="style.css" />
  <script src="app.js" defer></script>
</head>
<body>
  <main class="weather-card">
    <h1>ស្វែងរកអាកាសធាតុ</h1>
    <form id="weatherForm">
      <input type="text" id="cityInput" placeholder="បញ្ចូលឈ្មោះទីក្រុង (ឧ. Phnom Penh)" required />
      <button type="submit">ស្វែងរក</button>
    </form>
    <div id="result" class="result"></div>
  </main>
</body>
</html>
```

### ២. ការទាញយកអាកាសធាតុផ្ទាល់ (`app.js`)
យើងប្រើ **Open-Meteo Geocoding + Weather API** ដោយឥតគិតថ្លៃ (មិនបាច់មាន API key ទេ!)៖
១. បម្លែងឈ្មោះទីក្រុងទៅជា Latitude/Longitude។
២. ទាញយកសីតុណ្ហភាព និងល្បឿនខ្យល់បច្ចុប្បន្ន។
៣. បង្ហាញលើ DOM ដោយសុវត្ថិភាពជាមួយ `textContent`។

```js
const form = document.querySelector("#weatherForm");
const cityInput = document.querySelector("#cityInput");
const resultDiv = document.querySelector("#result");

async function getWeather(city) {
  resultDiv.textContent = "កំពុងផ្ទុក...";

  try {
    // ជំហានទី ១៖ ស្វែងរកកូអរដោនេទីក្រុង
    const geoRes = await fetch(
      `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(city)}&count=1`
    );
    if (!geoRes.ok) throw new Error("មិនអាចភ្ជាប់សេវាកម្មទីតាំងបានទេ។");
    const geoData = await geoRes.json();

    if (!geoData.results || geoData.results.length === 0) {
      throw new Error("រកមិនឃើញទីក្រុងនេះទេ។ សូមសាកឈ្មោះផ្សេង។");
    }

    const { name, country, latitude, longitude } = geoData.results[0];

    // ជំហានទី ២៖ ទាញទិន្នន័យអាកាសធាតុតាមកូអរដោនេ
    const weatherRes = await fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current_weather=true`
    );
    if (!weatherRes.ok) throw new Error("មិនអាចទាញទិន្នន័យអាកាសធាតុបានទេ។");
    const weatherData = await weatherRes.json();

    const { temperature, windspeed } = weatherData.current_weather;

    // ជំហានទី ៣៖ បង្ហាញលទ្ធផល
    resultDiv.textContent = `${name}, ${country}: ${temperature}°C (ខ្យល់៖ ${windspeed} km/h)`;
  } catch (err) {
    resultDiv.textContent = `កំហុស៖ ${err.message}`;
  }
}

form.addEventListener("submit", (event) => {
  event.preventDefault();
  const city = cityInput.value.trim();
  if (city) getWeather(city);
});
```

---

## បញ្ជីត្រួតពិនិត្យគម្រោង

- [ ] **Events**: ប្រើ `form.addEventListener("submit", ...)` ជាមួយ `event.preventDefault()`។
- [ ] **Async/Await**: ប្រើ `async` / `await` ជាមួយ `fetch()`។
- [ ] **Error Handling**: ពិនិត្យ `response.ok`, ដោះស្រាយករណីរកមិនឃើញទីក្រុង, និងចាប់ Error ក្នុង `try / catch`។
- [ ] **Security**: ប្រើ `encodeURIComponent(city)` ក្នុង URL និង `textContent` ពេលបង្ហាញលទ្ធផល។

---

## កំហុសញឹកញាប់ និងគន្លឹះ

> **Tip:** ត្រូវប្រើ `encodeURIComponent(city)` ជានិច្ចពេលដាក់អក្សរពីអ្នកប្រើចូលក្នុង URL—ទីក្រុងដែលមានដកឃ្លាដូចជា `"Phnom Penh"` នឹងខូច URL បើមិន Encode!

> **Tip:** ត្រូវបង្ហាញស្ថានភាព `"កំពុងផ្ទុក..."` មុន `await fetch(...)` ដើម្បីឱ្យអ្នកប្រើដឹងថាកម្មវិធីកំពុងដំណើរការ។

---

## លំហាត់អនុវត្ត
ពង្រីកកម្មវិធីអាកាសធាតុដោយបន្ថែមមុខងារទាំងនេះ៖
១. បន្ថែម CSS ក្នុង `style.css` ដោយប្រើ Flexbox ដើម្បីដាក់ `.weather-card` នៅកណ្តាលអេក្រង់។
២. បិទប៊ូតុងស្វែងរក (`button.disabled = true`) ពេលកំពុងផ្ទុក ហើយបើកវិញក្នុងប្លុក `finally { ... }`។
៣. រក្សាទុកទីក្រុងចុងក្រោយក្នុង `localStorage.setItem("lastCity", city)` ហើយផ្ទុកវាដោយស្វ័យប្រវត្តិពេលបើកទំព័រ!
