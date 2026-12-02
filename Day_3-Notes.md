# Docker Day 3 – Volumes, Data Persistence, Resource Management and Jenkins

## 1. Docker Volumes

Docker containers are designed to be temporary and replaceable. When a container is removed, its writable container layer is also removed. This creates a problem when an application needs to retain important data, such as database records, uploaded files, or application logs.

Docker volumes provide a way to store data outside the container's writable layer. They are managed by Docker and can be mounted into one or more containers. This allows data to remain available even when containers are removed or recreated.

### Why Do We Need Docker Volumes?

Consider a database running inside a Docker container.

1. A database container is created.
2. The application stores database records inside the container.
3. The container is removed during an update or replacement.
4. Without persistent storage, the data in its writable layer is lost.

Using a Docker volume solves this problem because the data is stored separately from the container.

**Real-world scenario:** In a DevOps environment, a database container may need to be replaced during application deployment. The database volume can be mounted into the new container so that the existing data remains available.

### Important Characteristics

- Volumes are managed by Docker.
- Data is stored separately from a container's writable layer.
- A volume can be mounted into multiple containers.
- Data normally remains available after a container is removed.
- Volumes are useful for databases, application data, and persistent storage.
- Sharing a volume does not automatically guarantee safe simultaneous writes. The application must handle concurrent access correctly.

---

## 2. Sharing Volumes Between Containers

Docker allows multiple containers to access the same volume. This is useful when different containers need to read or update shared application data.

For example:

- Container 1 creates and stores files.
- Container 2 accesses those files.
- Both containers use the same underlying storage.

There are multiple ways to create and share volumes.

### Method 1: Using the Dockerfile `VOLUME` Instruction

The `VOLUME` instruction in a Dockerfile declares a mount point for persistent or externally supplied data.

Example Dockerfile:

```dockerfile
FROM ubuntu
VOLUME /volume-one
```

Build the image:

```bash
docker build -t volume-image .
```

Create the first container:

```bash
docker run -it --name container-one volume-image
```

Inside the container, create a file:

```bash
cd /volume-one
touch file-one
ls
```

The `/volume-one` directory is declared as a volume mount point. When the container is created without an explicit mount for that location, Docker generally creates an anonymous volume.

**Important:** `VOLUME /volume-one` declares a mount point. It does not create a named volume called `volume-one`.

#### Share the Volume with Another Container

Use `--volumes-from` to mount the volumes associated with an existing container into another container.

```bash
docker run -it \
  --name container-two \
  --volumes-from container-one \
  ubuntu
```

Inside the second container:

```bash
cd /volume-one
ls
```

The file created by the first container should be available because both containers are using the same volume.

**Important points:**

- `--volumes-from` shares the volume mounts configured on the source container.
- The source container does not need to be running for its volume configuration to be used.
- `--privileged=true` is not required for volume sharing.
- Avoid using privileged mode unless a specific requirement needs the additional permissions.

### Method 2: Using the `-v` Option

The `-v` option allows a volume to be mounted when creating a container.

Named volume syntax:

```bash
docker run -it \
  --name container-three \
  -v volume-two:/volume-two \
  ubuntu
```

Here:

- `volume-two` is the Docker volume name.
- `/volume-two` is the destination directory inside the container.

Create a file inside the container:

```bash
cd /volume-two
touch file-two
```

Create another container using the same volume:

```bash
docker run -it \
  --name container-four \
  --volumes-from container-three \
  ubuntu
```

Check the shared data:

```bash
cd /volume-two
ls
```

The file created by the previous container should be visible.

**Important:** A named volume mount needs both the volume name and the container destination. For example, `-v volume-two:/volume-two` is a named volume mount. A single value such as `-v volume-two` does not express this same named-volume mapping.

### Method 3: Creating and Mounting a Named Volume

Docker provides volume-management commands to create, list, and inspect volumes.

Create a volume:

```bash
docker volume create volume-three
```

List available volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect volume-three
```

The inspection output includes information such as:

- Volume name
- Driver
- Mountpoint
- Creation time
- Driver-specific options and labels, where applicable

Mount the volume into a container using `--mount`:

```bash
docker run -it \
  --name container-five \
  --mount type=volume,source=volume-three,target=/volume-three \
  ubuntu
