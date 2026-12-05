# Docker Day 4 – Docker Compose

## 1. What Is Docker Compose?

Docker Compose is a tool used to define and manage multi-container Docker applications.

Instead of creating and starting each container manually, we can define the application's services, images, ports, networks, volumes, and other configurations in a YAML file.

Docker Compose reads this configuration and manages the application through a single command.

### Why Do We Need Docker Compose?

Consider an application that has four independent services:

- Movies tickets booking
- Train tickets booking
- DTH recharge
- Mobile Recharge

Without Docker Compose, we need to build and start each container separately. We also need to remember the image names, port mappings, and other configuration details.

With Docker Compose, we can define all these services in one YAML file and manage them together.

## 2. Understanding Containers and Services

A **container** is a running instance of an image.

A **service** is a configuration that defines how an application component should run. It can specify the image, ports, environment variables, volumes, and other settings.

A service can run one or multiple container instances.

For example:

- `movies` tickets can be a service.
- A container created from the `movies` service is an instance of that service.
- If the service is scaled to three replicas, it can run three containers.

In simple terms, a service describes what should run, while a container is the actual running instance.

## 3. Understanding the Dockerfile

A Dockerfile contains instructions used to build a Docker image.

For example, we can use an Apache HTTP server image as the base image and copy application files into it.

```dockerfile
FROM httpd
COPY . /usr/local/apache2/htdocs/
```

Explanation:

- `FROM httpd` uses the Apache HTTP server image as the base.
- `COPY` copies the application files into Apache's document root.
- The resulting image can be used to create containers.

The same approach can be used to build images for different application services.

## 4. Running Multiple Services Manually

Before using Docker Compose, we can manage containers manually.

For example, we can build images for the Movies, Train, DTH, and Recharge services.

```bash
docker build -t movies .
docker build -t train .
docker build -t dth .
docker build -t recharge .
```

We can then start containers individually:

```bash
docker run -d -p 81:80 --name movies movies
docker run -d -p 82:80 --name train train
docker run -d -p 83:80 --name dth dth
docker run -d -p 84:80 --name recharge recharge
```

Here:

- `-d` runs the container in detached mode.
- `-p` maps a host port to a container port.
- `--name` assigns a name to the container.

This method works, but managing multiple containers individually becomes inconvenient as the application grows.

Docker Compose simplifies this process.

## 5. YAML Configuration

Docker Compose uses YAML configuration files to define services.

YAML is a human-readable data serialization format commonly used for configuration files.

Important YAML characteristics:

- Indentation represents hierarchy.
- Spaces are used for indentation.
- Indentation must be consistent.
- Key-value pairs define configuration properties.
- Lists can contain multiple items.

Example:

