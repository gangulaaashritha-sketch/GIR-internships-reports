# Jenkins Installation

**Name:** Gangula Aashritha  
**Student ID:** STU-00039  
**Day:** 19

## Objective

Install and configure Jenkins on an AWS EC2 instance, create a pipeline job, run a build, and enable the Stage View plugin.

## Prerequisites

- Java version 21+
- 2 CPU cores
- 4 GB RAM
- Minimum 50 GB storage
- An EC2 instance with access to port **8080**

## Step 1: Create an EC2 Instance

1. Create a new EC2 instance.
2. Name it `Jenkins-master`.
3. Launch the instance.

![Creating the EC2 instance](Day-19_files/image001.png)

![EC2 instance details](Day-19_files/image002.png)

Allow inbound traffic on port **8080**, which Jenkins uses by default.

![Adding port 8080](Day-19_files/image003.png)

![Security group configuration](Day-19_files/image004.png)

## Step 2: Connect to the Instance

Connect to the EC2 instance using your server connection method.

## Step 3: Change the Hostname

Run:

```bash
sudo hostnamectl set-hostname jenkin-master
```

Exit the session and connect to the instance again.

![Changing the hostname](Day-19_files/image005.png)

## Step 4: Update the Packages

```bash
sudo apt update
```

![Updating packages](Day-19_files/image006.png)

## Step 5: Check and Install Java

Check the Java version:

```bash
java -v
```

Install Java:

```bash
sudo apt install openjdk-25-jre-headless
```

![Installing Java](Day-19_files/image007.png)

## Step 6: Create the Jenkins Repository

Configure the Jenkins package repository.

![Creating the Jenkins repository](Day-19_files/image008.png)

## Step 7: Update and Install Jenkins

```bash
sudo apt update
sudo apt install jenkins -y
```

![Installing Jenkins](Day-19_files/image009.png)

## Step 8: Check Jenkins Service Status

```bash
sudo systemctl status jenkins
```

![Checking Jenkins status](Day-19_files/image010.png)

## Step 9: Open Jenkins in a Browser

Open Jenkins using:

```text
http://<EC2-PUBLIC-IP>:8080
```

Replace `<EC2-PUBLIC-IP>` with your instance's public IP address.

![Jenkins initial page](Day-19_files/image011.png)

## Step 10: Retrieve the Initial Administrator Password

Run:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

![Retrieving the initial password](Day-19_files/image012.png)

## Step 11: Unlock Jenkins

Enter the initial administrator password in the Jenkins setup page and continue.

![Unlocking Jenkins](Day-19_files/image013.png)

## Step 12: Install Suggested Plugins

Select **Install suggested plugins** and allow the installation to complete.

![Installing suggested plugins](Day-19_files/image014.png)

![Plugin installation progress](Day-19_files/image015.png)

## Step 13: Create the Jenkins User

Enter the requested user details and continue.

![Creating the Jenkins user](Day-19_files/image016.png)

## Step 14: Configure the Jenkins URL

Configure the Jenkins URL using the EC2 public IP address and port `8080`. Click **Save and Finish**.

![Configuring the Jenkins URL](Day-19_files/image017.png)

## Step 15: Jenkins Is Ready

Jenkins is now ready to use.

![Jenkins dashboard](Day-19_files/image018.png)

## Step 16: Create a New Item

From the Jenkins dashboard, click **New Item**.

![Creating a new item](Day-19_files/image019.png)

## Step 17: Create a Pipeline Job

Enter a job name and select **Pipeline**.

![Selecting Pipeline](Day-19_files/image020.png)

## Step 18: Configure the Pipeline Script

Open the Pipeline section and enter the pipeline script.

The pipeline has four main blocks:

- `pipeline`
- `agent any`
- `stages`
- `stage`

![Pipeline script configuration](Day-19_files/image021.png)

![Pipeline script](Day-19_files/image022.png)

![Pipeline stages](Day-19_files/image023.png)

## Step 19: Save the Pipeline

Click **Save** to save the pipeline configuration.

![Saving the pipeline](Day-19_files/image024.png)

## Step 20: Build the Pipeline

Click **Build Now** to run the pipeline.

![Starting the build](Day-19_files/image025.png)

## Step 21: Open the Build Console Output

Go to the build history, open the build, and select **Console Output**.

![Opening console output](Day-19_files/image026.png)

## Step 22: Review the Console Output

Review the console output to check the pipeline execution.

![Console output](Day-19_files/image027.png)

![Build console details](Day-19_files/image028.png)

## Step 23: Open the Pipeline Configuration

Open the `internship-pipeline` job and go to its configuration/settings page.

![Pipeline job settings](Day-19_files/image029.png)

## Step 24: Open the Plugins Section

Go to **Plugins**.

![Opening Plugins](Day-19_files/image030.png)

## Step 25: Find and Install the Stage View Plugin

Open **Available plugins**, search for **Stage View**, and install it.

![Searching for Stage View](Day-19_files/image031.png)

## Step 26: Confirm Plugin Installation

Check that the Stage View plugin has been installed successfully.

![Stage View plugin installed](Day-19_files/image032.png)

## Step 27: View the Pipeline Stages

Open `internship-pipeline` to view the pipeline's Stage View.

![Pipeline Stage View](Day-19_files/image033.png)

![Stage View result](Day-19_files/image034.png)

## Result

Jenkins was installed and configured on an EC2 instance. A Pipeline job was created and executed, and the Stage View plugin was installed to display the pipeline stages.
