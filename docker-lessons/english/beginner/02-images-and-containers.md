# Beginner 02: Images and Containers

## In Simple Words
People often confuse **Images** and **Containers**, but the difference is simple:
- An **Image** is a **frozen blueprint** (like a `.zip` file or a class in programming). You cannot "run" a blueprint directly—you use it to create things.
- A **Container** is a **running instance** created from that image (like an object created from a class). You can start 1, 5, or 100 containers from the exact same image, and each one runs independently.

## Step-by-Step Examples

### Example 1: Pulling and Listing Images
You can download images from Docker Hub without running them right away.

```bash
# Download the official nginx web server image
docker pull nginx:alpine

# List all images currently saved on your computer
docker images
```

### Example 2: Creating, Inspecting, and Stopping Containers
Let's run a container in the background, check its status, and stop it.

```bash
# Run nginx in detached mode (-d) with a custom name (--name)
docker run -d --name my-web nginx:alpine

# List currently RUNNING containers
docker ps

# List ALL containers (including stopped ones)
docker ps -a

# Stop the running container gracefully
docker stop my-web

# Start it again later
docker start my-web
```

### Example 3: Cleaning Up Unused Containers and Images
Stopped containers and old images take up disk space. Here is how to clean them up.

```bash
# Stop and remove a specific container (-f forces removal even if running)
docker rm -f my-web

# Remove a specific image
docker rmi nginx:alpine

# Remove ALL stopped containers at once
docker container prune -f
```

## Key Commands Quick Reference

| Command | Action |
| :--- | :--- |
| `docker pull <image>` | Download an image from Docker Hub |
| `docker images` | List all local images |
| `docker run -d --name <name> <image>` | Create and start a container in the background |
| `docker ps` | Show running containers |
| `docker ps -a` | Show all containers (running + stopped) |
| `docker stop <name>` | Stop a running container |
| `docker rm <name>` | Delete a stopped container |
| `docker rmi <image>` | Delete a local image |

## Common Mistakes / Tips

> **Tip:** You cannot delete an image with `docker rmi` if any container (even a stopped one!) is still using it. Always remove the container first with `docker rm`, then remove the image.

> **Tip:** Always give your containers meaningful names using `--name` (e.g., `--name api-server`). Otherwise Docker assigns random names like `angry_einstein` or `jolly_hopper`, which are harder to remember.

## Mini Exercise
1. Pull the `busybox` image using `docker pull busybox`.
2. Run a container named `my-box` that prints a message and exits: `docker run --name my-box busybox echo "Docker is fun!"`.
3. Run `docker ps` — notice `my-box` is not there because it already finished.
4. Run `docker ps -a` to see `my-box` with status `Exited (0)`.
5. Clean up by running `docker rm my-box` and `docker rmi busybox`.
