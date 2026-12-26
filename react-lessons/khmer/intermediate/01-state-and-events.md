# កម្រិតមធ្យម ០១: State (`useState`) និង Events

## 1. ការចុចប៊ូតុង និងកែ State
```jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>ចំនួន: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setCount(0)}>កំណត់ឡើងវិញ</button>
    </div>
  );
}
```

## 2. Controlled Inputs (`onChange`)
```jsx
import { useState } from "react";

export default function NameInput() {
  const [name, setName] = useState("");
  return (
    <div>
      <input value={name} onChange={(e) => setName(e.target.value)} placeholder="វាយឈ្មោះរបស់អ្នក" />
      <p>សួស្តី {name || "មិត្តភក្តិ"}!</p>
    </div>
  );
}
```

## លំហាត់អនុវត្ត
បង្កើតប្រអប់ Password ដែលមានប៊ូតុង "បង្ហាញ / លាក់" ដោយប្រើ `useState(false)`។
