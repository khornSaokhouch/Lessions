# កម្រិតមធ្យម ០៣: Forms និងការផ្ទៀងផ្ទាត់ (Validation)

```jsx
import { useState } from "react";

export default function SignupForm() {
  const [email, setEmail] = useState("");
  const [error, setError] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!email.includes("@")) {
      setError("សូមបញ្ចូលអ៊ីមែលឱ្យបានត្រឹមត្រូវ។");
      return;
    }
    setError("");
    alert(`បានចុះឈ្មោះជាមួយ ${email}`);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={email} onChange={(e) => setEmail(e.target.value)} placeholder="អ៊ីមែល" />
      {error && <p style={{ color: "red" }}>{error}</p>}
      <button type="submit">ចុះឈ្មោះ</button>
    </form>
  );
}
```
