# SonarQube – Static Application Security Testing (SAST)

**Name:** Gangula Aashritha  
**Student ID:** STU-00039  
**Day:** 13

## Introduction

**SAST (Static Application Security Testing):** Testing application source code without executing the application.

**DAST (Dynamic Application Security Testing):** Testing an application while it is running.

SonarQube is used for continuous inspection of code to detect issues, vulnerabilities, and weaknesses. It performs static code analysis.

## Features of SonarQube

- Security
- Reliability
- Maintainability
- Duplicate code detection
- Security hotspots that require immediate attention or human review
- Code coverage

## Prerequisites

- M7i-flex large instance
- 4 GB RAM
- 20 GB storage
- Port 9000

## Steps to Set Up and Use SonarQube

### Step 1: Find the official SonarQube Docker image

Search for SonarQube in Docker Hub and select the official Community image.

![SonarQube Docker image](Day13_files/image001.png)

### Step 2: Run the SonarQube container

Run this command in the terminal connected to the EC2 instance:

```bash
docker run --name sonarqube-custom -p 9000:9000 sonarqube:community
```

![Run SonarQube container](Day13_files/image002.png)

![SonarQube container startup](Day13_files/image003.png)

![SonarQube startup output](Day13_files/image004.png)

### Step 3: Check the running container

```bash
docker ps
```

![Check containers](Day13_files/image005.png)

### Step 4: Open SonarQube in a browser

Replace `<server-ip>` with the EC2 instance's public IP address:

```text
http://<server-ip>:9000
```

![SonarQube login page](Day13_files/image006.png)

For the initial login, use:

```text
Username: admin
Password: admin
```

### Step 5: Create a new password

After the first login, create your own password.

### Step 6: Generate a SonarQube token

Generate a token in SonarQube by providing a name, user type, and expiration date.

![Generate SonarQube token](Day13_files/image007.png)

### Step 7: Set the token and host URL in Ubuntu

Configure the SonarQube token and host URL as environment variables in the Ubuntu terminal.

![Configure SonarQube token and host URL](Day13_files/image008.png)

### Step 8: Run SonarQube analysis on the workshop application

Go inside the `workshop-app` directory and run:

```bash
mvn -B clean verify sonar:sonar \
  -Dsonar.projectKey=workshop-app \
  -Dsonar.projectName=workshop-app \
  -Dsonar.host.url=$SONAR_HOST_URL \
  -Dsonar.token=$SONAR_TOKEN
```

![Run Maven SonarQube analysis](Day13_files/image009.png)

### Step 9: Open the project in SonarQube

Open SonarQube in the browser and go to **Projects**.

![SonarQube projects page](Day13_files/image010.png)

### Step 10: View the issues

Open the project and click **Issues** to view the vulnerabilities and other code issues detected by the analysis.

![SonarQube issues](Day13_files/image011.png)

### Step 11: Inspect and fix an issue

Click an issue to view the exact source-code line and its explanation. Update the code to resolve the issue.

![Issue details and source-code location](Day13_files/image012.png)

### Step 12: Resolve the reported issues

Fix the reported issues and run the analysis again to check the updated results.

![SonarQube issue resolution](Day13_files/image013.png)

## Summary

SonarQube helps inspect source code for security, reliability, and maintainability issues. In this exercise, SonarQube was started using Docker, connected to the `workshop-app` Maven project using a generated token, and used to identify and resolve code issues.
