# Docker Day 2 — Docker Images, Dockerfile & Image Building

## 1. Understanding Docker Images

A Docker image is a template used to create Docker containers. It contains the filesystem, application files, dependencies, libraries, and configuration required to create an environment in which an application can run.

When we create a container from an image, Docker uses that image as the starting point. The container then has its own runtime state and writable layer.

For example, if we have an Ubuntu image, we can create multiple Ubuntu containers from the same image without downloading or installing Ubuntu separately for every container.

### Why do we need images?

Imagine a web application requires:
- Ubuntu Linux
- Java
- Maven
- Apache
- Application files
- Required libraries and dependencies

Without Docker images, we might need to install and configure all these components manually on different servers.

Docker images allow us to package the required environment and reuse it to create containers consistently.

### Image and container relationship

```text
              Docker Image
                   |
          ┌────────┼────────┐
          ▼        ▼        ▼
      Container1 Container2 Container3
```

The same image can be used to create multiple containers. Each container operates independently, even though all of them were created from the same image.

### Real-world scenario

Suppose we have a web application deployed on three servers. Instead of manually installing Apache and configuring the application separately on each server, we can build a Docker image containing the required environment and use it to create containers on all three servers. This helps reduce configuration differences between environments.

---

## 2. Downloading and Managing Docker Images

Docker images are commonly downloaded from image registries such as Docker Hub.

### Pull an Ubuntu image

```bash
docker pull ubuntu
```

This downloads the Ubuntu image from a registry.

### Verify downloaded images

```bash
docker images
```

This displays the images available locally.

Example:

```text
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
ubuntu       latest    abc123         2 weeks ago   78MB
```

### Understanding the output

| Field | Meaning |
|---|---|
| REPOSITORY | Image name |
| TAG | Image version or label |
| IMAGE ID | Unique image identifier |
| CREATED | Image creation time |
| SIZE | Image size |

### Alternative — download a specific version

Instead of:

```bash
docker pull ubuntu
```

We can also use:

```bash
docker pull ubuntu:24.04
```

This downloads a specific Ubuntu version. Using a version tag helps control which base image is used instead of relying on a tag that may change.

---

## 3. Creating a Container from an Ubuntu Image

After downloading an image, we can create a container from it.

```bash
docker run -it --name container1 ubuntu
```

### Command explanation

| Option | Meaning |
|---|---|
| `docker run` | Create and start a container |
| `-i` | Keep standard input open |
| `-t` | Allocate a terminal |
| `--name container1` | Assign a name to the container |
| `ubuntu` | Image used to create the container |

The `-it` option is useful when we want to interact with the container through a terminal. After executing the command, we enter the Ubuntu container shell.

For example:

```bash
cat /etc/os-release
```

This displays information about the operating system inside the container.

---

## 4. Installing Packages Inside a Container

Once inside an Ubuntu container, we can install software using the Ubuntu package manager.

First, update the package index:

```bash
apt update
```

Install Git:

```bash
apt install git -y
```

Install Maven:

```bash
apt install maven -y
```

Install Apache:

```bash
apt install apache2 -y
```

Verify installations:

```bash
git --version
mvn -version
apache2 -version
```

### Why are we installing these packages?

A container initially contains only the software and environment provided by its image. If our application requires additional software, we need to install those dependencies or create an image that already includes them.

For example, a Java application may require Java runtime, Maven, an application JAR, and libraries. A web application may require Apache or Nginx.

### When is manual installation useful?

Installing packages directly inside a running container is useful for learning Linux, testing software, checking package behavior, troubleshooting, and experimenting with configurations.

However, these manual changes are not automatically included in the original image. If we remove the container and create a new one from the original Ubuntu image, our manually installed packages will not be present.

This is why we need a way to create our own customized images.

---

## 5. Creating a Custom Image Using `docker commit`

### What is `docker commit`?

`docker commit` creates a new Docker image from the filesystem changes captured in an existing container.

For example, suppose we:
1. Create an Ubuntu container.
2. Install Git and Maven.
3. Make some configuration changes.
4. Want to reuse this environment.

We can create a new image from that container instead of repeating the installation.

### Step 1: Create a container

