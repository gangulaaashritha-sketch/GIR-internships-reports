# Day 26 – Nexus Repository Manager and Jenkins Integration

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## 1. Introduction to Nexus

Nexus Repository Manager is an artifact repository manager used to store and manage software components and build artifacts.

It can store JAR files, WAR files, Docker images, and other packages. It also helps manage dependencies and allows development teams to share build artifacts.

Nexus can be integrated with Jenkins to automate the process of building and deploying applications. Release and snapshot repositories are used to store different versions of artifacts.

## 2. Installing and Configuring Nexus on an EC2 Instance

### Step 1: Connect to the EC2 instance

Connect to the EC2 instance through SSH and move to the `/opt` directory. This directory is commonly used for optional third-party application software.

![Connecting to EC2 and moving to the opt directory](Day26_files/image001.png)

### Step 2: Download the Nexus archive

Download the Nexus Repository Manager archive.

![Downloading Nexus](Day26_files/image002.png)

### Step 3: Verify the download

Check that the Nexus archive has been downloaded successfully.

![Checking the downloaded archive](Day26_files/image003.png)

### Step 4: Extract the archive

Extract the downloaded `.tar.gz` package.

![Extracting the Nexus archive](Day26_files/image004.png)

### Step 5: Rename the extracted directory

Rename the extracted Nexus directory to make it easier to access.

![Renaming the Nexus directory](Day26_files/image005.png)

### Step 6: Create a Nexus service user

Create a dedicated operating-system user for Nexus, assign the required ownership and configure Nexus to run under that user.

![Creating the Nexus service user](Day26_files/image006.png)

### Step 7: Configure Nexus VM options

Open the Nexus VM options file:

```bash
sudo nano /opt/nexus/bin/nexus.vmoptions
```

Update the file as shown in the screenshot. Save using `Ctrl + O`, press `Enter`, and exit using `Ctrl + X`.

![Editing Nexus VM options](Day26_files/image007.png)

### Step 8: Create the Nexus systemd service file

Create a service file so Nexus can be managed through `systemctl`.

![Creating the Nexus service file](Day26_files/image008.png)

### Step 9: Save the service file

Save the service file using `Ctrl + O`, press `Enter`, and exit using `Ctrl + X`.

![Saving the Nexus service file](Day26_files/image009.png)

### Step 10: Enable and start Nexus

Reload the systemd configuration, enable the Nexus service, start it, and check its status. The service should show **active (running)** when it starts successfully.

![Starting and checking the Nexus service](Day26_files/image010.png)

### Step 11: Open the Nexus login page

Open the Nexus web interface in a browser using the EC2 instance's public IP address and port `8081`.

![Nexus login page](Day26_files/image011.png)

### Step 12: Log in for the first time

Use the username `admin` and the initial password generated on the server.

![First-time Nexus login](Day26_files/image012.png)

### Step 13: Set a new admin password

Set a new password for the Nexus admin account.

![Changing the Nexus admin password](Day26_files/image013.png)

### Step 14: Complete the initial setup

Choose the anonymous-access setting as required by the setup and open the **Browse** section.

![Nexus setup option](Day26_files/image014.png)

![Nexus setup screen](Day26_files/image015.png)

![Nexus Browse section](Day26_files/image016.png)

### Step 15: Check the Maven repositories

In the Browse section, check that the `maven-releases` and `maven-snapshots` repositories are available.

Prepare the Maven `distributionManagement` configuration for both repositories and enter the Nexus server address.

![Maven repositories in Nexus](Day26_files/image017.png)

![Repository configuration](Day26_files/image018.png)

![Nexus repository address](Day26_files/image019.png)

### Step 16: Update the project's `pom.xml`

Add the Nexus repository details to the project's `pom.xml` file under the Maven `distributionManagement` configuration.

![Updating pom.xml](Day26_files/image020.png)

### Step 17: Prepare Maven `settings.xml`

Create or update the Maven `settings.xml` file. Add a server entry whose ID matches the repository ID in `pom.xml`, and configure the Nexus username and password.

**Note:** Keep passwords private. Do not commit real credentials to a public Git repository.

![Maven settings.xml configuration](Day26_files/image021.png)

![Maven server credentials configuration](Day26_files/image022.png)

![Saving Maven settings](Day26_files/image023.png)

