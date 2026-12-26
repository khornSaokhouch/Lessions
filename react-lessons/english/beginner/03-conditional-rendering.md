# Beginner 03: Conditional Rendering

## 1. Using Ternary (`? :`) and `&&`
Show different UI depending on state or props:
```jsx
function Status({ isLoggedIn, unreadCount }) {
  return (
    <div>
      {isLoggedIn ? <p>Welcome back!</p> : <p>Please sign in.</p>}
      {unreadCount > 0 && <span>You have {unreadCount} new messages</span>}
    </div>
  );
}
```

## Mini Exercise
Create a `NotificationBanner` that only renders when `message` is not empty.
