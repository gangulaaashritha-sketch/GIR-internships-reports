# DAY 10 -- Docker

**Name:** Gangula Aashritha\
**Student ID:** STU-00039

## 1. Container

A container is a lightweight, standalone, executable software package.

An executable software package packs application code and the required
components into a package that can be run.

## 2. Docker

Docker is a platform tool that uses containerization technology to
automate the deployment and scaling of applications.

Docker is used to package applications into containers.

## 3. Difference Between Docker and Virtual Machine

### Docker

-   It is a software tool that manages containers.
-   Containers are platform independent.
-   It provides operating-system-level virtualization.

### Virtual Machine

-   Each virtual machine has dedicated virtual hardware resources.
-   Each virtual machine has its own guest operating system.
-   Virtual machines use resources allocated by the host machine.

## 4. Docker Image

A Docker image is a read-only template used to create containers. It
contains the application and the components required to run it.

## 5. Docker Architecture

Docker uses a client-server architecture that allows developers to
build, run, and manage applications inside containers.

Docker mainly consists of three components:

### 5.1 Docker Client

-   It is the interface through which users interact with Docker.
-   Users execute Docker commands through the terminal.
-   It communicates with the Docker Daemon using the REST API.

Examples of Docker commands:

``` bash
docker build
docker pull
docker run
docker ps
```

### 5.2 Docker Host (Docker Daemon)

-   **Docker Daemon (`dockerd`):** Manages Docker images, containers,
    networks, and volumes.
-   **Docker Images:** Read-only templates used to create containers.
-   **Docker Containers:** Instances created from Docker images; they
    run applications.
-   **Docker Networks:** Allow containers to communicate with each
    other.
-   **Docker Volumes:** Used to store persistent data.

### 5.3 Docker Registry (Docker Hub)

-   A registry is used to store and distribute Docker images.
-   Developers can download images and upload their own images.
-   Docker Hub is a popular public Docker registry.

## 6. Docker Life Cycle

### Step 1: Write a Dockerfile

The developer creates a Dockerfile containing instructions to build the
application image.

### Step 2: Build a Docker Image

Build an image using the Dockerfile. The image is not a running
application or container.

``` bash
docker build -t workshop-app:v3 .
```

### Step 3: Check the Docker Image

Verify whether the image was created successfully.

``` bash
docker images
```

### Step 4: Create and Run a Container

Create a container using the Docker image, then start it. The
`docker run` command creates and starts a container in one step.

``` bash
docker run workshop-app:v3
```

## 7. Installing Docker on an Ubuntu EC2 Instance

### Step 1: Connect to the EC2 Instance

Connect to your Ubuntu EC2 instance.

### Step 2: Check Whether Docker Is Installed

``` bash
docker -v
```

This command displays the installed Docker CLI version if Docker is
already installed.

### Step 3: Install Docker

``` bash
sudo apt install docker.io -y
```

Explanation: - `sudo` -- Runs the command with administrator
privileges. - `apt install` -- Installs a package. - `docker.io` --
Docker package available in Ubuntu repositories. - `-y` -- Automatically
confirms the installation.

### Step 4: Test Docker

``` bash
sudo docker run hello-world
```

This runs the `hello-world` test image to check that Docker can run a
container.

### Step 5: Add a User to the Docker Group

``` bash
sudo usermod -aG docker ubuntu
```

This adds the `ubuntu` user to the Docker group so the user can run
Docker commands without `sudo`.

Explanation: - `sudo` -- Runs the command with administrator
privileges. - `usermod` -- Modifies an existing user account. - `-a` --
Adds the user to an additional group. - `-G` -- Specifies the group. -
`docker` -- Docker group. - `ubuntu` -- Username.

To apply the new group membership, log out and log in again, or run:

``` bash
newgrp docker
```

> **Security note:** Membership in the Docker group grants privileges
> equivalent to root access on the host.

## 8. Building and Running the Workshop Application

### Step 6: Build a Docker Image

Build an image from the Dockerfile and give it a name and tag.

``` bash
docker build -t workshop-app:v3 .
```

### Step 7: Verify the Image

``` bash
docker images
```

### Step 8: Create and Run the Container

``` bash
docker run workshop-app:v3
```

To run it in detached mode with a name and port mapping:

``` bash
docker run -d --name workshop-container -p 8081:8081 workshop-app:v3
```

### Step 9: Check All Containers

``` bash
docker ps -a
```

-   `docker ps` lists running containers.
-   `docker ps -a` lists all containers, including stopped containers.

## 9. Port Mapping

Port mapping connects a port on the host machine (Ubuntu) to a port
inside the Docker container.

The Spring Boot application in this workshop runs on port **8081 inside
the container**. Port mapping allows the application to be accessed
through the host machine.

``` bash
docker run -d --name workshop-container -p 8081:8081 workshop-app:v3
```

In `-p 8081:8081`: - First `8081` -- Host machine port. - Second `8081`
-- Container port.

Open the application in a browser:

``` text
http://localhost:8081
```

If the browser is running on a different computer, use the EC2
instance's public address and ensure the required inbound port is
allowed in its security group.

## 10. Deleting a Docker Image

First, check the containers:

``` bash
docker ps -a
```

Stop and remove any container that uses the image:

``` bash
docker stop workshop-container
docker rm workshop-container
```

Then remove the image:

``` bash
docker rmi workshop-app:v3
```

Verify that the image has been deleted:

``` bash
docker images
```

> **Note:** A Docker image cannot normally be removed while a container
> that uses it still exists. Remove the associated container first.

## 11. Important Docker Commands

  -------------------------------------------------------------------------
  Command                               Purpose
  ------------------------------------- -----------------------------------
  `docker -v`                           Displays the Docker CLI version

  `docker run hello-world`              Tests Docker by running a test
                                        container

  `docker build -t workshop-app:v3 .`   Builds an image from the Dockerfile

  `docker images`                       Lists Docker images

  `docker run workshop-app:v3`          Creates and starts a container

  `docker ps`                           Lists running containers

  `docker ps -a`                        Lists all containers

  `docker stop workshop-container`      Stops a running container

  `docker rm workshop-container`        Removes a container

  `docker rmi workshop-app:v3`          Removes a Docker image
  -------------------------------------------------------------------------

## 12. Summary

The basic Docker workflow is:

``` text
Dockerfile
    ↓
Build Docker Image
    ↓
Check Image
    ↓
Create and Run Container
    ↓
Access the Application (using port mapping, if needed)
    ↓
Stop and Remove Container
    ↓
Remove Image (when no longer needed)
```
