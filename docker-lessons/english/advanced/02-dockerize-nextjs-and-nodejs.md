# Advanced 02: Dockerizing Next.js & Node.js

Always add a `.dockerignore` file:
```text
node_modules
.next
.git
.env
```
For Next.js, set `output: "standalone"` in `next.config.ts` for tiny production Docker images!
