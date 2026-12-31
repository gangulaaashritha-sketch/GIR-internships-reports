# Day 24 & 25 – Jenkins Nodes and Build Image Updates

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## 1. Introduction

This practical covers working with **Jenkins nodes** and updating a build image when a new build is created.

A Jenkins **node** is a machine that can run Jenkins jobs. The controller (formerly called the master) manages the jobs and can assign build work to agent nodes (formerly called slave nodes). An agent node helps execute pipeline tasks separately from the controller.

## 2. Configure the Jenkins Agent (Slave) Node

### Step 1: Install Java on the agent node

Install Java on the slave/agent node because Jenkins agents need a Java runtime to connect to the Jenkins controller and run build tasks.

![Install Java on the agent node](Day 24&25_files/image001.png)

### Step 2

Follow the configuration shown in the screenshot.

![Jenkins node setup – Step 2](Day 24&25_files/image002.png)

### Step 3

Continue the node configuration as shown.

![Jenkins node setup – Step 3](Day 24&25_files/image003.png)

### Step 4

Perform the next configuration step shown in the screenshot.

![Jenkins node setup – Step 4](Day 24&25_files/image004.png)

### Step 5

Continue configuring the Jenkins node.

![Jenkins node setup – Step 5](Day 24&25_files/image005.png)

### Step 6

Complete the action shown in the screenshot.

![Jenkins node setup – Step 6](Day 24&25_files/image006.png)

### Step 7

Continue with the next step.

![Jenkins node setup – Step 7](Day 24&25_files/image007.png)

### Step 8

Continue with the next step.

![Jenkins node setup – Step 8](Day 24&25_files/image008.png)

### Step 9

Continue with the next step.

![Jenkins node setup – Step 9](Day 24&25_files/image009.png)

### Step 10

Continue with the next step.

![Jenkins node setup – Step 10](Day 24&25_files/image010.png)

### Step 11

Continue with the next step.

![Jenkins node setup – Step 11](Day 24&25_files/image011.png)

### Step 12

Continue with the next step.

![Jenkins node setup – Step 12](Day 24&25_files/image012.png)

### Step 13

Complete the Jenkins node setup as shown.

![Jenkins node setup – Step 13](Day 24&25_files/image013.png)

## 3. Updating the Image for Every New Build

For every new build, the image is updated with the required parameters. The following screenshots show the sequence used in this practical.

### Step 1

![Build image update – Step 1](Day 24&25_files/image014.png)

### Step 2

![Build image update – Step 2](Day 24&25_files/image015.png)

### Step 3

![Build image update – Step 3](Day 24&25_files/image016.png)

### Step 4

![Build image update – Step 4](Day 24&25_files/image017.png)

### Step 5

![Build image update – Step 5](Day 24&25_files/image018.png)

### Step 6

![Build image update – Step 6](Day 24&25_files/image019.png)

## 4. Key Points

- A Jenkins node is a machine used to run Jenkins jobs.
- An agent node can execute builds separately from the Jenkins controller.
- Java must be installed on the agent node for the Jenkins agent to run.
- Build images can be updated for new builds using the required build parameters.

## 5. Conclusion

In this practical, a Jenkins agent node was configured, starting with Java installation. The practical also covered updating the build image with parameters for new builds.
