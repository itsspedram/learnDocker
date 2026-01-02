# Docker Learning Summary

This document summarizes key Docker concepts and commands learned during the Docker tutorial.

## Dockerfile Basics

A Dockerfile is a text file that contains instructions for building a Docker image.

### Key Dockerfile Instructions

1. **`FROM <image>`**
   - Specifies the base image to use
   - Example: `FROM node:18` (uses Node.js version 18 as base)

2. **`WORKDIR /app`**
   - Sets the working directory inside the container
   - All subsequent commands will run in this directory
   - Creates the directory if it doesn't exist

3. **`COPY . .`**
   - Copies files from the host to the container
   - First `.` = source directory (root of your project)
   - Second `.` = destination directory (the WORKDIR, e.g., `/app`)
   - Copies everything from the current directory to `/app` in the container

4. **`RUN npm install`**
   - Executes a command during the image build process
   - Installs dependencies before the container runs
   - This runs only once when building the image

5. **`EXPOSE 4000`**
   - Documents which port the container listens on
   - Does NOT actually publish the port (that's done with `-p` flag)
   - Should match your application's port
   - Must be unique if running multiple containers

6. **`CMD ["node", "app.js"]`**
   - Defines the default command to run when the container starts
   - Each word in the array becomes a separate argument
   - Only one CMD instruction per Dockerfile (the last one wins)
   - Runs when the container starts, not during build

## Docker Commands

### Building Images

```bash
docker build -t <image-name> <path>
```

- `-t` flag tags the image with a name
- `<path>` is usually `.` (current directory)
- Example: `docker build -t my-app .`

### Running Containers

```bash
docker run --name <container-name> -p <host-port>:<container-port> -d <image-name>
```

- `--name` assigns a custom name to the container
- `-p` maps host port to container port (format: `host:container`)
- `-d` runs the container in detached mode (background)
- Example: `docker run --name myapp1 -p 4000:4000 -d my-app`

### Container Management

```bash
# Stop a running container
docker stop <container-name>

# Start a stopped container
docker start <container-name>

# View all containers (running and stopped)
docker ps -a

# View only running containers
docker ps

# Remove a container
docker rm <container-name>

# Remove a container forcefully (if running)
docker rm -f <container-name>
```

### Additional Useful Commands

```bash
# View container logs
docker logs <container-name>

# Follow container logs in real-time
docker logs -f <container-name>

# Execute a command in a running container
docker exec -it <container-name> <command>

# Remove an image
docker rmi <image-name>

# List all images
docker images

# Remove unused images, containers, and networks
docker system prune
```

## Important Concepts

- **Image**: A read-only template used to create containers
- **Container**: A running instance of an image
- **Port Mapping**: `-p 4000:4000` maps host port 4000 to container port 4000
- **Detached Mode**: `-d` flag runs container in the background
- **Build vs Run**: `docker build` creates an image, `docker run` creates and starts a container

## Best Practices

1. Use `.dockerignore` to exclude unnecessary files (like `node_modules`) from the build context
2. Order Dockerfile instructions from least to most frequently changing (leverages Docker layer caching)
3. Use specific version tags for base images (e.g., `node:18` instead of `node:latest`)
4. Keep containers stateless when possible
5. Use multi-stage builds for production applications to reduce image size
