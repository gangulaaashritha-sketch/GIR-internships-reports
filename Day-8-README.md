# Day 8 – Spring Boot Application Deployment

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## Spring Boot Application

### Step 1: Check Maven version and install Maven

Check the Maven version and install Maven if it is not already installed. Also check the Git version.

![Check Maven and Git versions](Day-8_files/image001.png)

### Step 2: Clone your repository

Clone your GitHub repository.

![Clone repository](Day-8_files/image002.png)

### Step 3: Build the application

Build the Spring Boot application.

![Build application](Day-8_files/image003.png)

### Step 4: Run the application

Run the application in the foreground:

```bash
java -jar worshop_app.jar
```

![Run application](Day-8_files/image004.png)

### Step 5: Open the application in a browser

Open the following address in your browser, replacing `<MAIN_SERVER_IP>` with your server's public IP address:

```text
http://<MAIN_SERVER_IP>:8081
```

![Course Registration Portal](Day-8_files/image005.png)

## Task: Display Name and Student ID Below the Course Registration Portal

### Step 1: Modify the code in your Git repository

Open your Git repository, navigate to the `src` folder, and modify the application code to display your name and student ID below the Course Registration Portal heading.

![Modify source code](Day-8_files/image006.png)

### Step 2: Stop the previous application

Stop the previously running application before starting the updated build.

![Stop previous application](Day-8_files/image007.png)

### Step 3: Run the application again

Start the application again after making the changes.

![Run updated application](Day-8_files/image008.png)

### Modified Application

The updated application displays the name and student ID below the Course Registration Portal heading.

![Modified Course Registration Portal](Day-8_files/image009.png)
