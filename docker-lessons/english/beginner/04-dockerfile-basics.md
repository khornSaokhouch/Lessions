# Beginner 04: `Dockerfile` Basics

Create a `Dockerfile` for a Node.js app:
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 4000
CMD ["node", "server.js"]
```
Build & run:
```bash
docker build -t my-api .
docker run -p 4000:4000 my-api
```
