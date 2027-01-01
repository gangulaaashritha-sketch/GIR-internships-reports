# DAY 28 – GITLEAKS

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## What is Gitleaks?

Gitleaks is a security tool used to detect and prevent the accidental exposure of sensitive information in Git repositories.

It scans source code and Git history to find secrets such as:

- AWS Access Keys
- Secret Keys
- API Keys
- Passwords
- Database credentials
- Authentication tokens

## Steps to Install and Use Gitleaks

### Step 1: Connect to the EC2 instance and update the system

![Step 1 – Connect to EC2](Day%2029_files/image001.png)

### Step 2: Clone your workshop repository and check the files

![Step 2 – Clone repository](Day%2029_files/image002.png)

### Step 3: Go into your `workshop_app` directory and check the files

![Step 3 – Open workshop_app](Day%2029_files/image003.png)

### Step 4: Download the Gitleaks file

![Step 4 – Download Gitleaks](Day%2029_files/image004.png)

### Step 5: Check whether the `.tar` file has been downloaded

![Step 5 – Check tar file](Day%2029_files/image005.png)

### Step 6: Install the `.tar` file

![Step 6 – Install Gitleaks](Day%2029_files/image006.png)

### Step 7: Check the Gitleaks version

![Step 7 – Check version](Day%2029_files/image007.png)

### Step 8: Detect secrets or leaks in the source code

The command in the original notes is shown as `gitleaks detect --source` and is incomplete. Specify the directory to scan. For example, use `.` to scan the current directory:

```bash
gitleaks detect --source .
```

![Step 8 – Detect leaks](Day%2029_files/image008.png)

## Additional Screenshots

![Gitleaks scan screenshot 9](Day%2029_files/image009.png)

![Gitleaks scan screenshot 10](Day%2029_files/image010.png)