```

Create a file:

```bash
cd /volume-three
touch file-three
```

Create another container using the same volume:

```bash
docker run -it \
  --name container-six \
  --mount type=volume,source=volume-three,target=/volume-three \
  ubuntu
```

Check the file:

```bash
cd /volume-three
ls
```

The file should be available because both containers mount `volume-three`.

**Why use `--mount`?**

Both `-v` and `--mount` are supported. However, `--mount` makes the mount type, source, and target explicit. This can make commands easier to understand and maintain.

### Method 4: Copying Host Files into a Docker Volume

Sometimes files already exist on the host machine, and we need to copy them into a Docker volume.

For example, an administrator may have application configuration files or static website content on an EC2 instance.

A volume's local-driver mountpoint can be found using:

```bash
docker volume inspect volume-three
```

For a local volume on a Linux Docker host, the mountpoint is commonly located under:

```text
/var/lib/docker/volumes/
```

The original approach can use the reported mountpoint to copy files from the host:

```bash
cp * /var/lib/docker/volumes/volume-three/_data/
```

**Important limitations of this approach:**

- The exact mountpoint can vary depending on the volume driver and environment.
- Directly modifying Docker-managed storage is not the preferred general workflow.
- `cp *` does not include hidden files and does not recursively copy directory contents by itself.

A more portable approach is to use a temporary container that mounts both the source directory and destination volume.

Example:

```bash
docker run --rm \
  -v volume-three:/data \
  -v /home/ec2-user/files:/source:ro \
  ubuntu \
  cp -a /source/. /data/
```

Explanation:

- `volume-three:/data` mounts the Docker volume.
- `/home/ec2-user/files:/source:ro` mounts the host directory as read-only.
- `cp -a /source/. /data/` copies the directory contents, including hidden files and subdirectories.
- `--rm` automatically removes the temporary container after it exits.

This approach lets Docker manage the volume while providing a convenient way to transfer host files into it.

### Method 5: Mounting a Host Directory into a Container

Docker also allows us to mount an existing host directory directly into a container.

Example:

```bash
docker run -it \
  --name container-seven \
  -v /home/ec2-user:/ABCD \
  ubuntu
