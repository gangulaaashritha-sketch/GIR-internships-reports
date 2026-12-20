# Docker Hub – Pushing and Managing Docker Images

**Name:** Gangula Aashritha  
**Student ID:** STU-00039  
**Day:** 12

## Step 1: Connect to the EC2 Instance and Check Docker Images

Run the following command to list the Docker images available on the EC2 instance:

```bash
docker images
```

![Step 1 - Check Docker images](Day12_files/image001.png)

## Step 2: Log in to Docker Hub

Log in using your Docker Hub username:

```bash
docker login -u <username>
```

![Step 2 - Docker Hub login](Day12_files/image002.png)

## Step 3: Tag the Docker Image

Tag the local image with your Docker Hub username and repository name:

```bash
docker tag <local-image>:<tag> <username>/workshop-app:<tag>
```

![Step 3 - Tag the image](Day12_files/image003.png)

## Step 4: Push the Image to Docker Hub

Push the tagged image to your Docker Hub repository:

```bash
docker push <username>/workshop-app:<tag>
```

![Step 4 - Push the image](Day12_files/image004.png)

## Step 5: Verify the Image on Docker Hub

Open Docker Hub and check that the image has been uploaded to your repository.

![Step 5 - Verify the image on Docker Hub](Day12_files/image005.png)

## Step 6: Delete the Local Docker Image

Remove the tagged image from the local EC2 instance:

```bash
docker rmi <username>/workshop-app:<tag>
```

![Step 6 - Delete the Docker image](Day12_files/image006.png)

## Step 7: Check the Available Docker Images

Run the command below to verify the images remaining on the instance:

```bash
docker images
```

![Step 7 - Verify local images](Day12_files/image007.png)

## Common Docker Commands

| Command | Purpose |
|---|---|
| `sudo apt install docker.io -y` | Install Docker on Ubuntu. |
| `sudo usermod -aG docker ubuntu` | Add the `ubuntu` user to the Docker group. Log out and back in for the group change to take effect. |
| `docker build -t <image-name>:<tag> .` | Build a Docker image from the current directory. |
| `docker run -d -p <host-port>:<container-port> <image-name>` | Run a container in detached mode with port mapping. |
| `docker images` | List local Docker images. |
| `docker ps -a` | List all containers, including stopped containers. |
| `docker logs <container-id>` | Display a container's logs. |
| `docker stop <container-id>` | Stop a running container. |
| `docker start <container-id>` | Start a stopped container. |
| `docker rm <container-id>` | Remove a stopped container. |
| `docker rmi <image-name>:<tag>` | Remove a local image. |
| `docker exec -it <container-id> <command>` | Run a command inside a running container. |
| `docker rm $(docker ps -aq)` | Remove all stopped containers (and any containers that can be removed). |
| `docker rmi $(docker images -q)` | Remove all local images that are not in use. |
| `docker login -u <username>` | Log in to Docker Hub. |
| `docker tag <image-name>:<tag> <username>/<repository>:<tag>` | Tag an image for a Docker Hub repository. |
| `docker push <username>/<repository>:<tag>` | Push an image to Docker Hub. |
| `docker pull <username>/<repository>:<tag>` | Download an image from Docker Hub. |

---

**Note:** Keep the `Day12_files` image folder in the same GitHub repository as this `README.md` file. The folder must contain `image001.png` through `image007.png` for the screenshots to display correctly.
