# កម្រិតដំបូង ០៣: Conditional Rendering

## 1. ការប្រើ Ternary (`? :`) និង `&&`
```jsx
function Status({ isLoggedIn, unreadCount }) {
  return (
    <div>
      {isLoggedIn ? <p>សូមស្វាគមន៍ការត្រឡប់មកវិញ!</p> : <p>សូមចូលគណនី។</p>}
      {unreadCount > 0 && <span>អ្នកមានសារថ្មី {unreadCount}</span>}
    </div>
  );
}
```
