# Git – Day 6

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## Git Branch

A branch is an independent line of development.

## Branching Strategies

Branching strategies are a set of rules about how developers create, manage, and delete branches in a Git repository.

1. Git Flow
2. GitHub Flow
3. GitLab Flow
4. Trunk-based Flow

## How to Create Branches in a Git Repository

### Step 1: Create an empty Git repository and open it with Git Bash

![Create an empty Git repository](Day-6_files/image001.png)

### Step 2: Create two branches: `main` and `dev`

![Create branches](Day-6_files/image002.png)

![Create branches](Day-6_files/image003.png)

![Check branches](Day-6_files/image004.png)

### Step 3: Add two files in the `main` branch and two files in the `dev` branch

![Add files in main](Day-6_files/image005.png)

![Add files in dev](Day-6_files/image006.png)

### Step 4: Commit changes and push them to the remote repository

![Commit changes](Day-6_files/image007.png)

![Push changes](Day-6_files/image008.png)

![Remote repository](Day-6_files/image009.png)

## Merge

**Merge** means combining the changes from one branch into another branch.

## Types of Merge

### 1. Fast-forward

Fast-forward merge happens when the target branch has no new commits after the branch was created from it. Git simply moves the branch pointer forward to the latest commit.

![Fast-forward merge](Day-6_files/image010.png)

![Fast-forward merge command/output](Day-6_files/image011.png)

### 2. ORT

ORT: The process in which a change is made in `main` and then merged with another branch. On merging, we get an extra merge commit.

![ORT merge](Day-6_files/image012.png)

![ORT merge command/output](Day-6_files/image013.png)

![ORT merge result](Day-6_files/image014.png)
