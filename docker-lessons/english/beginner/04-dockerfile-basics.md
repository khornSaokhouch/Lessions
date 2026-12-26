# Beginner 04: Dockerfile Basics

## In Simple Words
So far, we've only used pre-built images from Docker Hub. A **Dockerfile** is a plain text recipe that teaches Docker how to build **your own custom image** for your app. Each line in a Dockerfile is a step—like choosing a starting OS, setting a folder, copying your code, installing packages, and specifying the startup command.

## Step-by-Step Examples

### Example 1: A Simple Python App Dockerfile
Suppose you have a file named `app.py` that prints a greeting:

```python
# app.py
print("Hello from my custom Docker image!")
```

Create a file named `Dockerfile` (no file extension) in the same folder:

```dockerfile
# 1. Start from an official lightweight Python image
FROM python:3.12-slim

# 2. Set the working directory inside the container
WORKDIR /app

# 3. Copy our local app.py into /app inside the container
COPY app.py .

# 4. Command to run when the container starts
CMD ["python", "app.py"]
```

Build and run it:

```bash
# Build the image and tag (-t) it as 'my-python-app'
docker build -t my-python-app .

# Run a container from your new image
docker run --rm my-python-app
```

### Example 2: A Node.js Web Server with Layer Caching
To make rebuilds fast, copy `package.json` and install dependencies **before** copying the rest of your source code.

```dockerfile
FROM node:20-alpine

WORKDIR /app

# Copy only dependency files first so Docker caches 'npm install'
COPY package*.json ./
RUN npm install

# Now copy the rest of the application code
COPY . .

# Document which port the app listens on
EXPOSE 3000

CMD ["node", "server.js"]
```

### Example 3: Ignoring Unnecessary Files with `.dockerignore`
Just like `.gitignore`, a `.dockerignore` file prevents Docker from copying huge or sensitive folders (like `node_modules` or `.env`) into your image.

```text
# .dockerignore
node_modules
.git
.env
*.log
__pycache__
```

## Key Dockerfile Instructions Quick Reference

| Instruction | Purpose |
| :--- | :--- |
| `FROM <image>` | Sets the base image (always the first instruction) |
| `WORKDIR <path>` | Sets the current folder inside the container |
| `COPY <src> <dest>` | Copies files from your machine into the image |
| `RUN <command>` | Executes a command **during build** (e.g., `pip install`, `npm install`) |
| `EXPOSE <port>` | Documents the port the app uses |
| `CMD ["exec", "arg"]` | Default command to run **when the container starts** |

## Common Mistakes / Tips

> **Tip:** Don't forget the dot `.` at the end of `docker build -t my-app .`! That dot tells Docker *"use the current directory as the build context."*

> **Tip:** Put things that change rarely (like `FROM` and `RUN npm install`) at the **top** of your Dockerfile, and `COPY . .` near the **bottom**. Docker caches each layer, so your builds will be much faster when you only edit your code.

## Mini Exercise
1. Create a new folder `my-first-image` and `cd` into it.
2. Create `hello.py` with `print("Built with Dockerfile!")`.
3. Create a `Dockerfile` using `FROM python:3.12-slim`, `WORKDIR /app`, `COPY hello.py .`, and `CMD ["python", "hello.py"]`.
4. Build the image: `docker build -t hello-docker .`
5. Run it: `docker run --rm hello-docker` and verify the output!
