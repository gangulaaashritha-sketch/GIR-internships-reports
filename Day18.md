# Jenkins Theory – Day 18

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

---

## 1. Jenkins Theory

- Jenkins is a CI/CD tool.
- Many companies prefer Jenkins because of its features.
- Jenkins is a server and a tool that automates parts of software development, such as building, testing, and deploying applications.

## 2. Why Do We Need Automation?

When everything is done manually, detecting bugs or errors becomes difficult. Automation helps perform development tasks consistently and identify problems.

## 3. Continuous Integration (CI)

**Continuous Integration** means developers frequently upload their code to a shared repository. The system automatically builds and tests the code to identify errors.

- Integration means combining or joining development work.
- Whenever a new commit or change occurs, the system should trigger the software development processes, such as building, testing, and deployment-related steps.
- CI does not directly deploy the application; that is handled by the CD process.

## 4. Continuous Delivery and Continuous Deployment (CD)

CD has two parts: **Continuous Delivery** and **Continuous Deployment**.

### Continuous Delivery

- After testing, the application is prepared for deployment.
- A person may approve the production release.
- The release is ready to be deployed to production.

### Continuous Deployment

- After successful testing, the application is automatically deployed to production without manual approval.

### Deployment Environments

1. Testing environment
2. Staging environment
3. Production environment (market)

The application is ready for production only after it passes all test cases. Otherwise, the required steps are repeated.

## 5. CI/CD Pipeline Architecture

![CI/CD Pipeline Architecture](Day-18_files/image001.png)

## 6. Jenkins Workflow

![Jenkins Workflow](Day-18_files/image002.png)

- Jenkins is an open-source automation tool used to automate building, testing, and deploying software applications.
- It helps developers check whether their code is working properly whenever a new change is made.
- Jenkins follows a master-slave architecture.

## 7. Webhooks

A **webhook** is a mechanism that automatically sends a notification from one application to another whenever a particular event occurs.

In a Jenkins workflow, a webhook can notify Jenkins when a new commit or change is made in a GitHub repository. This can trigger the Jenkins pipeline.

## 8. Understanding Jenkins Using a Train Example

| Train concept | Jenkins concept |
|---|---|
| Train engine | Jenkins server |
| Train compartments | Different stages or tools in Jenkins |
| Train station | GitHub |
| Passengers boarding the train | Code |
| Ticket required to board | Jenkinsfile |

Whenever a new commit is made in GitHub, it can trigger the Jenkins server. With the help of webhooks, Jenkins gets notified about the changes made to the code.

## 9. What Happens When You Add More Tools?

- More tools require additional system resources.
- Multiple pipeline jobs running simultaneously consume more CPU and RAM.
- The system may become slow.
- Builds may take more time.
- In extreme cases, jobs may fail due to insufficient memory.

## 10. Jenkins Plugins

Plugins are additional software components that extend the functionality of Jenkins by adding new features and integrating external tools.

---

**End of Day 18 Notes**
