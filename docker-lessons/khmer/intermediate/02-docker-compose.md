# កម្រិតមធ្យម ០២: Docker Compose (`compose.yaml`)

បើកសេវាកម្មច្រើន (API + Database) ដោយពាក្យបញ្ជាតែមួយ៖
```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: secret
    ports:
      - "5432:5432"
```
ដំណើរការដោយ `docker compose up -d` និងបិទដោយ `docker compose down`។
