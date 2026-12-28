# Day 22 & 23 – Jenkins Node and Docker Push

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## 1. Elastic IP in AWS

An **Elastic IP** is a static public IPv4 address provided by AWS that can be allocated to an EC2 instance. It remains the same when the instance is stopped and started, as long as the Elastic IP remains allocated to the AWS account and associated as needed.

### Steps to allocate and associate an Elastic IP

1. Open the AWS Management Console and go to **EC2**.
2. Under **Network & Security**, select **Elastic IPs**.
3. Click **Allocate Elastic IP address**.
4. Select the required region and click **Allocate**.
5. Select the allocated address and choose **Associate Elastic IP address**.
6. Set the resource type to **Instance**, select the EC2 instance, and associate the address.
7. Refresh the instance details to see the Elastic IP as its public IPv4 address.

**Find Elastic IPs in the EC2 console**

![Elastic IPs in EC2](<Day 22&23_files/image001.png>)

**Allocate an Elastic IP address**

![Allocate Elastic IP](<Day 22&23_files/image002.png>)

**Select the region and allocate the address**

![Select region and allocate](<Day 22&23_files/image003.png>)

**Select the address and start association**

![Associate Elastic IP](<Day 22&23_files/image004.png>)

**Choose the instance as the resource**

![Choose EC2 instance](<Day 22&23_files/image005.png>)

**Verify the Elastic IP on the instance**

![Elastic IP on instance](<Day 22&23_files/image006.png>)

---

## 2. Docker Push in Jenkins

Docker Push uploads a locally built Docker image to a Docker Hub repository.

### Step 1: Check Jenkins service status

Check whether Jenkins is running:

```bash
sudo systemctl status jenkins
```

![Jenkins service status](<Day 22&23_files/image007.png>)

### Step 2: Check existing Docker images and containers

List the Docker images and containers. Remove old ones if they are no longer required before rebuilding.

![Docker images and containers](<Day 22&23_files/image008.png>)

### Step 3: Add an image-cleanup step to the pipeline

Add the required cleanup command to the Jenkins pipeline so an old image can be removed before creating a new one. The lab uses:

```bash
docker rmi -f workshop-app
```

Use the exact image name and tag used by your pipeline. Click **Apply** and **Save** after updating the script.

![Add Docker image cleanup stage](<Day 22&23_files/image009.png>)

![Docker cleanup pipeline configuration](<Day 22&23_files/image010.png>)

**Apply and save the pipeline**

![Apply and save](<Day 22&23_files/image011.png>)

### Step 4: Add Docker Hub credentials in Jenkins

1. Open **Manage Jenkins**.
2. Under **Security**, open **Credentials**.
3. Add a credential of type **Username with password**.
4. Enter the Docker Hub username and password or access token.
5. Set the credential ID to `docker_cred`.
6. Click **Create**.

![Open Jenkins credentials](<Day 22&23_files/image012.png>)

![Add a new credential](<Day 22&23_files/image013.png>)

![Choose username and password](<Day 22&23_files/image014.png>)

![Enter Docker Hub credentials and credential ID](<Day 22&23_files/image015.png>)

> Keep passwords and access tokens private. Do not write them directly in the pipeline script or commit them to GitHub.

### Step 5: Build the application

Run the Jenkins pipeline and check the build result.

![Build application](<Day 22&23_files/image016.png>)

### Step 6: Fix errors and build again

Review the pipeline output, correct any syntax errors, and run the application build again.

![Pipeline syntax error](<Day 22&23_files/image017.png>)

![Build application again](<Day 22&23_files/image018.png>)

### Step 7: Verify the image in Docker Hub

Open Docker Hub and confirm that the image was uploaded to the expected repository.

![Verify image in Docker Hub](<Day 22&23_files/image019.png>)

---

## 3. Creating a Jenkins Agent (Slave) Node

A **Jenkins node** is a physical or virtual machine where Jenkins can execute build jobs.

A **Jenkins agent** (previously called a slave) performs work assigned by the Jenkins controller. It can execute builds, tests, and deployment tasks, helping distribute workload away from the controller.

To connect the controller and agent, this lab uses SSH authentication with a private/public key pair.

### Step 1: Create a new EC2 instance for the agent

1. Create a new EC2 instance and name it `slave`.
2. Select the required security group (including the existing security group used for the lab, if appropriate).
3. Launch the instance.

![Create slave EC2 instance](<Day 22&23_files/image020.png>)

![Configure security group and launch instance](<Day 22&23_files/image021.png>)

### Step 2: Open Nodes in Jenkins

1. Open **Manage Jenkins**.
2. Select **Nodes**.
3. Click **New Node**.

![Open Jenkins Nodes](<Day 22&23_files/image022.png>)

![Create a new node](<Day 22&23_files/image023.png>)

### Step 3: Create a permanent agent

