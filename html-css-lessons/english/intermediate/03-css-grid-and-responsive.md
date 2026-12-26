# Intermediate 03: CSS Grid & Responsive Media Queries

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

/* Mobile screens */
@media (max-width: 768px) {
  .grid {
    grid-template-columns: 1fr;
  }
}
```
