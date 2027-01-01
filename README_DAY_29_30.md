# DAY 29 & 30 – OWASP DEPENDENCY-CHECK AND TRIVY

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

---

# 1. OWASP Dependency-Check

## What is OWASP Dependency-Check?

OWASP Dependency-Check is an open-source Software Composition Analysis (SCA) tool. It examines application dependencies and checks whether they are associated with publicly known vulnerabilities, commonly identified by CVE records.

This practical uses the Maven plugin to inspect a Java project and generate a report.

## Objectives

- Understand third-party dependencies and dependency-related risks.
- Run OWASP Dependency-Check against a Maven application.
- Read the generated HTML vulnerability report.
- Understand CVE identifiers, severity, and remediation.
- Run a second scan after reviewing or updating dependencies.

## Practical Steps

Add the steps and commands followed during your lab here.

### Screenshots

Add your OWASP Dependency-Check screenshots below. Keep the image files in the `Day 29&30_files` folder in the same GitHub repository.

![OWASP Dependency-Check screenshot 1](Day%2029%2630_files/image001.png)

![OWASP Dependency-Check screenshot 2](Day%2029%2630_files/image002.png)

![OWASP Dependency-Check screenshot 3](Day%2029%2630_files/image003.png)

---

# 2. Trivy – Vulnerability Scanning

## What is Trivy?

Trivy is an open-source security scanner used to identify known vulnerabilities in software components. It can scan container images, filesystems, repositories, and other supported targets.

This practical focuses on scanning a Docker container image and understanding package vulnerabilities.

## Practical Steps

Add the steps and commands followed during your lab here.

### Screenshots

Add your Trivy screenshots below. Keep the image files in the `Day 29&30_files` folder in the same GitHub repository.

![Trivy screenshot 1](Day%2029%2630_files/image004.png)

![Trivy screenshot 2](Day%2029%2630_files/image005.png)

![Trivy screenshot 3](Day%2029%2630_files/image006.png)

---

## Conclusion

OWASP Dependency-Check helps identify publicly known vulnerabilities in project dependencies, while Trivy scans supported targets such as Docker images for known vulnerabilities. Both tools help improve application and container security.
