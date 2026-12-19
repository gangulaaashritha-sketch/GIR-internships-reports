# Docker Fundamentals and Docker Run

**Name:** Gangula Aashritha  
**Student ID:** STU-00039  
**Day:** 10

---

## 1. Container

A container is a lightweight, standalone, executable software package. It packages application code and the required components so that the application can run.

## 2. Docker

Docker is a platform tool that uses containerization to automate the deployment and management of applications.

Docker is used to package applications into containers.

## 3. Difference Between Docker and Virtual Machines

### Docker
- Docker is a software tool that manages containers.
- Containers are platform independent.
- Docker provides operating-system-level virtualization.

### Virtual Machine
- Each virtual machine has dedicated virtual resources.
- A virtual machine has a guest operating system.
- Virtual machines use shared physical resources.

## 4. Docker Image

A Docker image is a read-only template used to create containers. It contains the application and the required files and dependencies.

## 5. Docker Architecture

Docker follows a client-server architecture that allows developers to build, run, and manage applications inside containers.

Docker mainly consists of three components:

### 5.1 Docker Client
- It is the interface through which users interact with Docker.
- Users execute Docker commands through the terminal.
- It communicates with the Docker Daemon using a REST API.

Examples of Docker commands:
```bash
docker build
docker pull
docker run
docker ps
```

### 5.2 Docker Host (Docker Daemon)
The Docker Daemon (`dockerd`) is responsible for managing Docker images, containers, networks, and volumes.

- **Docker Images:** Read-only templates used to create containers.
- **Docker Containers:** Running instances of Docker images.
- **Docker Networks:** Allow containers to communicate with each other.
- **Docker Volumes:** Used to store persistent data.

### 5.3 Docker Registry (Docker Hub)
- A registry is used to store and distribute Docker images.
- Developers can download images and upload their own images.
- Docker Hub is a popular public Docker registry.

## 6. Docker Life Cycle

1. **Write a Dockerfile:** The developer creates a Dockerfile containing instructions to build the application image.
2. **Build a Docker image:** Build an image using the Dockerfile. The image is not a running application.
3. **Check the Docker image:** Verify that the image was created successfully.
4. **Create a container:** Create and run a container using the Docker image.

## 7. Installing Docker on an EC2 Instance

### Step 1: Connect to the EC2 instance

Connect to your EC2 instance.

### Step 2: Check whether Docker is installed

```bash
docker -v
```

This command displays the installed Docker version.

![Checking Docker version](./images/image001.png)

### Step 3: Install Docker

```bash
sudo apt install docker.io -y
```

- `sudo` – Runs the command with administrator privileges.
- `apt install` – Installs a package.
- `docker.io` – Docker package available in Ubuntu repositories.
- `-y` – Automatically confirms the installation.

![Installing Docker](./images/image002.png)

### Step 4: Test Docker

```bash
docker run hello-world
```

This command runs the Docker Hello World test image to check whether Docker is working.

![Testing Docker](./images/image003.png)

### Step 5: Add the user to the Docker group

```bash
sudo usermod -aG docker ubuntu
```

This adds the `ubuntu` user to the Docker group so that the user can execute Docker commands without typing `sudo` after starting a new login session.

- `sudo` – Runs with administrator privileges.
- `usermod` – Modifies an existing user account.
- `-a` – Adds the user to an additional group.
- `-G` – Specifies the group.
- `docker` – Docker group.
- `ubuntu` – Username.

![Adding user to Docker group](./images/image004.png)

## 8. Build a Docker Image

Build a Docker image from the Dockerfile and give it a name and tag.

```bash
docker build -t workshop-app:v3 .
```

- `docker build` – Builds an image from a Dockerfile.
- `-t workshop-app:v3` – Gives the image the name `workshop-app` and tag `v3`.
- `.` – Uses the current directory as the build context.

![Building Docker image](./images/image005.png)

![Docker image build output](./images/image006.png)

### Verify the Docker image

```bash
docker images
```

This command displays the Docker images available on the system.

![Checking Docker images](./images/image007.png)

## 9. Create and Check a Container

Create a container using the Docker image.

![Creating a Docker container](./images/image008.png)

To check all containers, including stopped containers, use:

```bash
docker ps -a
```

![Checking containers](./images/image009.png)

## 10. Docker Port Mapping

Port mapping connects a port on the host machine (Ubuntu) to a port inside the Docker container.

The Spring Boot application is running on port `8081` inside the container. Port mapping makes it accessible through the host machine.

```bash
docker run -d --name workshop-container -p 8081:8081 workshop-app:v3
```

- `-d` – Runs the container in detached mode.
- `--name workshop-container` – Assigns a name to the container.
- `-p 8081:8081` – Maps host port `8081` to container port `8081`.
- `workshop-app:v3` – Specifies the image to run.

![Running container with port mapping](./images/image010.png)

### Check running containers

```bash
docker ps
```

This command displays currently running containers.

![Checking running containers](./images/image011.png)

### Open the application in a browser

Open the EC2 instance's public IP address with port `8081` in the browser, making sure the EC2 security group allows the required inbound traffic.

![Application running in browser](./images/image012.png)

## 11. Delete a Docker Image

To delete an image, first stop and remove any container that is using it. Then run:

```bash
docker rmi workshop-app:v3
```

This command removes the Docker image named `workshop-app` with tag `v3`.

![Deleting Docker image](./images/image013.png)

![Docker image deletion output](./images/image014.png)

---

## Summary of Important Docker Commands

| Command | Purpose |
|---|---|
| `docker -v` | Check Docker version |
| `sudo apt install docker.io -y` | Install Docker |
| `docker run hello-world` | Test Docker |
| `docker build -t workshop-app:v3 .` | Build a Docker image |
| `docker images` | List Docker images |
| `docker run` | Create and start a container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker rmi workshop-app:v3` | Remove a Docker image |