```yaml
name: my-application

services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

The `services` section defines the application services.

The `web` entry defines one service, using the Nginx image and mapping host port `8080` to container port `80`.

## 6. Docker Compose Installation

Docker Compose is available as a Docker CLI plugin on supported Linux installations.

**Prerequisite:** Docker Engine and Docker CLI must already be installed and working on the Linux machine. The following steps install only the Docker Compose plugin.

### 6.1 Installing Docker Compose on Ubuntu/Debian

For Ubuntu or Debian systems configured with Docker's official APT repository, install the Compose plugin using:

```bash
sudo apt-get update
sudo apt-get install docker-compose-plugin
```

Check the installation:

```bash
docker compose version
```

The modern command uses a space:

```bash
docker compose
```

The older standalone command uses a hyphen:

```bash
docker-compose
```

The standalone version is a legacy installation approach. For new installations, the Docker Compose CLI plugin is generally preferred.

### 6.2 Installing Docker Compose on Amazon Linux

On Amazon Linux, we can install the Docker Compose CLI plugin manually using the official Docker Compose release binary.

This method assumes Docker Engine and Docker CLI are already installed.

#### Step 1: Check the System Architecture

Run:

```bash
uname -m
```

Common outputs:

- `x86_64` – Intel or AMD-based architecture.
- `aarch64` – ARM-based architecture, commonly used by AWS Graviton instances.

#### Step 2: Set the Compose Version and Architecture

Set the version you want to install:

```bash
COMPOSE_VERSION="v5.6.0"
```

Identify the system architecture:

```bash
ARCH=$(uname -m)
```

The architecture returned by `uname -m` is used in the Compose download filename.

#### Step 3: Create the Docker CLI Plugin Directory

Create the system-wide plugin directory:

```bash
sudo mkdir -p /usr/local/lib/docker/cli-plugins
```

This directory allows Docker CLI to discover the Compose plugin.

#### Step 4: Download the Docker Compose Plugin

Run:

```bash
sudo curl -SL \
"https://github.com/docker/compose/releases/download/${COMPOSE_VERSION}/docker-compose-linux-${ARCH}" \
-o /usr/local/lib/docker/cli-plugins/docker-compose
```

This downloads the Compose binary matching the selected version and system architecture.

#### Step 5: Give Execute Permission

Run:

```bash
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
```

This gives Docker Compose permission to execute.

#### Step 6: Verify the Installation

Run:

```bash
docker compose version
```

If installation is successful, the command displays the installed Docker Compose version.

**Important points:**

- This method installs only the Docker Compose plugin, not Docker Engine.
- Replace `v5.6.0` with the release version you want to install.
- The architecture in the download URL must match the machine architecture.
- Manual installations do not automatically update. To upgrade Compose, download and install the newer release.

## 7. Creating a Compose File

The recommended default Compose filename is:

```text
compose.yaml
```

Other supported filenames include:

```text
compose.yml
docker-compose.yaml
docker-compose.yml
```

The older `docker-compose.yml` filename is still supported.

Example Compose configuration for the four services:

```yaml
services:
  movies:
    image: movies
    ports:
      - "81:80"

  train:
    image: train
    ports:
      - "82:80"

  dth:
    image: dth
    ports:
      - "83:80"

  recharge:
    image: recharge
    ports:
      - "84:80"
```

In this example:

- Each service uses an image that was built separately.
- Each service maps a different host port to container port `80`.
- Docker Compose manages all four services through one configuration file.

The top-level `version` property is not required in current Compose files. It is obsolete and is ignored by modern Compose implementations.

## 8. Starting Services with Docker Compose

To create and start the services:

```bash
docker compose up -d
```

Explanation:

- `up` creates and starts the containers defined in the Compose file.
- `-d` runs them in detached mode.

Docker Compose reads the configuration and starts the required services.

To view the running services:

```bash
docker compose ps
```

## 9. Common Docker Compose Commands

### Start or Create Services

```bash
docker compose up
```

Run in detached mode:

```bash
docker compose up -d
```

### Stop Services

```bash
docker compose stop
```

This stops running containers without removing them.

### Start Previously Stopped Services

```bash
docker compose start
```

### Pause Services

```bash
docker compose pause
```

### Resume Paused Services

```bash
docker compose unpause
```

### View Running Containers

```bash
docker compose ps
```

### View Images Used by Services

```bash
docker compose images
```

### View Service Logs

```bash
docker compose logs
```

Follow logs continuously:

```bash
docker compose logs -f
```

### View Processes Inside Containers

```bash
docker compose top
```

### Kill Running Containers

```bash
docker compose kill
```

### Remove Stopped Containers

```bash
docker compose rm
```

### Stop and Remove the Compose Application

```bash
docker compose down
```

By default, this removes the Compose application's containers and project networks. Named volumes are not removed unless the `--volumes` option is used.

**Important:** Removing volumes can delete persistent application data.

## 10. Scaling Services

Docker Compose can run multiple container instances of a service.

For example:

```bash
docker compose scale dth=3
```

This requests three instances of the `dth` service.

Another supported approach is:

```bash
docker compose up -d --scale dth=3
```

The `scale` command is still available in Docker Compose. It should not be described as deprecated.

### Important Port-Mapping Consideration

Suppose the service uses this port mapping:

```yaml
ports:
  - "83:80"
