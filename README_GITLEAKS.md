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

1. Connect to the EC2 instance and update the system.
2. Clone your `workshop-repo` repository and check the files.
3. Go into your `workshop_app` directory and check the files.
4. Download the Gitleaks file.
5. Check whether the `.tar` file has been downloaded.
6. Install the `.tar` file.
7. Check the Gitleaks version.
8. Detect secrets or leaks in the source.

### Command to Detect Leaks

The command shown in the source notes is incomplete:

```bash
gitleaks detect --source
```

Provide the source directory after `--source` to complete the command. For example:

```bash
gitleaks detect --source .
```

This scans the current directory for exposed secrets.
