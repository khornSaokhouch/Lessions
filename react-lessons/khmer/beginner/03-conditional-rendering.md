# កម្រិតដំបូង ០៣: Conditional Rendering (ការបង្ហាញតាមលក្ខខណ្ឌ)

## ពន្យល់ឱ្យងាយយល់
**Conditional Rendering** មានន័យថា ការបង្ហាញ UI ខុសៗគ្នាដោយផ្អែកលើលក្ខខណ្ឌ—ដូចជា `if / else` នៅក្នុង JavaScript ធម្មតាអញ្ចឹង។ ឧទាហរណ៍៖
- បើអ្នកប្រើប្រាស់បាន Login រួចហើយ បង្ហាញពាក្យ **"សូមស្វាគមន៍!"**; បើមិនទាន់ទេ បង្ហាញប៊ូតុង **Login**។
- បើមានសារមិនទាន់អាន បង្ហាញស្លាកលេខពណ៌ក្រហម; បើស្មើ ០ លាក់ស្លាកនោះចោល។

នៅក្នុង React មានវិធីស្អាតៗ ៣ យ៉ាងគឺ៖ ការប្រើ `if` return មុន, ប្រើ ternary operator (`? :`) និងប្រើ logical AND (`&&`)។

---

## ឧទាហរណ៍ជាជំហានៗ

### ១. ការប្រើ `if` Return មុន (Early Return)
ល្អបំផុតនៅពេល Component ទាំងមូលត្រូវបង្ហាញអ្វីផ្សេងស្រឡះ (ដូចជាពេលកំពុង Loading ឬគ្មានទិន្នន័យ)។

```jsx
function ProfileStatus({ isLoading, user }) {
  if (isLoading) {
    return <p>កំពុងផ្ទុកព័ត៌មាន...</p>;
  }

  if (!user) {
    return <p>សូមចូលគណនី (Log in) ជាមុនសិន។</p>;
  }

  return <h2>សូមស្វាគមន៍ត្រឡប់មកវិញ, {user.name}!</h2>;
}
```

### ២. Ternary Operator (`លក្ខខណ្ឌ ? A : B`)
ល្អបំផុតនៅក្នុង JSX នៅពេលអ្នកចង់ជ្រើសរើសរវាងជម្រើស **ពីរ** (A ឬ B)។

```jsx
function LoginButton({ isLoggedIn }) {
  return (
    <div>
      <h2>{isLoggedIn ? "ផ្ទាំងគ្រប់គ្រង" : "តំបន់ភ្ញៀវ"}</h2>
      <button>{isLoggedIn ? "ចាកចេញ (Log Out)" : "ចូលគណនី (Log In)"}</button>
    </div>
  );
}
```

### ៣. Logical AND (`លក្ខខណ្ឌ && <Element />`)
ល្អបំផុតនៅពេលអ្នកចង់ **បង្ហាញអ្វីមួយ ឬមិនបង្ហាញអ្វីសោះ**។

```jsx
function NotificationBell({ unreadCount }) {
  return (
    <div className="bell">
      <span>🔔 សារជូនដំណឹង</span>
      {/* បង្ហាញតែពេល unreadCount ធំជាង 0 ប៉ុណ្ណោះ */}
      {unreadCount > 0 && (
        <span className="badge">{unreadCount} ថ្មី</span>
      )}
    </div>
  );
}
```

---

## តារាងសង្ខេបការបង្ហាញតាមលក្ខខណ្ឌ

| វិធីសាស្ត្រ | ទម្រង់កូដ | ពេលណាគួរប្រើ |
| :--- | :--- | :--- |
| Early `if` return | `if (loading) return <Spinner />;` | ពេល UI ទាំងមូលផ្លាស់ប្តូរ (Loading, Error, Empty) |
| Ternary `? :` | `{isAdmin ? <Admin /> : <User />}` | ជ្រើសរើសរវាង **A ឬ B** ក្នុង JSX |
| Logical `&&` | `{hasError && <ErrorBanner />}` | បង្ហាញ **ឬមិនបង្ហាញ** |
| Return `null` | `if (!isOpen) return null;` | លាក់ Component ទាំងស្រុង |

---

## កំហុសដែលជួបញឹកញាប់ និងគន្លឹះ

> **គន្លឹះ:** ត្រូវប្រយ័ត្នជាមួយលេខ និង `&&`! បើអ្នកសរសេរ `{unreadCount && <Badge />}` ហើយ `unreadCount` មានតម្លៃ `0` នោះ React នឹងបង្ហាញលេខ `0` លើអេក្រង់! ត្រូវបម្លែងជា boolean ជាមុនសិន៖ `{unreadCount > 0 && <Badge />}`។

> **គន្លឹះ:** ជៀសវាងការដាក់ ternary operator ត្រួតគ្នាច្រើនជាន់ (`a ? b : c ? d : e`) ព្រោះវាពិបាកអាន។ គួរប្រើ `if / else` នៅខាងលើ `return` វិញ។

> **គន្លឹះ:** កុំសរសេរ `if (...)` ផ្ទាល់នៅក្នុង `{}` នៃ JSX ព្រោះវាមិនអនុញ្ញាតទេ។

---

## លំហាត់អនុវត្ត
បង្កើត Component ឈ្មោះ `WeatherAlert`:
1. ទទួល props ចំនួន ២ គឺ `temperature` (លេខ) និង `isRaining` (boolean)។
2. បើ `temperature > 35` សូមបង្ហាញ `<p>ប្រយ័ត្នក្តៅខ្លាំង! សូមពិសាទឹកឱ្យបានច្រើន។</p>` ដោយប្រើ `&&`។
3. ប្រើ ternary operator (`? :`) ដើម្បីបង្ហាញ `"សូមយកឆ័ត្រតាមខ្លួន!"` បើ `isRaining` ជា `true` ឬ `"អាកាសធាតុល្អ ស្រស់ស្រាយ!"` បើ `false`។
4. សាកល្បងហៅវានៅក្នុង `App` ជាមួយតម្លៃផ្សេងៗគ្នា។