### Step 18: Verify Maven settings

Check that the Maven settings file has been saved correctly on the server.

![Verifying Maven settings](Day26_files/image024.png)

### Step 19: Build and deploy using Maven

Run the Maven clean deploy command from the project directory:

```bash
mvn clean deploy
```

This command cleans the previous build output, builds the project, runs the configured build lifecycle, and uploads the generated artifact to the configured Nexus repository.

![Running Maven clean deploy](Day26_files/image025.png)

![Maven deployment output](Day26_files/image026.png)

### Step 20: Verify the deployed artifact

After a successful deployment, check the `maven-releases` repository in Nexus and verify that the project version and its artifact files are present.

![Successful Maven build](Day26_files/image027.png)

![Deployed artifact in Nexus](Day26_files/image028.png)

## 3. Nexus Implementation Using Jenkins

### Step 1: Check the Jenkins service

Connect to the EC2 instance and check the Jenkins service status.

```bash
sudo systemctl status jenkins
```

![Checking Jenkins service status](Day26_files/image029.png)

### Step 2: Open Jenkins

Open Jenkins in a browser using the EC2 instance's public IP address and Jenkins port, then log in.

![Jenkins login](Day26_files/image030.png)

### Step 3: Create a Pipeline job

Create a new Jenkins Pipeline job and enter a suitable job name.

![Creating a Jenkins Pipeline job](Day26_files/image031.png)

### Step 4: Add Nexus credentials to Jenkins

Navigate to **Manage Jenkins → Credentials** and add the Nexus login details.

1. Click **Add Credentials**.
2. Select **Username with password**.
3. Enter the Nexus username and password.
4. Set a credential ID, for example, `nexus-credentials-id`.
5. Save the credentials.

![Opening Jenkins Credentials](Day26_files/image032.png)

![Adding credentials](Day26_files/image033.png)

![Selecting Username with password](Day26_files/image034.png)

![Saving Nexus credentials](Day26_files/image035.png)

### Step 5: Configure JDK and Maven tools

Navigate to **Manage Jenkins → Tools**. Check the configured JDK and Maven installations and ensure that the names used in the pipeline match the configured tool names. Save the configuration.

![Opening Jenkins tool configuration](Day26_files/image036.png)

![Configuring the JDK](Day26_files/image037.png)

![Configuring Maven](Day26_files/image038.png)

![Saving tool configuration](Day26_files/image039.png)

### Step 6: Enter the Pipeline script

Enter a Jenkins Pipeline script that checks out the source code, builds the project, and deploys the generated artifact to Nexus using the saved Jenkins credentials.

![Pipeline script configuration](Day26_files/image040.png)

![Pipeline checkout and build stages](Day26_files/image041.png)

![Pipeline Nexus deployment stage](Day26_files/image042.png)

### Step 7: Save the Pipeline configuration

Click **Apply** and then **Save**.

![Saving the Jenkins Pipeline](Day26_files/image043.png)

### Step 8: Run the Pipeline

Click **Build Now** to execute the pipeline.

![Starting the Jenkins build](Day26_files/image044.png)

### Step 9: Check the Stage View

Open the Pipeline Stage View and check the status of each stage, such as checkout, build, and deployment. A successful stage is shown in green; a failed stage needs to be investigated through its console or stage logs.

![Jenkins Pipeline Stage View](Day26_files/image045.png)

## 4. Result

Nexus Repository Manager was installed and configured on an EC2 instance. Maven was configured to deploy project artifacts to Nexus repositories. Jenkins was then configured with the required tools and Nexus credentials to automate the checkout, build, and deployment process.

**Expected outcome:** The Jenkins pipeline completes successfully, and the generated artifact is available in the configured Nexus repository.

## 5. Important Notes

- Ensure that Nexus is running before starting the deployment stage.
- Allow inbound TCP traffic on port `8081` in the EC2 security group, restricted to trusted source IPs where possible.
- The repository ID in Maven `pom.xml` must match the server ID in Maven `settings.xml`.
- Jenkins credentials must contain a valid Nexus username and password.
- Maven deployment authentication must be configured through Maven `settings.xml` (or another supported Maven authentication method); simply defining Jenkins environment variables does not automatically make Maven use them.
- Do not expose passwords, access tokens, or other secrets in screenshots, source code, or public repositories.
