# កម្រិតខ្ពស់ ០២: Dockerize Next.js និង Node.js

## ពន្យល់ឱ្យងាយយល់
ការដាក់ Node.js API ឬ Next.js Frontend ក្នុង Docker សម្រាប់ production ត្រូវការវិធីសាស្ត្រល្អៗមួយចំនួន៖
- ប្រើ `npm ci` (ដំឡើងស្អាតតាម `package-lock.json`) ជំនួសឱ្យ `npm install`។
- សម្រាប់ **Next.js** សូមបើក `output: "standalone"` ក្នុង `next.config.mjs` ដើម្បីឱ្យ Next.js វេចខ្ចប់តែឯកសារ និង `node_modules` ដែលចាំបាច់បំផុត ជួយកាត់បន្ថយទំហំ image យ៉ាងច្រើន!
- រត់ជា non-root user (`nextjs` ឬ `node`) ដើម្បីសុវត្ថិភាព។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: Production Dockerfile សម្រាប់ Node.js / Express API
```dockerfile
FROM node:20-alpine AS base
WORKDIR /app

# ដំឡើង dependencies ឱ្យបានត្រឹមត្រូវ
COPY package*.json ./
RUN npm ci --omit=dev

# ចម្លងកូដកម្មវិធី
COPY . .

# ប្តូរទៅប្រើ non-root user 'node'
USER node

EXPOSE 4000
CMD ["node", "src/index.js"]
```

### ឧទាហរណ៍ទី ២: Next.js Standalone Production Dockerfile
ជាដំបូង បើក standalone output ក្នុង `next.config.mjs`៖

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: "standalone",
};
export default nextConfig;
```

បន្ទាប់មកបង្កើត multi-stage `Dockerfile`៖

```dockerfile
# 1. ដំឡើង dependencies
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# 2. Build Next.js
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# 3. Production runner (ស្រាលបំផុត!)
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

# បង្កើត non-root user
RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

# ចម្លង public assets និង standalone server
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT=3000
CMD ["node", "server.js"]
```

### ឧទាហរណ៍ទី ៣: `.dockerignore` សម្រាប់ Node.js / Next.js
```text
node_modules
.next
.git
.env*
npm-debug.log*
```

## តារាងសង្ខេបការអនុវត្តល្អសម្រាប់ Production

| ចំណុច | ហេតុអ្វីវាសំខាន់ |
| :--- | :--- |
| `npm ci` | ប្រើ `package-lock.json` យ៉ាងតឹងរ៉ឹង លឿន និងទៀងទាត់ |
| `output: "standalone"` | កាត់ចោល `node_modules` ដែលមិនប្រើពី Next.js image |
| `.dockerignore` | ការពារកុំឱ្យចម្លង `node_modules` និង `.next` cache ពីម៉ាស៊ីន |
| `USER nextjs` / `USER node` | ជៀសវាងការរត់ web server ជា `root` |
| `ENV NODE_ENV=production` | បើកដំណើរការបង្កើនល្បឿនរបស់ framework |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** អថេរដែលផ្តើមដោយ `NEXT_PUBLIC_` ក្នុង Next.js ត្រូវបានបញ្ចូលទៅក្នុងកូដ JavaScript **នៅពេល build** (`RUN npm run build`) មិនមែនពេល run ទេ! បើត្រូវការពេល `docker build` សូមបញ្ជូនតាម `ARG NEXT_PUBLIC_API_URL=...`។

> **Tip:** ត្រូវឱ្យ Node.js server ស្តាប់លើ `0.0.0.0` (មិនមែន `127.0.0.1` ទេ) នៅក្នុង container ទើប port mapping (`-p 3000:3000`) អាចភ្ជាប់មកបាន។

## លំហាត់អនុវត្ត
1. បង្កើតថត `node-docker-app` ដែលមាន `package.json` និង `index.js` (ប្រើ `http` module របស់ Node ស្តាប់លើ `0.0.0.0:4000`)។
2. បន្ថែម `.dockerignore` និង `Dockerfile` ពីឧទាហរណ៍ទី ១ (ប្រើ `npm install --omit=dev` បើគ្មាន lockfile)។
3. Build និងរត់៖ `docker build -t node-api . && docker run -d -p 4000:4000 --name my-api node-api`។
4. សាកល្បង `curl http://localhost:4000` រួចសម្អាតដោយ `docker rm -f my-api`។