Enter a name for the node, select **Permanent Agent**, and create it.

![Create permanent agent](<Day 22&23_files/image024.png>)

### Step 4: Set the agent label

Set the node label to:

```text
slave1
```

![Set agent label](<Day 22&23_files/image025.png>)

### Step 5: Configure SSH launch and credentials

1. Select **Launch agents via SSH**.
2. Add a new credential.
3. Choose **SSH Username with private key**.
4. Enter the SSH username as `ubuntu`.
5. Paste the private key for the agent EC2 instance and create the credential.
6. Select the newly created `ubuntu` credential.

![Select launch via SSH](<Day 22&23_files/image026.png>)

![Add SSH credentials](<Day 22&23_files/image027.png>)

![Choose SSH username with private key](<Day 22&23_files/image028.png>)

![Enter ubuntu username and private key](<Day 22&23_files/image029.png>)

![Select the created SSH credential](<Day 22&23_files/image030.png>)

> **Security:** Never share or commit the private key. Store it only in Jenkins Credentials.

### Step 6: Enter the agent host

1. Open a Git Bash terminal and connect to the agent EC2 instance if needed.
2. Find the instance's **private IPv4 address**.
3. Enter that private IP address in the Jenkins agent **Host** field. The controller and agent must be able to communicate over the network, and SSH access must be allowed.

![Find agent private IP](<Day 22&23_files/image031.png>)

![Enter private IP as host](<Day 22&23_files/image032.png>)

### Step 7: Set the host name

Configure the host name as `slave1`.

![Set host name](<Day 22&23_files/image033.png>)

### Step 8: Set the remote root directory

Enter the home directory of the `ubuntu` user on the agent, for example:

```text
/home/ubuntu
```

![Enter remote root directory](<Day 22&23_files/image034.png>)

![Remote root directory configuration](<Day 22&23_files/image035.png>)

### Step 9: Configure availability and host key verification

Choose the required availability and host key verification settings for the lab, then save the node configuration.

![Configure availability and host key verification](<Day 22&23_files/image036.png>)

![Save agent configuration](<Day 22&23_files/image037.png>)

### Step 10: Check agent logs

Open the node's log to check the SSH connection and agent status. The lab notes that the connection may close when the agent has no work assigned; check the node status and logs when a build is scheduled.

![Check agent logs](<Day 22&23_files/image038.png>)

![Agent connection log](<Day 22&23_files/image039.png>)

### Step 11: Update the agent and install Docker

Update the package list and install Docker on the agent:

```bash
sudo apt update
sudo apt install docker.io -y
```

![Update packages and install Docker](<Day 22&23_files/image040.png>)

Add the `ubuntu` user to the Docker group so it can run Docker commands without `sudo` after a new login/session:

```bash
sudo usermod -aG docker ubuntu
```

![Add ubuntu user to Docker group](<Day 22&23_files/image041.png>)

### Step 12: Install the required Jenkins plugin

Open **Manage Jenkins → Plugins**, search for the Java-related plugin required by the lab, and install it.

![Find required Java plugin](<Day 22&23_files/image042.png>)

![Install Java plugin](<Day 22&23_files/image043.png>)

![Confirm plugin installation](<Day 22&23_files/image044.png>)

### Step 13: Configure Maven and JDK tools

1. Open **Manage Jenkins → Tools**.
2. Add Maven, provide a tool name and version, and apply the configuration.
3. Add/configure the JDK and save.

![Open Jenkins tools configuration](<Day 22&23_files/image045.png>)

![Configure Maven tool](<Day 22&23_files/image046.png>)

![Configure JDK tool](<Day 22&23_files/image047.png>)

### Step 14: Configure the pipeline to use the agent

Update the pipeline so it does not use the built-in controller node. Configure it to run on the agent label `slave1`.

For a Declarative Pipeline, the top-level agent can be configured as:

```groovy
pipeline {
    agent {
        label 'slave1'
    }

    // Keep the existing stages here.
}
```

![Update pipeline agent configuration](<Day 22&23_files/image048.png>)

![Select slave1 agent in pipeline](<Day 22&23_files/image049.png>)

---

## 4. Result

- An Elastic IP was allocated and associated with an EC2 instance.
- Jenkins credentials were configured for Docker Hub.
- The pipeline was updated to push a Docker image to Docker Hub.
- A separate EC2 instance was configured as a Jenkins agent using SSH.
- Docker and the required build tools were configured on the agent.
- The pipeline was configured to use the `slave1` agent.

## 5. Screenshot folder

Keep the screenshots folder in the same repository directory as this `README.md` file:

```text
Your-Repository/
├── README.md
└── Day 22&23_files/
    ├── image001.png
    ├── image002.png
    ├── ...
    └── image049.png
```

The image links in this README use the original screenshot folder and image filenames from the supplied HTML document. GitHub will display the screenshots when the folder is committed with the README.
