# Advanced 01: Multi-Stage Builds

## In Simple Words
When you build an app (like TypeScript, Next.js, Go, or Rust), you need heavy build tools (compilers, `devDependencies`, SDKs) to turn your source code into a runnable app. Once it's built, you don't need those heavy tools in production!

A **multi-stage build** uses multiple `FROM` statements in one `Dockerfile`:
1. **Stage 1 (`builder`)**: Uses a full SDK image to compile/build your app.
2. **Stage 2 (final image)**: Starts from a tiny clean image and copies **only the compiled output** from Stage 1.

Result: Your final image shrinks from ~1 GB down to ~20–100 MB, deploys faster, and has a much smaller security attack surface.

## Step-by-Step Examples

### Example 1: Multi-Stage Build for a TypeScript / Node.js App
```dockerfile
# --- Stage 1: Build ---
FROM node:20-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build   # Compiles TypeScript into /app/dist

# --- Stage 2: Production ---
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production

# Copy only package files and install production dependencies
COPY package*.json ./
RUN npm ci --omit=dev

# Copy ONLY the compiled JS from the builder stage
COPY --from=builder /app/dist ./dist

EXPOSE 3000
CMD ["node", "dist/index.js"]
```

### Example 2: Multi-Stage Build for a Go Binary (1 GB -> 15 MB!)
Compiled languages like Go benefit even more because the final binary doesn't even need Go installed:

```dockerfile
# --- Stage 1: Compile ---
FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server .

# --- Stage 2: Tiny Runtime ---
FROM alpine:3.20
WORKDIR /app
# Copy only the single compiled binary
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```

### Example 3: Compare Image Sizes
```bash
# Build your multi-stage image
docker build -t my-slim-app .

# Check the size of your images
docker images my-slim-app
```

## Single-Stage vs. Multi-Stage Quick Reference

| Aspect | Single-Stage Build | Multi-Stage Build |
| :--- | :--- | :--- |
| **Image Size** | Large (includes compilers, dev tools, source) | Small (only runtime + build artifacts) |
| **Security** | Larger attack surface | Minimal packages, fewer vulnerabilities |
| **Build Speed** | Single pass | Parallelizable stages + cached dependencies |
| **Syntax** | One `FROM` | Multiple `FROM ... AS <name>` + `COPY --from=<name>` |

## Common Mistakes / Tips

> **Tip:** Always name your build stage (`FROM node:20-alpine AS builder`) instead of referencing stages by number (`--from=0`). Named stages are much easier to read and won't break if you insert another stage later.

> **Tip:** Run your production container as a **non-root user** (for example, `USER node` in Node images) for extra security in production.

## Mini Exercise
1. Create a folder `multistage-demo` with a simple `Dockerfile` that has two stages:
   - Stage 1 (`FROM alpine:3.20 AS builder`): runs `RUN echo "Compiled Artifact" > /build.txt`.
   - Stage 2 (`FROM alpine:3.20`): uses `COPY --from=builder /build.txt /app/build.txt` and `CMD ["cat", "/app/build.txt"]`.
2. Build it: `docker build -t multistage-test .`
3. Run it: `docker run --rm multistage-test` and confirm it prints `Compiled Artifact`.
4. Notice that any temporary files from Stage 1 are not in Stage 2!
