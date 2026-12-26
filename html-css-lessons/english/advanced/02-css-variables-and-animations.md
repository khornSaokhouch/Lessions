# Advanced 02: CSS Variables & Smooth Animations

```css
:root {
  --primary: #2563eb;
}

.btn {
  background: var(--primary);
  color: white;
  transition: transform 0.2s ease, opacity 0.2s ease;
}

.btn:hover {
  transform: translateY(-2px);
  opacity: 0.9;
}
```
