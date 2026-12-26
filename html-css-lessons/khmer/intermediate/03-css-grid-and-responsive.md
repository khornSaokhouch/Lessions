# កម្រិតមធ្យម ០៣: CSS Grid និង Responsive Media Queries

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

/* អេក្រង់ទូរស័ព្ទ */
@media (max-width: 768px) {
  .grid {
    grid-template-columns: 1fr;
  }
}
```
