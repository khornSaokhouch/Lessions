# កម្រិតដំបូង ០២: Props និងការបង្ហាញបញ្ជី

## 1. បញ្ជូនទិន្នន័យដោយ Props
Props គឺដូចជា parameters សម្រាប់ Component៖
```jsx
function UserCard({ name, role }) {
  return (
    <div>
      <h3>{name}</h3>
      <p>{role}</p>
    </div>
  );
}

export default function App() {
  return (
    <div>
      <UserCard name="ដារ៉ា" role="Frontend Developer" />
      <UserCard name="សុខា" role="Designer" />
    </div>
  );
}
```

## 2. បង្ហាញបញ្ជីដោយ `.map()`
```jsx
const skills = ["HTML", "CSS", "JavaScript", "React"];

export default function SkillList() {
  return (
    <ul>
      {skills.map((skill) => (
        <li key={skill}>{skill}</li>
      ))}
    </ul>
  );
}
```
> ត្រូវដាក់ `key` ដែលមិនស្ទួនជានិច្ចលើធាតុនីមួយៗក្នុង `.map()`។

## លំហាត់អនុវត្ត
បង្កើត Array នៃផលិតផល ៣ `{ id, name, price }` ហើយបង្ហាញវាដោយប្រើ `.map()`។
