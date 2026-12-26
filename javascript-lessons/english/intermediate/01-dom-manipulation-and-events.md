# Intermediate 01: DOM Manipulation & Events

```html
<button id="btn">Click me</button>
<p id="msg"></p>
<script>
  const btn = document.getElementById("btn");
  const msg = document.getElementById("msg");
  btn.addEventListener("click", () => {
    msg.textContent = "Button was clicked!";
  });
</script>
```
