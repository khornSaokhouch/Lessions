# Beginner 02: Props & Rendering Lists

## 1. Passing Data with Props
Props are like function arguments for components:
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
      <UserCard name="Dara" role="Frontend Developer" />
      <UserCard name="Sokha" role="Designer" />
    </div>
  );
}
```

## 2. Rendering Lists with `.map()`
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
> Always include a unique `key` prop on each item in `.map()`.

## Mini Exercise
Create an array of 3 product objects `{ id, name, price }` and render them using `.map()`.
