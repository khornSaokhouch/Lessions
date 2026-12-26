# Beginner 03: Conditional Rendering

## In Simple Words
**Conditional rendering** simply means showing different UI depending on a condition—just like `if / else` in regular JavaScript. For example:
- If the user is logged in, show **Welcome back!**; otherwise, show a **Login** button.
- If there are notifications, show a red badge; if there are zero, hide the badge completely.

In React, you have three clean ways to do this: early `return` with `if`, the ternary operator (`? :`), and the logical AND (`&&`) operator.

---

## Step-by-Step Examples

### 1. Early `return` with `if`
Best when the entire component should render something completely different (such as a loading screen or empty state).

```jsx
function ProfileStatus({ isLoading, user }) {
  // Return early while data is still loading
  if (isLoading) {
    return <p>Loading profile...</p>;
  }

  // Return early if no user is found
  if (!user) {
    return <p>Please log in to view your profile.</p>;
  }

  return <h2>Welcome back, {user.name}!</h2>;
}
```

### 2. Ternary Operator (`condition ? A : B`)
Best inside JSX when you want to choose between **two** options inline.

```jsx
function LoginButton({ isLoggedIn }) {
  return (
    <div>
      <h2>{isLoggedIn ? "Dashboard" : "Guest Area"}</h2>
      <button>{isLoggedIn ? "Log Out" : "Log In"}</button>
    </div>
  );
}
```

### 3. Logical AND (`condition && <Element />`)
Best when you want to show something **or nothing at all**.

```jsx
function NotificationBell({ unreadCount }) {
  return (
    <div className="bell">
      <span>🔔 Notifications</span>
      {/* Only render the badge if unreadCount is greater than 0 */}
      {unreadCount > 0 && (
        <span className="badge">{unreadCount} new</span>
      )}
    </div>
  );
}
```

---

## Quick Reference: Which Pattern to Use?

| Pattern | Syntax | Best Used When |
| :--- | :--- | :--- |
| Early `if` return | `if (loading) return <Spinner />;` | Whole component changes (loading, error, empty state) |
| Ternary `? :` | `{isAdmin ? <AdminPanel /> : <UserPanel />}` | Choosing between **A or B** inside JSX |
| Logical `&&` | `{hasError && <ErrorBanner />}` | Showing **something or nothing** |
| Returning `null` | `if (!isOpen) return null;` | Hiding a component completely |

---

## Common Mistakes & Tips

> **Tip:** Be careful with numbers and `&&`! If you write `{unreadCount && <Badge />}` and `unreadCount` is `0`, React will literally render the number `0` on the screen! Always convert it to a boolean first: `{unreadCount > 0 && <Badge />}`.

> **Tip:** Avoid nesting ternary operators inside each other (`a ? b : c ? d : e`). It quickly becomes hard to read. Use an `if / else` block or a helper function before `return` instead.

> **Tip:** Remember that `if (...) { ... }` statements cannot be written directly inside `{}` in JSX. Use `? :` or `&&` inside JSX, or put your `if` logic above the `return` statement.

---

## Mini Exercise
Build a `WeatherAlert` component:
1. Accept two props: `temperature` (number) and `isRaining` (boolean).
2. If `temperature > 35`, render a warning `<p>Heat alert! Stay hydrated.</p>` using `&&`.
3. Use a ternary operator (`? :`) to display `"Bring an umbrella!"` if `isRaining` is `true`, or `"Enjoy the sunshine!"` if `false`.
4. Test your component in `App` with different values (e.g., `temperature={38}` and `isRaining={false}`).
