**Name:** Gangula Aashritha

**Student ID:** STU-00039

# Day 20 & 21

## Jenkins Pipeline and Webhooks

## 1. Building a Jenkins Pipeline

### Step1: Restart your Jenkins give your ip address and port number

![Screenshot – image001.png](Day%2020%2621_files/image001.png)

### Step2: configure the pipeline script

![Screenshot – image002.png](Day%2020%2621_files/image002.png)

![Screenshot – image003.png](Day%2020%2621_files/image003.png)

![Screenshot – image004.png](Day%2020%2621_files/image004.png)

### Step3: click on save and continue

![Screenshot – image005.png](Day%2020%2621_files/image005.png)

### Step4: click on build now ,then the build is scheduled

![Screenshot – image006.png](Day%2020%2621_files/image006.png)

### Step5: Stage view

![Screenshot – image007.png](Day%2020%2621_files/image007.png)

### Step6: solving the errors

In console output ,we can see the errors

![Screenshot – image008.png](Day%2020%2621_files/image008.png)

### Step7: build the maven

![Screenshot – image009.png](Day%2020%2621_files/image009.png)

### Step8: again the application

![Screenshot – image010.png](Day%2020%2621_files/image010.png)

### Step9: now we will update and check

![Screenshot – image011.png](Day%2020%2621_files/image011.png)

Again build the application

![Screenshot – image012.png](Day%2020%2621_files/image012.png)

### Step10: now we will check the statusof Jenkins

```bash
sudo systemctl status jenkins
```

![Screenshot – image013.png](Day%2020%2621_files/image013.png)

### Step11: Now we will check the java version

![Screenshot – image014.png](Day%2020%2621_files/image014.png)

Now run the application again

![Screenshot – image015.png](Day%2020%2621_files/image015.png)

### Step12: check git version

![Screenshot – image016.png](Day%2020%2621_files/image016.png)

Git is also installed

### Step13: install jdk and check version

![Screenshot – image017.png](Day%2020%2621_files/image017.png)

Again build the application

![Screenshot – image018.png](Day%2020%2621_files/image018.png)

### Step14: last stage error

![Screenshot – image019.png](Day%2020%2621_files/image019.png)

### Step15: install docker

![Screenshot – image020.png](Day%2020%2621_files/image020.png) again run the application

![Screenshot – image021.png](Day%2020%2621_files/image021.png)

### Step16: check the logs

![Screenshot – image022.png](Day%2020%2621_files/image022.png)

### Step17: giving permissions to Jenkins server, docker

Link users to groups

![Screenshot – image023.png](Day%2020%2621_files/image023.png)

Adding docker and Jenkins to ubuntu

```bash
sudo usermod -aG docker jenkins
```

![Screenshot – image024.png](Day%2020%2621_files/image024.png)

Run the application again

![Screenshot – image025.png](Day%2020%2621_files/image025.png)

### Step18: restart Jenkins

```bash
sudo systemctl restart jenkins
```

![Screenshot – image026.png](Day%2020%2621_files/image026.png)

Build the application again

![Screenshot – image027.png](Day%2020%2621_files/image027.png)

### Step19: checking the file

If we are simply using ls we cannot see any files , they are hidden in the Jenkins pipeline

![Screenshot – image028.png](Day%2020%2621_files/image028.png)

Go to Jenkins directory

```bash
cd /var/lib/jenkins
```

in the worskspace all files will be stored

```bash
cd workspace
```

![Screenshot – image029.png](Day%2020%2621_files/image029.png)

## 2. Creating GitHub Webhooks

### Step1: go to the github repo and click on the settings

![Screenshot – image030.png](Day%2020%2621_files/image030.png)

### Step2: click on webhooks

![Screenshot – image031.png](Day%2020%2621_files/image031.png)

### Step3: add webhook

![Screenshot – image032.png](Day%2020%2621_files/image032.png)

### Step4: give the url of Jenkins, content type as application/json

Click on send me everhting and save the webhook

![Screenshot – image033.png](Day%2020%2621_files/image033.png)

![Screenshot – image034.png](Day%2020%2621_files/image034.png)

### Step5: In the Jenkins, go to configure

![Screenshot – image035.png](Day%2020%2621_files/image035.png)

### Step6: � in the triggers� choose the option github hook trigger and save

![Screenshot – image036.png](Day%2020%2621_files/image036.png)

### Step7: in the dashboard, you will be able to see github hook log option

![Screenshot – image037.png](Day%2020%2621_files/image037.png)

### Step8: after adding webhook the first change must be done manually

So ass a new stage in the pipeline script

![Screenshot – image038.png](Day%2020%2621_files/image038.png)

### Step9: first click on apply and then save

![Screenshot – image039.png](Day%2020%2621_files/image039.png)

### Step10: delete the doker image workshop-app:v1 because we have one image in pipeline and another in ubuntu .

So we deleting the image present in the ubutnu to avoid errors

![Screenshot – image040.png](Day%2020%2621_files/image040.png)

### Step11: build the application

![Screenshot – image041.png](Day%2020%2621_files/image041.png)

### Step12: Now access the application using the ip address and port number

Add the port number in the instance and access

![Screenshot – image042.png](Day%2020%2621_files/image042.png)

### Step13: now we check whether the webhooks will automatically trigger a new build or not or not by applying some changes in the code

![Screenshot – image043.png](Day%2020%2621_files/image043.png)

![Screenshot – image044.png](Day%2020%2621_files/image044.png)

It automatically build a new one without automatically clicking on it

## Result

The Jenkins pipeline was configured and built, Docker access was set up for the Jenkins user, and a GitHub webhook was configured. A code change in the GitHub repository automatically triggered a new Jenkins build, as shown in the final screenshots.
