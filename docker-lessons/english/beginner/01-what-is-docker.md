# Beginner 01: What is Docker?

## In Simple Words
Imagine you cook a delicious soup in your kitchen, and you want your friend in another city to taste the exact same soup. Instead of sending them a list of ingredients and hoping they have the right stove, pot, and spices, you pack the cooked soup into a sealed, insulated lunchbox. Wherever they open it, it tastes identical.

**Docker** is that lunchbox for software. It packages your application code, runtime (like Node.js or Python), libraries, and system settings into a single lightweight **container**. Because everything your app needs is inside the container, it runs the exact same way on your laptop, your teammate's computer, and a cloud server—no more *"it works on my machine!"* problems.

## Step-by-Step Examples

### Example 1: Verify Your Docker Installation
Before running containers, confirm that Docker Desktop or the Docker Engine is installed and running.

```bash
# Check the installed Docker version
docker --version

# Show detailed system info (running containers, OS, memory)
docker info
```

### Example 2: Run Your Very First Container (`hello-world`)
Docker provides a tiny test image called `hello-world` to verify everything works end-to-end.

```bash
# Download (if needed) and run the hello-world container
docker run hello-world

# What happens behind the scenes:
# 1. Docker checks if 'hello-world' exists locally.
# 2. If not, it pulls the image from Docker Hub.
# 3. It creates a container, prints a welcome message, and exits.
```

### Example 3: Run an Interactive Ubuntu Linux Container
You can even run a full Linux environment inside a container in seconds.

```bash
# -it = interactive terminal so you can type commands inside the container
# --rm = automatically delete the container when you exit
docker run -it --rm ubuntu bash

# Inside the container, try running Linux commands:
# ls /
# cat /etc/os-release
# exit
```

## Key Concepts Quick Reference

| Concept | What It Means | Real-World Analogy |
| :--- | :--- | :--- |
| **Image** | A read-only blueprint/template containing your app and its dependencies. | A recipe + sealed ingredient kit |
| **Container** | A live, running instance of an image. | The actual meal cooked from the recipe |
| **Docker Hub** | A public registry where people share Docker images. | An app store for container images |
| **Virtual Machine (VM)** | Emulates a whole computer including a full OS (heavy, slow to boot). | Building a whole separate house |
| **Container** | Shares the host OS kernel and isolates just the app (fast, lightweight). | Renting an apartment in an existing building |

## Common Mistakes / Tips

> **Tip:** Make sure **Docker Desktop** (on Mac/Windows) or the **Docker daemon** (on Linux) is actually started before running `docker` commands. If you see `Cannot connect to the Docker daemon`, Docker isn't running yet.

> **Tip:** Containers are meant to be **ephemeral** (temporary). If you don't save data outside the container (using volumes), any files created inside a container disappear when the container is removed.

## Mini Exercise
1. Open your terminal and run `docker --version` to verify Docker is ready.
2. Run `docker run hello-world` and read the output message carefully.
3. Run `docker run -it --rm alpine sh` (Alpine is a tiny 5 MB Linux image).
4. Inside Alpine, type `echo "Hello from inside Docker!"` and `uname -a`, then type `exit` to leave and auto-remove the container.
