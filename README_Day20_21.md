# Day 20 & 21 – Jenkins Pipeline and Webhooks

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## 1. Building a Jenkins Pipeline

### Step 1: Restart Jenkins and access it
Restart the Jenkins service, then open Jenkins using the server's IP address and port number.

**Screenshot:** `Day 20&21_files/image001.png`

### Step 2: Configure the Pipeline script
Open the pipeline configuration and enter the required pipeline script.

**Screenshots:**
- `Day 20&21_files/image002.png`
- `Day 20&21_files/image003.png`
- `Day 20&21_files/image004.png`

### Step 3: Save the configuration
Click **Save** to save the pipeline configuration.

**Screenshot:** `Day 20&21_files/image005.png`

### Step 4: Build the application
Click **Build Now** to schedule a new pipeline build.

**Screenshot:** `Day 20&21_files/image006.png`

### Step 5: View the stages
Open the Stage View to monitor the pipeline stages and their results.

**Screenshot:** `Day 20&21_files/image007.png`

### Step 6: Identify and solve errors
Open **Console Output** to view errors reported during the build.

**Screenshot:** `Day 20&21_files/image008.png`

### Step 7: Build using Maven
Build the application using Maven.

**Screenshot:** `Day 20&21_files/image009.png`

### Step 8: Run the application again
After addressing the build issue, run the application again.

**Screenshot:** `Day 20&21_files/image010.png`

### Step 9: Update and rebuild
Make the required updates and build the application again to check the changes.

**Screenshots:**
- `Day 20&21_files/image011.png`
- `Day 20&21_files/image012.png`

### Step 10: Check Jenkins service status
Use the following command to check the Jenkins service:

```bash
sudo systemctl status jenkins
```

**Screenshot:** `Day 20&21_files/image013.png`

### Step 11: Check the Java version
Check the Java version installed on the server, then run the application again.

```bash
java -version
```

**Screenshots:**
- `Day 20&21_files/image014.png`
- `Day 20&21_files/image015.png`

### Step 12: Check the Git version
Verify that Git is installed.

```bash
git --version
```

**Screenshot:** `Day 20&21_files/image016.png`

### Step 13: Install and verify the JDK
Install the required JDK and check its version. Build the application again.

**Screenshots:**
- `Day 20&21_files/image017.png`
- `Day 20&21_files/image018.png`

### Step 14: Check the last-stage error
Review the error shown in the last pipeline stage.

**Screenshot:** `Day 20&21_files/image019.png`

### Step 15: Install Docker
Install Docker and run the application again.

**Screenshots:**
- `Day 20&21_files/image020.png`
- `Day 20&21_files/image021.png`

### Step 16: Check the logs
Review the application or pipeline logs to identify any remaining issues.

**Screenshot:** `Day 20&21_files/image022.png`

### Step 17: Give Jenkins permission to use Docker
Add the Jenkins user to the Docker group:

```bash
sudo usermod -aG docker jenkins
```

This adds Jenkins to the Docker group so that Jenkins can access the Docker socket, subject to the group permissions.

**Screenshots:**
- `Day 20&21_files/image023.png`
- `Day 20&21_files/image024.png`
- `Day 20&21_files/image025.png`

### Step 18: Restart Jenkins
Restart Jenkins so the service can pick up the updated group membership, then build the application again.

```bash
sudo systemctl restart jenkins
```

**Screenshots:**
- `Day 20&21_files/image026.png`
- `Day 20&21_files/image027.png`

### Step 19: Check the Jenkins workspace
Jenkins stores pipeline workspace files under its workspace directory. Navigate to the Jenkins home directory and then to `workspace`:

```bash
cd /var/lib/jenkins
cd workspace
```

List the directory contents to view the workspace files.

**Screenshots:**
- `Day 20&21_files/image028.png`
- `Day 20&21_files/image029.png`

---

## 2. Creating GitHub Webhooks

A GitHub webhook notifies Jenkins when a configured repository event occurs. With the GitHub hook trigger enabled, a repository change can trigger a Jenkins build automatically.

### Step 1: Open the GitHub repository settings
Go to the GitHub repository and select **Settings**.

**Screenshot:** `Day 20&21_files/image030.png`

### Step 2: Open Webhooks
Select **Webhooks** from the repository settings.

**Screenshot:** `Day 20&21_files/image031.png`

### Step 3: Add a webhook
Click **Add webhook**.

**Screenshot:** `Day 20&21_files/image032.png`

### Step 4: Configure the webhook
Enter the Jenkins webhook endpoint as the **Payload URL**, select `application/json` as the content type, choose the event-delivery option required for the exercise, and save the webhook.

**Screenshots:**
- `Day 20&21_files/image033.png`
- `Day 20&21_files/image034.png`

### Step 5: Open Jenkins job configuration
In Jenkins, open the pipeline job and select **Configure**.

**Screenshot:** `Day 20&21_files/image035.png`

### Step 6: Enable the GitHub hook trigger
Under **Build Triggers**, select **GitHub hook trigger for GITScm polling**, then save the configuration.

**Screenshot:** `Day 20&21_files/image036.png`

### Step 7: Check the GitHub hook log
Return to the Jenkins dashboard and check the GitHub hook log option.

**Screenshot:** `Day 20&21_files/image037.png`

### Step 8: Make the initial build/change
As recorded in the lab, perform the first change/build manually. Add the required stage or update to the pipeline script.

**Screenshot:** `Day 20&21_files/image038.png`

### Step 9: Apply and save
Click **Apply**, then **Save**, to retain the pipeline configuration changes.

**Screenshot:** `Day 20&21_files/image039.png`

### Step 10: Remove the old Docker image if required
The lab notes describe removing the old `workshop-app:v1` image from the Ubuntu server to avoid confusion between the image built by the pipeline and the image present on the server.

Check images first:

```bash
sudo docker images
```

If the old image is no longer needed, remove it:

```bash
sudo docker rmi workshop-app:v1
```

If a container is using the image, stop and remove that container before removing the image.

**Screenshot:** `Day 20&21_files/image040.png`

### Step 11: Build the application
Run the Jenkins pipeline and verify the build.

**Screenshot:** `Day 20&21_files/image041.png`

### Step 12: Access the application
Allow the application port in the cloud instance's inbound security rules, then access the application using:

```text
http://<INSTANCE_PUBLIC_IP>:<APPLICATION_PORT>
```

Replace the placeholders with the instance's public IP address and the port configured for the application.

**Screenshot:** `Day 20&21_files/image042.png`

### Step 13: Verify automatic webhook triggering
Make a change to the code in the GitHub repository and push the change. Check Jenkins to confirm that the webhook automatically triggers a new build without manually clicking **Build Now**.

**Screenshots:**
- `Day 20&21_files/image043.png`
- `Day 20&21_files/image044.png`

---

## 3. Result

The Jenkins pipeline was configured and used to build and deploy the application. Docker access was configured for the Jenkins user. A GitHub webhook was also configured to notify Jenkins of repository changes and automatically trigger a new build.

## 4. Screenshots folder

Keep the screenshots folder alongside this `README.md` file using this exact folder name:

```text
Day 20&21_files/
```

The README refers to the screenshot files `image001.png` through `image044.png`. Make sure the corresponding image files are present in that folder so GitHub can display them.

> **Note:** The uploaded HTML document contained references to the screenshots, but the separate `Day 20&21_files` image folder was not included with the upload. The image links above are therefore references to the original screenshot filenames; add that folder to the repository to display them.
