# Day 19 -- Jenkins Installation

**Name:** Gangula Aashritha\
**Student ID:** STU-00039

## Aim

To install and configure Jenkins on an AWS EC2 instance, create a
pipeline, run a build, and view the pipeline stage results.

## Prerequisites

-   Java version 21 or later
-   2 CPU cores
-   4 GB RAM
-   Minimum 50 GB storage

## Step 1: Create an EC2 Instance

1.  Create a new EC2 instance.
2.  Name the instance `Jenkins-master`.
3.  Launch the instance.
4.  Allow inbound traffic on port `8080` for Jenkins.

## Step 2: Connect to the Instance

Connect to the EC2 instance using your server's SSH connection details.

## Step 3: Change the Hostname

Run:

``` bash
sudo hostnamectl set-hostname jenkin-master
```

Exit the SSH session and connect to the instance again.

## Step 4: Update the Packages

``` bash
sudo apt update
```

## Step 5: Check and Install Java

Check the installed Java version:

``` bash
java -version
```

Install Java:

``` bash
sudo apt install openjdk-25-jre-headless
```

## Step 6: Add the Jenkins Repository

Create the keyrings directory:

``` bash
sudo mkdir -p /etc/apt/keyrings
```

Download the Jenkins repository signing key:

``` bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

Add the Jenkins repository:

``` bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

## Step 7: Update and Install Jenkins

``` bash
sudo apt update
sudo apt install jenkins -y
```

## Step 8: Check Jenkins Status

``` bash
sudo systemctl status jenkins
```

## Step 9: Open Jenkins

Open a browser and visit:

``` text
http://YOUR_EC2_PUBLIC_IP:8080
```

Replace `YOUR_EC2_PUBLIC_IP` with the public IPv4 address of your EC2
instance.

## Step 10: Get the Initial Administrator Password

``` bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Copy the password displayed in the terminal.

## Step 11: Unlock Jenkins

Paste the initial administrator password into the Jenkins unlock page
and click **Continue**.

## Step 12: Install Suggested Plugins

Select **Install suggested plugins** and wait for the installation to
complete.

## Step 13: Create the Jenkins User

Enter the requested user details and continue.

## Step 14: Configure the Jenkins URL

Check the Jenkins URL. Use the EC2 public IP address and port `8080`,
then click **Save and Finish**.

## Step 15: Open the Jenkins Dashboard

Jenkins is now ready to use.

## Step 16: Create a New Item

Click **New Item** in the Jenkins dashboard.

## Step 17: Create a Pipeline

1.  Enter a name for the item.
2.  Select **Pipeline**.
3.  Open the **Pipeline** section and locate **Pipeline script**.

## Step 18: Understand the Pipeline Structure

The pipeline script in this exercise contains four main blocks: -
`pipeline` - `agent any` - `stages` - `stage`

## Step 19: Save the Pipeline

Click **Save** to save the pipeline configuration.

## Step 20: Run the Build

Click **Build Now**.

## Step 21: Open the Build

Go to the build history and select the build that was started.

## Step 22: View Console Output

Click **Console Output** to view the build log and check the execution
result.

## Step 23: Open the Stage View Settings

Open the `internship-pipeline` job and go to its settings/configuration.

## Step 24: Open Plugins

Navigate to **Plugins**.

## Step 25: Find the Stage View Plugin

1.  Open **Available plugins**.
2.  Search for **Stage View**.
3.  Select it and install it.

## Step 26: Confirm Plugin Installation

Wait for the Stage View plugin installation to complete.

## Step 27: View the Pipeline Stages

Open the `internship-pipeline` job again. The **Stage View** should now
be visible.

## Result

Jenkins was installed and configured on the EC2 instance. A pipeline was
created and executed, its console output was checked, and the Stage View
plugin was installed to display pipeline stages.
