# កម្រិតមធ្យម ០១: DOM Manipulation និង Events

```html
<button id="btn">ចុចទីនេះ</button>
<p id="msg"></p>
<script>
  const btn = document.getElementById("btn");
  const msg = document.getElementById("msg");
  btn.addEventListener("click", () => {
    msg.textContent = "អ្នកបានចុចប៊ូតុងហើយ!";
  });
</script>
```