```

This maps host port `83` to container port `80`.

If multiple replicas of the same service are created, they cannot all bind to the same host port `83`.

For a service that needs multiple replicas, one option is to use dynamic host port allocation:

```yaml
ports:
  - "80"
```

This allows Docker to assign available host ports to the containers.

The application and its access requirements should be considered before scaling a service.

## 11. Using a Custom Compose Filename

If the Compose configuration file has a different name, specify it using the `-f` option.

Example:

```bash
docker compose -f my-compose-file.yaml up -d
```

To stop and remove the application using the same file:

```bash
docker compose -f my-compose-file.yaml down
```

## 12. YAML and JSON

YAML and JSON are both data serialization formats.

They can represent structured data using key-value pairs, lists, and nested objects.

YAML is commonly used for configuration because it is relatively easy to read and write.

Docker Compose primarily uses YAML configuration files, although Compose can also process JSON because JSON is compatible with YAML's data model.

## 13. Docker Compose vs. Docker Swarm

Docker Compose and Docker Swarm are used for different deployment requirements.

### Docker Compose

- Defines and manages multi-container applications.
- Commonly used for local development, testing, and single-host deployments.
- Uses a Compose YAML file.
- Provides commands to start, stop, inspect, and manage services.

### Docker Swarm

- Provides Docker's native container orchestration functionality.
- Manages services across a cluster of Docker nodes.
- Supports replicated services and cluster-level scheduling.
- Provides capabilities for managing workloads across multiple machines.

A Compose application can be deployed to a Swarm using the stack command:

```bash
docker stack deploy -c compose.yaml myapp
```

Docker Swarm stack deployment has compatibility considerations. In particular, it uses the legacy Compose file version 3 format and does not support every feature of the latest Compose Specification.

## 14. Docker Compose in a DevOps Workflow

Docker Compose can simplify the management of applications containing multiple services.

For example, a development or testing environment may contain:

- A frontend application.
- A backend API.
- A database.
- A caching service.

Instead of starting each component individually, the configuration can be maintained in a Compose file.

A typical workflow could be:

1. Build application images.
2. Define the required services in `compose.yaml`.
3. Configure ports, environment variables, networks, and volumes.
4. Start the application using `docker compose up -d`.
5. Check the running containers and application logs.
6. Stop or remove the application when it is no longer needed.

Docker Compose can also be integrated into CI/CD workflows. For example, a Jenkins pipeline can build Docker images and use Compose to start an application environment for testing.

Compose is useful for repeatable application environments, but it does not replace a full container orchestration platform when cluster-level scheduling and management are required.

## 15. Troubleshooting

### Problem 1: Incorrect Port Configuration

Incorrect:

```yaml
port:
  - "81:80"
```

The property name must be `ports`, not `port`.

Correct:

```yaml
ports:
  - "81:80"
```

### Problem 2: Host Port Already in Use

If another process or container is already using a host port, Docker may fail to start the service.

Check running containers:

```bash
docker ps
```

Check the port configuration and choose an available host port.

### Problem 3: Service Does Not Start

Check the service status:

```bash
docker compose ps
```

Check logs:

```bash
docker compose logs
```

For a particular service:

```bash
docker compose logs dth
```

These commands help identify configuration problems and application errors.

### Problem 4: Changes Are Not Reflected

If an image or service configuration has changed, recreate the application:

```bash
docker compose up -d --build
```

This requests a build before starting or updating the services.

## 16. Important Learning Points

- Docker images are used to create containers.
- A container is a running instance of an image.
- A Compose service defines how an application component should run.
- A service can have one or multiple container instances.
- Docker Compose manages multiple services through a YAML configuration file.
- `docker compose up -d` starts the application in detached mode.
- `docker compose down` removes the application's containers and project networks by default.
- Named volumes are preserved by default when running `docker compose down`.
- `docker compose scale` remains a supported command.
- Fixed host port mappings can prevent multiple replicas from starting successfully.
- Docker Compose is commonly used for local and single-host application environments.
- Docker Swarm provides cluster-level orchestration.

---

**Document status:** Finalized Verified Learning Notes