```bash
docker run -it --name myubuntu ubuntu
```

### Step 2: Install software inside the container

```bash
apt update
apt install git maven -y
```

### Step 3: Exit the container

```bash
exit
```

### Step 4: Create a custom image

```bash
docker commit myubuntu mycustomubuntu:v1
```

### Command explanation

| Component | Meaning |
|---|---|
| `docker commit` | Creates an image from a container's captured filesystem changes |
| `myubuntu` | Existing container name |
| `mycustomubuntu` | New image name |
| `v1` | Image tag |

### Step 5: Verify the image

```bash
docker images
```

We should now see the custom image in the local image list.

### Step 6: Create a new container from the custom image

```bash
docker run -it --name test1 mycustomubuntu:v1
```

The new container is created from the custom image, so the filesystem changes captured in that image, including the installed packages, are available.

### Limitation of `docker commit`

Although `docker commit` is useful, it is not the preferred approach for repeatable application builds. When we manually modify a container, it becomes difficult to maintain a clear record of which packages were installed, which commands were executed, which configuration changes were made, and how another person can recreate the image.

In a DevOps environment, we need a reproducible process for creating images. That is where Dockerfile comes into use.

---

## 6. Dockerfile

### What is a Dockerfile?

A Dockerfile is a text file that contains instructions for building a Docker image. It allows us to define the required environment, software installations, application files, configuration, and startup behavior.

Instead of manually creating a container and installing everything, we can write the instructions once and use them repeatedly to build images.

### Why is Dockerfile important?

Consider a development team working on an application. If every developer manually installs the required packages and configures the environment, the setup may differ between machines.

One developer may install a different version of Java. Another may miss a dependency. Jenkins may have a different configuration from the developer's system.

A Dockerfile helps define the environment as code. The same build instructions can be used to create an image in development, testing, and CI/CD environments.

### Dockerfile workflow

```text
Dockerfile
    │
    ▼
docker build
    │
    ▼
Docker Image
    │
    ▼
docker run
    │
    ▼
Docker Container
    │
    ▼
Application Execution
```

### Example Dockerfile

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y git maven

WORKDIR /app

CMD ["bash"]
```

This Dockerfile:
1. Uses Ubuntu as the base image.
2. Installs Git and Maven.
3. Sets `/app` as the working directory.
4. Defines Bash as the default command when the container starts.

The image can now be built and reused.

---

## 7. Dockerfile Instructions

### 7.1 `FROM`

`FROM` defines the base image used to build a new image.

```dockerfile
FROM ubuntu:24.04
```

Here, Ubuntu 24.04 is the base image. The base image provides the initial filesystem and environment from which the new image is created.

#### Real-world example

If we are building a Java application image, we may choose a Java runtime image instead of Ubuntu and manually installing Java.

```dockerfile
FROM eclipse-temurin:21-jre
```

This starts the build using an image that already contains a Java 21 runtime.

### 7.2 `RUN`

`RUN` executes commands during the image build process. It is commonly used to install packages, update package indexes, create directories, configure the filesystem, and download required dependencies.

```dockerfile
FROM ubuntu:24.04

RUN apt-get update
RUN apt-get install -y git
RUN apt-get install -y maven
```

#### Alternative approach — combine commands

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y git maven
```

