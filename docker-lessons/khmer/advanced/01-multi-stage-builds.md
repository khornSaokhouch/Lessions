# កម្រិតខ្ពស់ ០១: Multi-Stage Builds

## ពន្យល់ឱ្យងាយយល់
ពេលអ្នក build កម្មវិធី (ដូចជា TypeScript, Next.js, Go, ឬ Rust) អ្នកត្រូវការឧបករណ៍ build ធំៗ (compilers, `devDependencies`, SDKs) ដើម្បីបំប្លែងកូដដើមទៅជាកម្មវិធីដែលអាចរត់បាន។ ប៉ុន្តែពេល build រួច អ្នកមិនត្រូវការឧបករណ៍ធំៗទាំងនោះនៅក្នុង production ទៀតទេ!

**Multi-stage build** ប្រើ `FROM` ច្រើនដងក្នុង `Dockerfile` តែមួយ៖
1. **ដំណាក់កាលទី ១ (`builder`)**: ប្រើ SDK image ពេញលេញដើម្បី compile/build កម្មវិធី។
2. **ដំណាក់កាលទី ២ (final image)**: ចាប់ផ្តើមពី image តូចស្អាតមួយ ហើយចម្លង **តែលទ្ធផលដែល build រួច** ពីដំណាក់កាលទី ១។

លទ្ធផល៖ ទំហំ image ថយចុះពី ~1 GB មកត្រឹម ~20–100 MB ប៉ុណ្ណោះ Deploy លឿនជាងមុន និងមានសុវត្ថិភាពខ្ពស់ជាងមុន។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: Multi-Stage Build សម្រាប់ TypeScript / Node.js
```dockerfile
# --- ដំណាក់កាលទី ១: Build ---
FROM node:20-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build   # បំប្លែង TypeScript ទៅ /app/dist

# --- ដំណាក់កាលទី ២: Production ---
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production

# ដំឡើងតែ production dependencies
COPY package*.json ./
RUN npm ci --omit=dev

# ចម្លងតែកូដ JS ដែល build រួចពី builder
COPY --from=builder /app/dist ./dist

EXPOSE 3000
CMD ["node", "dist/index.js"]
```

### ឧទាហរណ៍ទី ២: Multi-Stage Build សម្រាប់ Go (1 GB -> 15 MB!)
ភាសាដែល compile ដូចជា Go ទទួលផលកាន់តែខ្លាំង ព្រោះឯកសារ binary ចុងក្រោយមិនត្រូវការដំឡើង Go ទេ៖

```dockerfile
# --- ដំណាក់កាលទី ១: Compile ---
FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server .

# --- ដំណាក់កាលទី ២: Runtime ដ៏តូច ---
FROM alpine:3.20
WORKDIR /app
# ចម្លងតែឯកសារ binary មួយគត់
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```

### ឧទាហរណ៍ទី ៣: ប្រៀបធៀបទំហំ Image
```bash
# Build multi-stage image
docker build -t my-slim-app .

# ពិនិត្យទំហំ image
docker images my-slim-app
```

## តារាងប្រៀបធៀប Single-Stage និង Multi-Stage

| ចំណុច | Single-Stage Build | Multi-Stage Build |
| :--- | :--- | :--- |
| **ទំហំ Image** | ធំ (រួមបញ្ចូល compilers និងកូដដើម) | តូច (មានតែ runtime និងលទ្ធផល build) |
| **សុវត្ថិភាព** | មានចន្លោះប្រហោងច្រើនជាង | កញ្ចប់តិចបំផុត សុវត្ថិភាពខ្ពស់ |
| **ល្បឿន** | Build តែមួយជំហាន | អាច cache តាមដំណាក់កាល |
| **រូបមន្ត** | `FROM` តែមួយ | `FROM ... AS <name>` + `COPY --from=<name>` |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** តែងតែដាក់ឈ្មោះឱ្យដំណាក់កាល (`FROM node:20-alpine AS builder`) ជំនួសឱ្យការប្រើលេខ (`--from=0`) ដើម្បីងាយអាន និងមិនងាយខូចពេលបន្ថែមដំណាក់កាលថ្មី។

> **Tip:** គួររត់ production container ជា **non-root user** (ឧទាហរណ៍ `USER node` ក្នុង Node images) ដើម្បីបង្កើនសុវត្ថិភាព។

## លំហាត់អនុវត្ត
1. បង្កើតថត `multistage-demo` និង `Dockerfile` ដែលមាន ២ ដំណាក់កាល៖
   - ដំណាក់កាលទី ១ (`FROM alpine:3.20 AS builder`): រត់ `RUN echo "Compiled Artifact" > /build.txt`។
   - ដំណាក់កាលទី ២ (`FROM alpine:3.20`): ប្រើ `COPY --from=builder /build.txt /app/build.txt` និង `CMD ["cat", "/app/build.txt"]`។
2. Build វា៖ `docker build -t multistage-test .`
3. រត់វា៖ `docker run --rm multistage-test` ហើយពិនិត្យឃើញពាក្យ `Compiled Artifact`។
4. សង្កេតឃើញថាឯកសារបណ្តោះអាសន្នពីដំណាក់កាលទី ១ មិនមានក្នុងដំណាក់កាលទី ២ ទេ!
