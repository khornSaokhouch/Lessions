# កម្រិតដំបូង ០៣: ការដំណើរការ Container និង Ports

```bash
# បើក Nginx លើ http://localhost:8080
docker run -d -p 8080:80 --name my-nginx nginx
docker stop my-nginx
docker rm my-nginx
```
`-d` ដំណើរការនៅផ្ទៃខាងក្រោយ, `-p 8080:80` ភ្ជាប់ port `8080` ទៅ port `80` ក្នុង container។
