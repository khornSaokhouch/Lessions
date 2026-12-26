# កម្រិតដំបូង ០៤: មូលដ្ឋាន `Dockerfile`

បង្កើត `Dockerfile` សម្រាប់ Node.js app៖
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 4000
CMD ["node", "server.js"]
```
Build និងដំណើរការ៖
```bash
docker build -t my-api .
docker run -p 4000:4000 my-api
```
