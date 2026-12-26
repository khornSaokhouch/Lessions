# Beginner 03: Running Containers & Mapping Ports

```bash
# Run Nginx web server on http://localhost:8080
docker run -d -p 8080:80 --name my-nginx nginx
docker stop my-nginx
docker rm my-nginx
```
`-d` runs in background, `-p 8080:80` maps host port `8080` to container port `80`.
