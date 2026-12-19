# Docker Fundamentals and Docker Run

**Name:** Gangula Aashritha  
**Student ID:** STU-00039  
**Day:** 10

## 1. Container

A container is a lightweight, standalone, executable software package.

**Executable software package:** It packs application code into executable code.

## 2. Docker

Docker is a platform tool that uses containerization technology to automate the deployment and scaling of applications.

Docker is used to package applications into containers.

## 3. Differences Between Docker and Virtual Machine

### Docker
- It is a software tool that manages containers.
- Containers are platform independent.
- It is OS-level virtualization.

### Virtual Machine
- Each virtual machine has dedicated IP resources.
- There is no separate OS.
- It has a guest OS.
- It uses shared resources.

## 4. Docker Image

A Docker image is an executable file that is ready to run.

## 5. Docker Architecture

Docker architecture is a client-server architecture that allows developers to build, run, and manage applications inside containers.

Docker mainly consists of three components:

### 1. Docker Client
- It is the interface through which users interact with Docker.
- Users execute Docker commands through the terminal.
- It communicates with the Docker Daemon using REST API.

Examples of Docker commands:
```bash
docker build
docker pull
docker run
docker ps
```

### 2. Docker Host (Docker Daemon)

- **Docker Daemon (`dockerd`):** Responsible for managing Docker images, containers, networks, and volumes.
- **Docker Images:** Read-only templates used to create containers.
- **Docker Containers:** Running instances of Docker images.
- **Docker Networks:** Allow containers to communicate with each other.
- **Docker Volumes:** Used to store persistent data.

### 3. Docker Registry (Docker Hub)
- A registry is used to store and distribute Docker images.
- Developers can download images and upload their own images.
- Docker Hub is a popular public Docker registry.

## 6. Life Cycle of Docker

**Step 1: Write Dockerfile**

The developer creates a Dockerfile containing instructions to build the application image.

**Step 2: Build Docker Image**

Build an image using the Dockerfile. This image is not live.

**Step 3: Check Docker Image**

Verify whether the image is created successfully. Run the image to make it live.

**Step 4: Create Container**

Create a container using the Docker image.

## 7. Installing Docker

**Step 1:** Connect to your EC2 instance.

**Step 2:** Check whether Docker is already installed.

```bash
docker -v
```

This command gives the version of the already installed Docker.

![Check Docker version](./images/image001.png)

**Step 3:** Install Docker.

```bash
sudo apt install docker.io -y
```

Explanation:
- `sudo` – Runs the command with administrator privileges.
- `apt install` – Installs a package.
- `docker.io` – Docker package available in Ubuntu repositories.
- `-y` – Automatically confirms installation.

![Install Docker](./images/image002.png)

**Step 4:** Test Docker.

```bash
docker run hello-world
```

![Test Docker](./images/image003.png)

**Step 5:** Add the Ubuntu user to the Docker group.

```bash
sudo usermod -aG docker ubuntu
```

This adds the `ubuntu` user to the Docker group so that the user can execute Docker commands without typing `sudo`.

Explanation:
- `sudo` – Runs with administrator privileges.
- `usermod` – Modifies an existing user account.
- `-a` – Adds the user to an additional group.
- `-G` – Specifies the group.
- `docker` – Docker group.
- `ubuntu` – Username.

![Add user to Docker group](./images/image004.png)

## 8. Building a Docker Image

**Step 6:** Build a Docker image from a Dockerfile and give it a name and tag.

```bash
docker build -t workshop-app:v3 .
```

![Build Docker image](./images/image005.png)

![Docker image build output](./images/image006.png)

**Step 7:** Verify the images.

```bash
docker images
```

![List Docker images](./images/image007.png)

## 9. Creating and Checking a Container

**Step 8:** Create and run a container using the Docker image.

![Create container](./images/image008.png)

**Step 9:** Check all containers.

```bash
docker ps -a
```

![List all containers](./images/image009.png)

## 10. Port Mapping

Port mapping is used to connect a port on your host machine (Ubuntu) to a port inside the Docker container.

Your Spring Boot application is running on **port 8081 inside the container**.

Your browser accesses applications through your host machine. Port mapping creates a connection between them.

Run the following command:

```bash
docker run -d --name workshop-container -p 8081:8081 workshop-app:v3
```

![Run container with port mapping](./images/image010.png)

## 11. Check Running Containers

Check the running containers:

```bash
docker ps
```

![Check running containers](./images/image011.png)

## 12. Open the Application in a Browser

Open the application in your browser using the host address and mapped port.

![Application in browser](./images/image012.png)

## 13. Deleting a Docker Image

To delete an image, first stop and remove any container that is using it. Then remove the image.

```bash
docker rmi workshop-app:v3
```

![Delete Docker image](./images/image013.png)

![Docker image deletion output](./images/image014.png)

---

## Summary of Docker Commands

| Command | Purpose |
|---|---|
| `docker -v` | Check Docker version |
| `sudo apt install docker.io -y` | Install Docker |
| `docker run hello-world` | Test Docker installation |
| `sudo usermod -aG docker ubuntu` | Add the Ubuntu user to the Docker group |
| `docker build -t workshop-app:v3 .` | Build a Docker image |
| `docker images` | List Docker images |
| `docker ps -a` | List all containers |
| `docker ps` | List running containers |
| `docker run -d --name workshop-container -p 8081:8081 workshop-app:v3` | Run a container with port mapping |
| `docker rmi workshop-app:v3` | Remove a Docker image |