#### Recommended approach

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    maven \
    && rm -rf /var/lib/apt/lists/*
```

This updates the package index, installs the required packages, avoids unnecessary recommended packages, and removes package index files to reduce image size.

#### When does `RUN` execute?

`RUN` executes during the image build, not when the container starts.

### 7.3 `CMD`

`CMD` defines the default command or arguments that are executed when a container starts.

```dockerfile
FROM ubuntu:24.04

CMD ["echo", "Hello from Docker"]
```

Build and run:

```bash
docker build -t hello:v1 .
docker run hello:v1
```

Output:

```text
Hello from Docker
```

#### Understanding the difference

| Instruction | Execution time | Purpose |
|---|---|---|
| `RUN` | Image build time | Install and configure software |
| `CMD` | Container startup time | Define default command or arguments |

### 7.4 `COPY`

`COPY` copies files and directories from the build context into the image.

#### Example project

```text
project/
├── Dockerfile
├── index.html
└── style.css
```

```dockerfile
FROM ubuntu:24.04

WORKDIR /app

COPY index.html /app/
COPY style.css /app/
```

#### Copying the entire project

```dockerfile
COPY . /app
```

The files must be available within the Docker build context.

### 7.5 `ADD`

`ADD` copies files into the image and supports extracting supported local archives and handling remote sources.

```dockerfile
FROM ubuntu:24.04

ADD application.tar.gz /app/
```

#### `COPY` vs `ADD`

| Feature | COPY | ADD |
|---|---|---|
| Copy files | Yes | Yes |
| Copy directories | Yes | Yes |
| Automatic extraction of supported archives | No | Yes |
| Remote URL support | No | Yes |
| Recommended for normal copying | Yes | Not necessary |

For ordinary file and directory copying:

```dockerfile
COPY application/ /app/
```

Use `ADD` when you specifically need its additional behavior.

### 7.6 `WORKDIR`

`WORKDIR` sets the working directory for subsequent Dockerfile instructions.

```dockerfile
FROM ubuntu:24.04

WORKDIR /app

RUN mkdir project
COPY index.html .
```

The working directory is `/app`, and Docker creates it if it does not exist.

### 7.7 `LABEL`

`LABEL` adds metadata to an image.

```dockerfile
FROM ubuntu:24.04

LABEL maintainer="DevOps Team"
LABEL version="1.0"
LABEL environment="development"
```

We can also combine labels:

```dockerfile
LABEL version="1.0" environment="development" maintainer="DevOps Team"
```

### 7.8 `ENV`

`ENV` defines environment variables that persist in the image configuration and are available when containers are created.

```dockerfile
FROM ubuntu:24.04

ENV APP_HOME=/app
ENV ENVIRONMENT=development

WORKDIR $APP_HOME
```

Here:
- `APP_HOME` stores the application directory.
- `ENVIRONMENT` identifies the environment.
- `WORKDIR` uses the value of `APP_HOME`.

Passwords, API keys, and other sensitive credentials should not be stored in Dockerfile `ENV` instructions.

### 7.9 `ARG`

`ARG` defines build-time variables.

```dockerfile
FROM ubuntu:24.04

ARG APP_VERSION=1.0

RUN echo "Building version $APP_VERSION"
```

Build:

```bash
docker build -t myapp:v1 --build-arg APP_VERSION=2.0 .
```

#### `ARG` vs `ENV`

| Feature | ARG | ENV |
|---|---|---|
| Build-time variable | Yes | Yes |
| Available during build | Yes | Yes |
| Available by default in running container | No | Yes |
| Intended for runtime configuration | No | Yes |
| Intended for build configuration | Yes | Sometimes |

Do not use build arguments to pass sensitive credentials because build arguments can be exposed through build metadata or history.

### 7.10 `ENTRYPOINT`

`ENTRYPOINT` defines the main executable of a container.

```dockerfile
FROM ubuntu:24.04

ENTRYPOINT ["echo", "Docker container started"]
```

Build and run:

```bash
docker build -t entry:v1 .
docker run entry:v1
```

#### ENTRYPOINT and CMD together

```dockerfile
FROM ubuntu:24.04

ENTRYPOINT ["echo"]
CMD ["Hello from Docker"]
```

```bash
docker run myimage:v1
# Hello from Docker

docker run myimage:v1 Welcome
# Welcome
```

Here, `echo` remains the executable, while the runtime argument replaces the default `CMD`.

#### Practical application example

```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]
```

This configures the container to execute the Java application when it starts.

### 7.11 `VOLUME`

`VOLUME` declares a mount point intended for external storage.

```dockerfile
FROM ubuntu:24.04

VOLUME ["/data"]
```

Containers can be removed and recreated. If application data is stored only in the container's writable layer, removing the container can remove that data.

#### Alternative — create a named volume

```bash
docker volume create appdata
docker run -it --name mycontainer -v appdata:/data ubuntu
docker volume ls
```

### 7.12 `EXPOSE`

`EXPOSE` documents the port that an application is expected to listen on inside the container.

```dockerfile
FROM ubuntu:24.04

EXPOSE 80
```

`EXPOSE` does not automatically make the container accessible from the host. Publish the port with `-p`:

```bash
docker run -d -p 8080:80 --name webapp myweb:v1
```

- `8080` is the host port.
- `80` is the container port.

---

## 8. Building a Docker Image

```bash
docker build -t image-name:tag .
```

Example:

```bash
docker build -t netflix:v1 .
```

### Command explanation

| Component | Meaning |
|---|---|
| `docker build` | Build an image |
| `-t` | Assign a name and tag |
| `netflix` | Image name |
| `v1` | Version tag |
| `.` | Build context |

### Build different versions

```bash
docker build -t netflix:v1 .
docker build -t netflix:v2 .
docker build -t netflix:v3 .
```

Verify:

```bash
docker images
```

Create containers from different image versions:

```bash
docker run -d --name netflix1 netflix:v1
docker run -d --name netflix2 netflix:v2
```

---

## 9. Docker Build Context

The build context is the collection of files and directories provided to Docker during the build.

In this command:

```bash
docker build -t netflix:v1 .
```

The `.` means the current directory is used as the build context.

Example directory:

```text
netflix/
├── Dockerfile
├── index.html
├── style.css
├── script.js
├── images/
└── README.md
```

Docker can access the files in the build context for instructions such as `COPY`.

### Troubleshooting

If the build fails with a file not found error:
- Check whether the file exists.
- Verify the filename and capitalization.
- Check the build directory.
- Confirm the file is inside the build context.
- Check whether the file is excluded by `.dockerignore`.

---

## 10. Docker Build Cache

Docker can reuse cached results from previous builds when build instructions and their inputs have not changed.

### Example

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y git maven

WORKDIR /app

COPY . .

CMD ["bash"]
```

If we change only application files, Docker may reuse earlier cached build steps when their inputs are unchanged.

### Optimize instruction order

Less efficient:

```dockerfile
FROM node:22

WORKDIR /app

COPY . .

RUN npm install

CMD ["node", "server.js"]
```

More efficient:

```dockerfile
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["node", "server.js"]
```

In the second example, dependency installation can be reused when application source changes but dependency files remain unchanged.

---

## 11. Docker Build Options

### Build without cache

```bash
docker build --no-cache -t netflix:v1 .
```

### Pull a newer base image

```bash
docker build --pull -t netflix:v1 .
```

### Use both

```bash
docker build --pull --no-cache -t netflix:v1 .
```

| Option | Purpose |
|---|---|
| `--no-cache` | Avoid reusing normal build cache |
| `--pull` | Check for newer base image |
| Both | Refresh base image and rebuild without cache reuse |

---

## 12. Removing Containers and Images

### List containers

```bash
docker ps
docker ps -a
```

### Remove a container

```bash
docker rm container_name
```

If the container is running:

```bash
docker stop container_name
docker rm container_name
```

Alternative:

```bash
docker rm -f container_name
```

### Remove an image

```bash
docker rmi image_name
```

Example:

```bash
docker rmi netflix:v1
```

If an image is referenced by an existing container, Docker may prevent its removal.

### Bulk removal

```bash
docker rm -f $(docker ps -aq)
docker rmi -f $(docker images -q)
```

Use these commands carefully. They may remove containers and images belonging to other projects.

### Clean unused images

```bash
docker image prune
docker image prune -a
```

Always understand what will be deleted before executing cleanup commands on a shared or production system.

---

## 13. Practical Example — Creating a Custom Web Image

### Project structure

```text
webapp/
├── Dockerfile
└── index.html
```

### index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Docker Web Application</title>
</head>
<body>
    <h1>My Application Running in Docker</h1>
</body>
</html>
```

### Dockerfile

```dockerfile
FROM ubuntu:24.04

LABEL version="1.0"

ENV APP_HOME=/app

WORKDIR $APP_HOME

RUN apt-get update && apt-get install -y --no-install-recommends \
    apache2 \
    && rm -rf /var/lib/apt/lists/*

COPY index.html /var/www/html/

EXPOSE 80

CMD ["apachectl", "-D", "FOREGROUND"]
```

### Build the image

```bash
docker build -t webapp:v1 .
```

### Run the container

```bash
docker run -d --name webapp1 -p 8080:80 webapp:v1
```

### Verify and access

```bash
docker ps
```

Open:

```text
http://localhost:8080
```

---

## 14. Docker Day 2 — Troubleshooting

| Problem | Reason | Solution |
|---|---|---|
| Package installation fails | Package index not updated | Run `apt-get update` before installation |
| `COPY` fails | Incorrect path or build context | Check directory and build context |
| Packages disappear in new container | Packages were installed manually in the previous container | Build a custom image using Dockerfile |
| Container exits immediately | Main process finishes or fails | Check `CMD`, `ENTRYPOINT`, and logs |
| Port inaccessible | Port not published or application not listening | Verify `-p` and application port |
| Image build is slow | Cache not reused or build context is large | Optimize Dockerfile and `.dockerignore` |
| Image cannot be removed | Container references image | Remove the relevant container |
| Image size is large | Unnecessary packages or files included | Reduce dependencies and optimize build |

---

## 15. Interview Questions

### 1. What is a Docker image?

A Docker image is a template containing the filesystem, application dependencies, and configuration required to create containers.

### 2. What is the difference between an image and a container?

An image is the template. A container is an instance created from that image.

### 3. What is Dockerfile?

A Dockerfile is a text file containing instructions used to build Docker images.

### 4. What is `RUN`?

`RUN` executes commands during image building. It is commonly used for package installation and filesystem configuration.

### 5. What is `CMD`?

`CMD` defines the default command or arguments to execute when a container starts.

### 6. What is `ENTRYPOINT`?

`ENTRYPOINT` defines the main executable that the container runs.

### 7. What is the difference between `RUN` and `CMD`?

`RUN` executes during image building. `CMD` defines the default command for container startup.

### 8. What is the difference between `COPY` and `ADD`?

Both copy files. `ADD` provides additional features such as supported local archive extraction and remote-source handling, while `COPY` is preferred for ordinary file copying.

### 9. What is `WORKDIR`?

It sets the working directory for subsequent Dockerfile instructions and runtime commands.

### 10. What is `ENV`?

It defines environment variables that persist in the image configuration and are available in containers.

### 11. What is `ARG`?

It defines build-time variables that can be passed to the Docker build process.

### 12. What is `EXPOSE`?

It documents the port expected to be used by an application inside the container. It does not publish the port to the host.

### 13. What is `VOLUME`?

It declares a mount point intended for external storage.

### 14. What is `docker commit`?

It creates an image from the filesystem changes captured in a container.

### 15. What is Docker build context?

It is the collection of files and directories provided to Docker during image building.

### 16. Why do we use Docker build cache?

It allows Docker to reuse previously built results when build instructions and inputs haven't changed, reducing build time.

---

## 16. Day 2 Recap

| Topic | What I understood |
|---|---|
| Docker Image | Template used to create containers |
| `docker pull` | Downloads images |
| `docker images` | Lists local images |
| `docker run` | Creates and starts a container |
| Package installation | Adds required software to a container environment |
| `docker commit` | Creates an image from captured container filesystem changes |
| Dockerfile | Defines automated image-building instructions |
| `FROM` | Defines the base image |
| `RUN` | Executes build-time commands |
| `CMD` | Defines default runtime command or arguments |
| `COPY` | Copies files into an image |
| `ADD` | Copies files with additional capabilities |
| `WORKDIR` | Sets the working directory |
| `LABEL` | Adds image metadata |
| `ENV` | Defines persistent image environment variables |
| `ARG` | Defines build-time variables |
| `ENTRYPOINT` | Defines the main executable |
| `VOLUME` | Declares a mount point |
| `EXPOSE` | Documents container ports |
| `docker build` | Builds an image |
| Build context | Provides files to the image build |
| Build cache | Reuses earlier build results |
| Cleanup | Removes containers and images |

The main understanding from Day 2 is that we can move from manually configuring containers to defining the entire environment through a Dockerfile. This makes image creation repeatable and provides the foundation for automated builds and CI/CD workflows.
