# Docker Fundamentals and Docker Run

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## DAY-10

## 1. Container

A container is a lightweight, standalone, executable software package.

**Executable software package:** It packages application code into executable form.

## 2. Docker

Docker is a platform tool that uses containerization technology to automate the deployment and scaling of applications.

Docker is used to package applications into containers.

## 3. Differences Between Docker and Virtual Machine

### Docker
- It is a software tool that manages containers.
- Containers are platform independent.
- It is a form of OS-level virtualization.

### Virtual Machine
- Each virtual machine has dedicated IP resources.
- It has a guest operating system.
- It uses shared resources.

## 4. Docker Image

A Docker image is an executable file/package that is ready to run. It is a read-only template used to create containers.

## 5. Docker Architecture

Docker follows a **client-server architecture** that allows developers to build, run, and manage applications inside containers.

Docker mainly consists of three components:

### 5.1 Docker Client
- It is the interface through which users interact with Docker.
- Users execute Docker commands through the terminal.
- It communicates with the Docker Daemon using the REST API.

Common Docker commands:
```bash
docker build
docker pull
docker run
docker ps
```

### 5.2 Docker Host (Docker Daemon)

- **Docker Daemon (`dockerd`):** Responsible for managing Docker images, containers, networks, and volumes.
- **Docker Images:** Read-only templates used to create containers.
- **Docker Containers:** Running instances of Docker images.
- **Docker Networks:** Allow containers to communicate with each other.
- **Docker Volumes:** Used to store persistent data.

### 5.3 Docker Registry (Docker Hub)
- A registry is used to store and distribute Docker images.
- Developers can download images and upload their own images.
- Docker Hub is a popular public Docker registry.

## 6. Life Cycle of Docker

1. **Write Dockerfile:** The developer creates a Dockerfile containing instructions to build the application image.
2. **Build Docker Image:** Build an image using the Dockerfile. This image is not running yet.
3. **Check Docker Image:** Verify whether the image was created successfully.
4. **Create Container:** Create and run a container using the Docker image.

## 7. Installing Docker

### Step 1: Connect to your EC2 instance

Connect to your EC2 instance.

### Step 2: Check whether Docker is already installed

```bash
docker -v
```

This command displays the installed Docker version.

![Checking Docker version](Day10_files/image001.png)

### Step 3: Install Docker

```bash
sudo apt install docker.io -y
```

**Command explanation:**
- `sudo` – Runs the command with administrator privileges.
- `apt install` – Installs a package.
- `docker.io` – Docker package available in Ubuntu repositories.
- `-y` – Automatically confirms the installation.

![Installing Docker](Day10_files/image002.png)

### Step 4: Test Docker

Run the following command:

```bash
docker run hello-world
```

![Running hello-world container](Day10_files/image003.png)

### Step 5: Add the Ubuntu user to the Docker group

```bash
sudo usermod -aG docker ubuntu
```

This adds the `ubuntu` user to the Docker group so that the user can execute Docker commands without typing `sudo`.

**Command explanation:**
- `sudo` – Runs with administrator privileges.
- `usermod` – Modifies an existing user account.
- `-a` – Adds the user to an additional group.
- `-G` – Specifies the group.
- `docker` – Docker group.
- `ubuntu` – Username.

![Adding user to Docker group](Day10_files/image004.png)

### Step 6: Build a Docker image

Build a Docker image from the Dockerfile and give it a name and tag.

```bash
docker build -t workshop-app:v3 .
```

![Building Docker image](Day10_files/image005.png)

![Docker build output](Day10_files/image006.png)

### Step 7: Verify Docker images

```bash
docker images
```

![Listing Docker images](Day10_files/image007.png)

### Step 8: Build and run the container

Run the image as a container.

![Running the Docker container](Day10_files/image008.png)

### Step 9: Check all containers

```bash
docker ps -a
```

This command lists all containers, including stopped containers.

![Listing all containers](Day10_files/image009.png)

### Step 10: Port Mapping

**Port mapping** is used to connect a port on the host machine (Ubuntu) to a port inside the Docker container.

The Spring Boot application is running on **port 8081 inside the container**. Your browser accesses applications through the host machine. Port mapping creates a connection between them.

```bash
docker run -d --name workshop-container -p 8081:8081 workshop-app:v3
```

![Docker port mapping command](Day10_files/image010.png)

### Step 11: Check running containers

![Checking running containers](Day10_files/image011.png)

### Step 12: Open the application in the browser

Open the application using the host machine's IP address and mapped port.

![Application running in browser](Day10_files/image012.png)

## 8. Deleting a Docker Image

Use the following command to remove the image:

```bash
docker rmi workshop-app:v3
```

![Deleting Docker image](Day10_files/image013.png)

![Docker image deletion output](Day10_files/image014.png)
