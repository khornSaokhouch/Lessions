# Beginner 03: Running Containers & Port Mapping

## In Simple Words
By default, a container is like a soundproof room: a web server running inside it on port `80` cannot be reached from your laptop's browser unless you open a "window" to it.

**Port mapping** (`-p HOST_PORT:CONTAINER_PORT`) connects a port on your computer (the host) to a port inside the container. For example, `-p 8080:80` means: *"When I visit `http://localhost:8080` on my laptop, forward that traffic to port `80` inside the container."*

## Step-by-Step Examples

### Example 1: Run a Web Server with Port Mapping
Let's run Nginx in the background and access it from your browser.

```bash
# -d = detached (runs in background)
# -p 8080:80 = map laptop port 8080 -> container port 80
# --name web = name the container 'web'
docker run -d -p 8080:80 --name web nginx:alpine

# Test it from the terminal (or open http://localhost:8080 in your browser)
curl http://localhost:8080
```

### Example 2: View Container Logs
When a container runs in detached mode (`-d`), you don't see its output in your terminal. Use `docker logs` to inspect what's happening inside.

```bash
# Print all logs from the 'web' container
docker logs web

# Follow logs live in real time (-f = follow), press Ctrl+C to stop watching
docker logs -f web
```

### Example 3: Run Commands Inside a Running Container (`docker exec`)
Sometimes you need to open a shell inside a running container to inspect files or debug an issue.

```bash
# Open an interactive shell (sh) inside the running 'web' container
docker exec -it web sh

# Inside the container, check the default Nginx HTML file:
# ls /usr/share/nginx/html
# cat /usr/share/nginx/html/index.html
# exit
```

## Key Flags & Commands Quick Reference

| Flag / Command | Meaning |
| :--- | :--- |
| `-p 8080:80` | Map host port `8080` to container port `80` |
| `-d` | Detached mode (run container in the background) |
| `--rm` | Auto-delete container when it stops |
| `docker logs <name>` | View stdout/stderr logs of a container |
| `docker logs -f <name>` | Stream live logs |
| `docker exec -it <name> sh` | Run an interactive shell inside a running container |

## Common Mistakes / Tips

> **Tip:** Remember the order of `-p`: **Host : Container** (`-p OUTSIDE:INSIDE`). If you mix them up, your browser won't connect!

> **Tip:** If you see `Bind for 0.0.0.0:8080 failed: port is already allocated`, another app or container is already using port `8080` on your laptop. Either stop that container or pick a different host port like `-p 8081:80`.

## Mini Exercise
1. Start an Nginx container mapped to port `9090` on your machine:
   `docker run -d -p 9090:80 --name test-nginx nginx:alpine`
2. Open `http://localhost:9090` in your browser (or run `curl http://localhost:9090`).
3. Run `docker logs test-nginx` to see the HTTP `GET /` request logged by Nginx.
4. Use `docker exec -it test-nginx sh` to enter the container, run `echo "<h1>Updated!</h1>" > /usr/share/nginx/html/index.html`, then `exit`.
5. Refresh `http://localhost:9090` to see your change, then clean up with `docker rm -f test-nginx`.
