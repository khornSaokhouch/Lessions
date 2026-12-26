# Intermediate 01: Volumes and Persistence

## In Simple Words
By default, any files created inside a container live in a temporary layer. If you delete the container (`docker rm`), **all that data is lost forever**—which is terrible for databases or user uploads!

**Volumes** solve this by storing data outside the container's lifecycle:
- **Named Volumes**: Managed by Docker on your disk. Best for **databases** (PostgreSQL, MySQL, MongoDB).
- **Bind Mounts**: Links a specific folder on your laptop directly into the container. Best for **live development** (edit code on your laptop, see changes immediately in the container).

## Step-by-Step Examples

### Example 1: Named Volume for Database Persistence
Even if you delete the Postgres container and start a brand new one, your database data remains safe in the named volume.

```bash
# Create a named volume (optional, docker run creates it automatically too)
docker volume create pgdata

# Run Postgres using the named volume mounted at /var/lib/postgresql/data
docker run -d \
  --name my-postgres \
  -e POSTGRES_PASSWORD=secret \
  -v pgdata:/var/lib/postgresql/data \
  postgres:16-alpine

# List all Docker volumes
docker volume ls
```

### Example 2: Bind Mount for Live Local Development
Mount your current local folder (`$(pwd)`) into an Nginx container so you can edit HTML files locally and refresh the browser without rebuilding the image.

```bash
# Create a local html folder with an index.html
mkdir -p ./site
echo "<h1>Hello from my laptop!</h1>" > ./site/index.html

# Mount ./site on host -> /usr/share/nginx/html inside container
docker run -d \
  --name live-site \
  -p 8080:80 \
  -v "$(pwd)/site:/usr/share/nginx/html:ro" \
  nginx:alpine
```
*(Note: `:ro` means **read-only**, so the container can read your files but cannot accidentally delete them.)*

### Example 3: Inspect and Clean Up Unused Volumes
```bash
# See where Docker stores a named volume on disk
docker volume inspect pgdata

# Remove a specific volume (only works if no container is using it)
docker volume rm pgdata

# Remove all unused volumes
docker volume prune
```

## Named Volume vs. Bind Mount Quick Reference

| Feature | Named Volume (`-v myvol:/data`) | Bind Mount (`-v /host/path:/data`) |
| :--- | :--- | :--- |
| **Managed by** | Docker | You (the host filesystem) |
| **Best used for** | Databases, persistent app state | Source code during local development |
| **Portability** | Works identically on Mac/Win/Linux | Depends on host folder paths |
| **Removed with `docker rm`?** | No (persists until `docker volume rm`) | No (files stay on your host) |

## Common Mistakes / Tips

> **Tip:** Never use `docker volume prune` casually in production—it permanently deletes any volume not currently attached to a container.

> **Tip:** When using bind mounts on Windows PowerShell, use `${PWD}` instead of `$(pwd)`. In macOS/Linux `zsh` or `bash`, `"$(pwd)"` works great—always wrap it in quotes in case your folder path has spaces.

## Mini Exercise
1. Create a named volume called `notes-vol`: `docker volume create notes-vol`.
2. Run an Alpine container that writes a file to `/data/note.txt` inside that volume:
   `docker run --rm -v notes-vol:/data alpine sh -c 'echo "Saved forever!" > /data/note.txt'`
3. Start a **second** brand new container using the same volume and read the file:
   `docker run --rm -v notes-vol:/data alpine cat /data/note.txt`
4. Verify `"Saved forever!"` is printed, then clean up with `docker volume rm notes-vol`.
