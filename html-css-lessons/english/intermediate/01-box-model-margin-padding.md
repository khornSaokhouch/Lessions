# Intermediate 01: The CSS Box Model

Every HTML element is a box with 4 layers: **Content → Padding → Border → Margin**.
```css
.card {
  width: 300px;
  padding: 20px;             /* Space inside border */
  border: 1px solid #ddd;    /* Border around padding */
  margin: 16px auto;         /* Space outside border */
  box-sizing: border-box;    /* Keeps total width = 300px */
}
```
