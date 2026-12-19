# Day 11 – Dockerfile

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## Dockerfile

A **Dockerfile** is a text file that contains a set of instructions used to build a Docker image.

### Why do we use a Dockerfile?

- To automate the process of creating Docker images.
- To specify the application environment.
- To install required dependencies.
- To copy application files into the image.
- To define how the application should start.

## Difference Between Docker Image and Docker Container

### Docker Image

- It contains application code, dependencies and configuration.
- It is not running.
- It is created using a Dockerfile.
- Images are managed using `docker images`.
- Images are deleted using `docker rmi`.

### Docker Container

- It provides an environment to run the application.
- It can be running, stopped or paused.
- Containers are managed using `docker ps`.
- Containers are deleted using `docker rm`.

## Manually Deploy the Application on an EC2 Instance

### Step 1: Connect to the EC2 instance

Connect to your EC2 instance.

![Connect to EC2 instance](Day11_files/image001.png)

![EC2 connection](Day11_files/image002.png)

### Step 2: Navigate into the workshop-app directory

Move into the project directory and inspect its files.

![Navigate to workshop-app](Day11_files/image003.png)

![Project directory](Day11_files/image004.png)

### Step 3: Rename and inspect Dockerfile versions

Rename the existing Dockerfile:

```bash
mv dockerfile dockerfile-org
```

![Rename Dockerfile](Day11_files/image005.png)

### Step 4: Write the Dockerfile

1. Go to [Docker Hub](https://hub.docker.com/) and search for Maven.
2. Select the official Maven Docker image.
3. Find the Java 25 Alpine image tag.
4. Copy the tag and add `maven:` before it to form the base-image reference.

![Search for Maven on Docker Hub](Day11_files/image006.png)

![Select the official Maven image](Day11_files/image007.png)

![Find the Java 25 Alpine tag](Day11_files/image008.png)

The Dockerfile contains the following instructions:

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine

LABEL maintainer="Aashritha"

WORKDIR /App

COPY . .

RUN mvn clean package

RUN cp target/workshop-app.jar /App

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

## Explanation of Every Dockerfile Instruction

### 1. FROM

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine
```

- Selects the base image for the build.
- This image provides Maven and a Java 25 environment.
- Docker uses this image as the starting point for the custom image.

### 2. LABEL

```dockerfile
LABEL maintainer="Aashritha"
```

- Adds metadata to the Docker image.
- Specifies the maintainer's name as Aashritha.
- Helps identify who maintains the image.

### 3. WORKDIR

```dockerfile
WORKDIR /App
```

- Sets `/App` as the working directory inside the container.
- All subsequent commands execute relative to this directory.

### 4. COPY

```dockerfile
COPY . .
```

- Copies all files and folders from the project directory into the `/App` directory inside the image.
- Makes application files available during the build.

### 5. RUN

```dockerfile
RUN mvn clean package
```

- Executes the Maven build command.
- `clean` removes previous build files.
- `package` compiles the source code, runs applicable tests and creates a JAR file.

### 6. RUN

```dockerfile
RUN cp target/workshop-app.jar /App
```

- Copies the generated JAR file from the `target` folder.
- Places it in the `/App` directory.
- Makes it available for execution.

### 7. EXPOSE

```dockerfile
EXPOSE 8081
```

- Specifies port 8081 as the application's intended listening port.
- Documents the port used by the application.
- Does not automatically publish the port to the host machine.

### 8. ENTRYPOINT

```dockerfile
ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

- Defines the command executed when the container starts.
- Runs the Java application using the generated JAR file.
- Keeps the application running inside the container.

## Screenshots

![Dockerfile build / terminal screenshot](Day11_files/image009.png)

![Dockerfile / application screenshot](Day11_files/image010.png)

---

**Note:** The screenshot links above preserve the image paths referenced by the original `Day11.htm` file. Keep the `Day11_files` folder in the same repository location as this `README.md`, or update the image paths to match the folder name used in your repository.
