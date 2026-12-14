# DAY-5

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## Version Control

Version control is used to store and track changes in files.

### Why use Version Control?
- Version tracking
- To maintain the history
- Collaboration
- Branching and merging
- Recovery

## Types of Version Control

### 1. Centralized Version Control System (CVCS)

A Centralized Version Control System is a version control system in which all project files and their version history are stored on a single central server.

### 2. Distributed Version Control System (DVCS)

A Distributed Version Control System is a version control system in which every developer has a complete copy of the project files and their version history on their local computer.

## Stages of Git

### 1. Working Directory

The place where you create, modify, or delete files in your project.

![Working directory example 1](Day-5_files/image001.png)

![Working directory example 2](Day-5_files/image002.png)

### 2. Staging Area

The area where you add changes that you want to include in the next commit using `git add`.

![Staging area](Day-5_files/image003.png)

### 3. Local Repository

The place where Git stores committed changes on your local computer using `git commit`.

![Local repository](Day-5_files/image004.png)

### 4. Remote Repository

The online repository where you upload and share your committed code, usually using `git push`.

![Remote repository example 1](Day-5_files/image005.png)

![Remote repository example 2](Day-5_files/image006.png)

## File States

1. **Untracked:** A newly created file that Git is not yet tracking.
2. **Modified:** A tracked file that has been changed after its last commit.
3. **Staged:** A modified or new file that has been added to the staging area and is ready to be committed.
4. **Committed:** Changes that have been saved in the local Git repository using `git commit`.
