````markdown
# 🐳 Docker Commands Cheat Sheet

A complete list of essential **Docker commands** for daily development, deployment, and troubleshooting — neatly categorized for quick reference.

---

## 🖼️ IMAGES

### 🔍 List All Local Images
```bash
docker images
````

### 🗑️ Delete an Image

```bash
docker rmi <image_name>
```

### 🧹 Remove Unused Images

```bash
docker image prune
```

### 🏗️ Build an Image from a Dockerfile

```bash
docker build -t <image_name>:<version> .
```

> `version` is optional

#### Build without cache

```bash
docker build -t <image_name>:<version> . --no-cache
```

---

## 📦 CONTAINERS

### 📋 List All Local Containers (Running & Stopped)

```bash
docker ps -a
```

### ▶️ List All Running Containers

```bash
docker ps
```

### 🚀 Create & Run a New Container

```bash
docker run <image_name>
```

> If the image isn’t available locally, Docker will pull it from DockerHub.

### 🧭 Run Container in Background (Detached Mode)

```bash
docker run -d <image_name>
```

### 🏷️ Run Container with a Custom Name

```bash
docker run --name <container_name> <image_name>
```

### 🔌 Port Binding in Container

```bash
docker run -p <host_port>:<container_port> <image_name>
```

### 🌱 Set Environment Variables in a Container

```bash
docker run -e <var_name>=<var_value> <image_name>
```

### 🔄 Start or Stop an Existing Container

```bash
docker start <container_name_or_id>
docker stop <container_name_or_id>
```

### ♻️ Restart a Container

```bash
docker restart <container_name_or_id>
```

### 🔍 Inspect a Running Container

```bash
docker inspect <container_name_or_id>
```

### 🗑️ Delete a Container

```bash
docker rm <container_name_or_id>
```

### 💣 Remove All Stopped Containers

```bash
docker container prune
```

---

## 🧰 TROUBLESHOOTING

### 📜 Fetch Logs of a Container

```bash
docker logs <container_name_or_id>
```

### 💻 Open Shell Inside a Running Container

```bash
docker exec -it <container_name_or_id> /bin/bash
# or
docker exec -it <container_name_or_id> sh
```

### 🧩 Attach to a Running Container

```bash
docker attach <container_name_or_id>
```

### 📤 Copy Files from Container to Host

```bash
docker cp <container_name_or_id>:<path_in_container> <path_on_host>
```

---

## ☁️ DOCKER HUB

### ⬇️ Pull an Image from DockerHub

```bash
docker pull <image_name>
```

### ⬆️ Publish an Image to DockerHub

```bash
docker push <username>/<image_name>
```

### 🔐 Login / Logout from DockerHub

```bash
docker login -u <username>
docker logout
```

### 🔎 Search for an Image on DockerHub

```bash
docker search <image_name>
```

---

## 💾 VOLUMES

### 📋 List All Volumes

```bash
docker volume ls
```

### ➕ Create a Named Volume

```bash
docker volume create <volume_name>
```

### 🗑️ Delete a Named Volume

```bash
docker volume rm <volume_name>
```

### 🧱 Mount a Named Volume with a Running Container

```bash
docker run --volume <volume_name>:<mount_path> <image_name>
# or using --mount
docker run --mount type=volume,src=<volume_name>,dst=<mount_path> <image_name>
```

### 🕳️ Mount an Anonymous Volume

```bash
docker run --volume <mount_path> <image_name>
```

### 🔗 Create a Bind Mount (Host ↔ Container)

```bash
docker run --volume <host_path>:<container_path> <image_name>
# or using --mount
docker run --mount type=bind,src=<host_path>,dst=<container_path> <image_name>
```

### 🧹 Remove Unused Local Volumes

```bash
docker volume prune
```

---

## 🌐 NETWORK

### 📋 List All Networks

```bash
docker network ls
```

### ➕ Create a Network

```bash
docker network create <network_name>
```

### 🗑️ Remove a Network

```bash
docker network rm <network_name>
```

### 🧹 Remove All Unused Networks

```bash
docker network prune
```

---

## 🧩 SYSTEM CLEANUP

### 🧹 Remove Everything Unused (Images, Containers, Volumes, Networks)

```bash
docker system prune
```

> Add `-a` to also remove unused images.

---

## 📦 IMAGE EXPORT / IMPORT

### 💾 Save an Image as a Tar File

```bash
docker save -o <filename>.tar <image_name>
```

### 📥 Load an Image from a Tar File

```bash
docker load -i <filename>.tar
```

---

## 🧮 STATS & INFO

### 📈 Show Running Container Stats (CPU, Memory, Network)

```bash
docker stats
```

### 🧠 Show Docker System Information

```bash
docker info
```

---

## ⚙️ DOCKER COMPOSE (BONUS)

### 🚀 Start Services

```bash
docker-compose up
```

### 🧭 Start in Detached Mode

```bash
docker-compose up -d
```

### 🛑 Stop Services

```bash
docker-compose down
```

### 🔄 Rebuild Containers

```bash
docker-compose up --build
```

---

## 🧭 Useful Shortcuts

| Task                        | Command                          |
| --------------------------- | -------------------------------- |
| Stop all running containers | `docker stop $(docker ps -q)`    |
| Remove all containers       | `docker rm $(docker ps -a -q)`   |
| Remove all images           | `docker rmi $(docker images -q)` |
| Remove everything           | `docker system prune -a`         |

---