```

Here:

- `/home/ec2-user` is the directory on the host machine.
- `/ABCD` is the directory inside the container.

Any files available in the mounted host directory can be accessed inside the container.

Changes made through the container are reflected in the host directory, and changes made on the host can be seen inside the container.

**Important:** This method is called a **bind mount**, not a Docker-managed named volume.

### Docker Volume vs Bind Mount

| Feature | Docker Volume | Bind Mount |
|---|---|---|
| Storage location | Managed by Docker | Existing host filesystem path |
| Example | `-v app-data:/data` | `-v /home/user/project:/app` |
| Management | Docker manages the volume | User manages the host directory |
| Common use | Database and persistent application data | Source code, configuration and host files |
| Portability | Easier to manage through Docker volume operations | Depends on host directory structure |

**Practical DevOps usage:**

- Use Docker volumes when an application needs persistent data storage.
- Use bind mounts when a container needs direct access to specific host files or directories.
- Use read-only mounts when a container only needs to read host files.

---

## 3. Docker Volume Management Commands

The following commands help manage Docker volumes.

| Command | Purpose |
|---|---|
| `docker volume create volume-name` | Creates a named volume |
| `docker volume ls` | Lists available volumes |
| `docker volume inspect volume-name` | Displays volume details |
| `docker volume rm volume-name` | Removes a volume |
| `docker volume prune` | Removes unused anonymous volumes by default |
| `docker volume prune -a` | Removes unused volumes, including named volumes |

Example:

```bash
docker volume create application-data
docker volume ls
docker volume inspect application-data
```

**Important:** Docker does not normally remove a named volume when a container using it is removed. This helps protect persistent application data.

Before removing a volume, verify that it is no longer needed. Removing a volume permanently deletes the data stored in it.

---

## 4. Docker System Resource Management

Docker provides commands to inspect and clean up resources such as containers, images, networks, volumes, and build cache.

Over time, a Docker host can accumulate unused resources. This can consume disk space and make system administration more difficult.

### Check Docker Disk Usage

```bash
docker system df
```

This command displays Docker disk usage, including:

- Images
- Containers
- Local volumes
- Build cache

For more detailed information:

```bash
docker system df -v
```

The verbose output provides additional details about individual resources.

**Important:** These commands report Docker disk usage. They do not show general CPU usage, RAM usage, or complete hardware utilization.

### Remove Unused Docker Resources

```bash
docker system prune
```

By default, this removes:

- Stopped containers
- Networks not used by at least one container
- Dangling images
- Unused build cache

To include all unused images, not just dangling images:

```bash
docker system prune -a
```

To also include unused anonymous volumes:

```bash
docker system prune --volumes
```

To include all unused images and unused anonymous volumes:

```bash
docker system prune -a --volumes
```

For unused named volumes, use:

```bash
docker volume prune -a
```

**Important:** Pruning can permanently remove resources and data. Check which resources are no longer required before running cleanup commands on production systems.

### What Are Dangling Images?

A dangling image is an untagged image that is not associated with a repository name and tag.

For example, when an image is rebuilt and a tag is reassigned to the new image, the previous image can become untagged.

Dangling images are not simply older versions of images. An image with a valid version tag remains tagged even if it is older.

### List All Containers

```bash
docker ps -a
```

Display only container IDs:

```bash
docker ps -a -q
```

- `-a` displays all containers, including stopped containers.
- `-q` displays only container IDs.

### Stop a Container

```bash
docker stop container-name
```

Docker sends a termination signal and allows the container's main process time to shut down gracefully. If it does not stop within the configured timeout, Docker sends a kill signal.

### Forcefully Stop a Container

```bash
docker kill container-name
```

By default, this sends a `SIGKILL` signal to the container's main process.

**Difference:**

- `docker stop` gives the application an opportunity to shut down cleanly.
- `docker kill` terminates the process immediately by default.

For databases and other stateful applications, graceful shutdown is generally preferable.

---

## 5. Docker Network Creation

Docker supports custom networks that allow containers to communicate with one another.

Create a network:

```bash
docker network create network-one
```

List available networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect network-one
```

A custom Docker network is useful when multiple containers need to communicate within an application environment.

**Real-world scenario:** A web application may have separate frontend, backend, and database containers. Docker networks can provide connectivity between the required services without exposing every service directly to the outside world.

---

## 6. Docker System Events

Docker provides an event-monitoring command to observe activities performed by the Docker daemon.

```bash
docker system events
```

This command streams Docker events in real time.

Events can include activities such as:

- Container creation
- Container start
- Container stop
- Container deletion
- Image operations
- Network operations
- Volume operations

For example, when a container starts, the Docker daemon generates an event that can be observed through this command.

This is useful when troubleshooting unexpected container activity or understanding what is happening on a Docker host.

**Note:** By default, Docker returns up to the last 256 events when the command starts and then streams new events.

---

## 7. Running Jenkins Using Docker

Jenkins is an automation server commonly used to implement Continuous Integration and Continuous Delivery (CI/CD) pipelines.

Instead of installing Jenkins directly on an operating system, we can run Jenkins inside a Docker container.

This provides a consistent application environment and makes it easier to create or replace the Jenkins container.

### Pull the Jenkins Image

```bash
docker pull jenkins/jenkins:lts-jdk21
```

The image uses a Jenkins Long-Term Support release with Java 21.

### Create a Persistent Jenkins Volume

Jenkins stores important information under:

```text
/var/jenkins_home
```

This directory contains Jenkins configuration, jobs, plugins, credentials-related data, and other application information.

Create a Docker volume:

```bash
docker volume create jenkins-data
```

### Run the Jenkins Container

```bash
docker run -d \
  --name jenkins \
  --restart=on-failure \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins-data:/var/jenkins_home \
  jenkins/jenkins:lts-jdk21
```

Explanation:

| Option | Purpose |
|---|---|
| `-d` | Runs the container in detached mode |
| `--name jenkins` | Assigns the container name |
| `--restart=on-failure` | Restarts the container after a failure, subject to the restart policy |
| `-p 8080:8080` | Maps host port 8080 to container port 8080 |
| `-p 50000:50000` | Maps the commonly used inbound agent port |
| `-v jenkins-data:/var/jenkins_home` | Persists Jenkins data in a Docker volume |
| `jenkins/jenkins:lts-jdk21` | Specifies the Jenkins image |

