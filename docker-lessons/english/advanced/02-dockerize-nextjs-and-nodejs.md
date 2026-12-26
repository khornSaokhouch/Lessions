# Advanced 02: Dockerize Next.js and Node.js

## In Simple Words
Dockerizing a Node.js API or a Next.js frontend for production requires a few special best practices:
- Use `npm ci` (clean install from `package-lock.json`) instead of `npm install` for reproducible builds.
- For **Next.js**, enable `output: "standalone"` in `next.config.ts` (or `next.config.mjs`). This makes Next.js bundle only the exact files and `node_modules` needed to run in production—shrinking the image dramatically!
- Run as a non-root user (`nextjs` or `node`) for security.

## Step-by-Step Examples

### Example 1: Production Dockerfile for a Node.js / Express API
```dockerfile
FROM node:20-alpine AS base
WORKDIR /app

# Install dependencies cleanly
COPY package*.json ./
RUN npm ci --omit=dev

# Copy application source
COPY . .

# Switch to built-in non-root 'node' user
USER node

EXPOSE 4000
CMD ["node", "src/index.js"]
```

### Example 2: Next.js Standalone Production Dockerfile
First, enable standalone output in `next.config.mjs`:

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: "standalone",
};
export default nextConfig;
```

Then create the multi-stage `Dockerfile`:

```dockerfile
# 1. Install dependencies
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

# 3. Production runner (tiny!)
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

# Create non-root user
RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

# Copy public assets and standalone server
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT=3000
CMD ["node", "server.js"]
```

### Example 3: Essential `.dockerignore` for Node.js / Next.js
```text
node_modules
.next
.git
.env*
npm-debug.log*
```

## Key Production Checklist Quick Reference

| Practice | Why It Matters |
| :--- | :--- |
| `npm ci` | Uses `package-lock.json` strictly; faster and consistent |
| `output: "standalone"` | Strips unused `node_modules` from Next.js production image |
| `.dockerignore` | Prevents copying local `node_modules` and `.next` cache |
| `USER nextjs` / `USER node` | Avoids running your web server as `root` |
| `ENV NODE_ENV=production` | Enables framework performance optimizations |

## Common Mistakes / Tips

> **Tip:** Variables starting with `NEXT_PUBLIC_` in Next.js are baked into the JavaScript bundle **at build time** (`RUN npm run build`), not at runtime! If you need them during `docker build`, pass them with `ARG NEXT_PUBLIC_API_URL=...`.

> **Tip:** Always listen on `0.0.0.0` (not `127.0.0.1`) inside your Node.js server; otherwise Docker port mapping (`-p 3000:3000`) won't be able to reach your app.

## Mini Exercise
1. Create a folder `node-docker-app` with `package.json` (`{"name":"api","scripts":{"start":"node index.js"}}`) and `index.js` using Node's built-in `http` module listening on `0.0.0.0:4000`.
2. Add the `.dockerignore` and `Dockerfile` from Example 1 (using `npm install --omit=dev` if no lockfile exists).
3. Build and run: `docker build -t node-api . && docker run -d -p 4000:4000 --name my-api node-api`.
4. Test `curl http://localhost:4000` and clean up with `docker rm -f my-api`.
