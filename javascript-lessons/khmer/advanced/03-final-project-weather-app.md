# កម្រិតខ្ពស់ ០៣: គម្រោងចុងក្រោយ — កម្មវិធីមើលអាកាសធាតុ

```html
<input id="city" placeholder="ទីក្រុង (ឧ. Phnom Penh)" />
<button id="go">មើលអាកាសធាតុ</button>
<p id="out"></p>

<script>
  document.getElementById("go").addEventListener("click", async () => {
    const city = document.getElementById("city").value.trim();
    const out = document.getElementById("out");
    if (!city) return;
    out.textContent = "កំពុងផ្ទុក...";
    const geo = await fetch(`https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(city)}&count=1`).then(r => r.json());
    if (!geo.results?.length) { out.textContent = "រកមិនឃើញទីក្រុង"; return; }
    const { latitude, longitude, name } = geo.results[0];
    const weather = await fetch(`https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current_weather=true`).then(r => r.json());
    out.textContent = `${name}: ${weather.current_weather.temperature}°C`;
  });
</script>
```