Port `8080` is used to access the Jenkins web interface. Port `50000` is commonly used for inbound Jenkins agents and is not required just to access the web interface.

### Access Jenkins

Open a browser and navigate to:

```text
http://<EC2-PUBLIC-IP>:8080
```

For an EC2 deployment, the instance's security group must allow inbound traffic to port 8080 from a trusted IP address or network.

Avoid exposing the Jenkins administration interface to the entire internet.

### Retrieve the Initial Administrator Password

Run:

```bash
docker exec jenkins \
  cat /var/jenkins_home/secrets/initialAdminPassword
```

Copy the displayed password and enter it into the Jenkins setup page.

Then:

1. Unlock Jenkins.
2. Install the suggested plugins or select the required plugins.
3. Create the initial administrator account.
4. Complete the Jenkins setup.

### Why Use a Volume for Jenkins?

If Jenkins data is stored only in the container's writable layer, removing the container can result in losing the Jenkins configuration and job data.

By mounting `jenkins-data` at `/var/jenkins_home`, Jenkins data remains outside the container and can be reused when the container is replaced.

**Important:** The official Jenkins image does not automatically provide a complete Docker build environment. If Jenkins jobs need to execute Docker commands, additional Docker CLI and daemon access configuration is required. Giving a Jenkins container access to the host Docker socket has significant security implications and should be handled carefully.

---

## 8. Important Commands – Quick Reference

| Command | Purpose |
|---|---|
| `docker volume create NAME` | Creates a named volume |
| `docker volume ls` | Lists volumes |
| `docker volume inspect NAME` | Displays volume details |
| `docker volume rm NAME` | Removes a volume |
| `docker volume prune` | Removes unused anonymous volumes by default |
| `docker volume prune -a` | Removes unused named and anonymous volumes |
| `docker run --volumes-from CONTAINER IMAGE` | Shares volume mounts from another container |
| `docker system df` | Displays Docker disk usage |
| `docker system df -v` | Displays detailed Docker disk usage |
| `docker system prune` | Removes selected unused Docker resources |
| `docker system prune -a` | Also removes all unused images |
| `docker ps -a` | Lists all containers |
| `docker ps -a -q` | Displays all container IDs |
| `docker stop CONTAINER` | Gracefully stops a container |
| `docker kill CONTAINER` | Forcefully terminates a container by default |
| `docker network create NAME` | Creates a Docker network |
| `docker network ls` | Lists Docker networks |
| `docker network inspect NAME` | Displays network details |
| `docker system events` | Streams Docker daemon events |

---

## 9. Practical DevOps Understanding

Docker storage and resource management are important when maintaining containerized applications.

In a real-world deployment:

1. Application containers run using Docker images.
2. Persistent application data is stored in Docker volumes or external storage.
3. Bind mounts can provide access to host configuration files or application source code.
4. Multiple containers can share data when required.
5. Docker resource commands help identify disk usage and clean up unused resources.
6. Custom Docker networks provide communication between application containers.
7. Docker events can help investigate container and daemon activity.
8. Jenkins can run in a container, with its configuration and job data persisted through a Docker volume.

Understanding these concepts helps prevent accidental data loss, improves container lifecycle management, and supports more reliable DevOps workflows.

## 10. Key Takeaways

- Containers are replaceable, but important application data should persist independently.
- Docker volumes provide Docker-managed persistent storage.
- `VOLUME` in a Dockerfile declares a mount point; it does not create a specifically named volume.
- `--volumes-from` allows containers to reuse another container's volume mounts.
- Named volumes can be mounted using `-v` or `--mount`.
- Bind mounts connect an existing host directory to a container.
- `docker system df` helps inspect Docker disk usage.
- `docker system prune` removes selected unused resources, so cleanup commands must be used carefully.
- Docker networks allow containers to communicate.
- `docker system events` helps observe Docker daemon activity.
- Jenkins can run inside Docker, but its home directory should use persistent storage.
