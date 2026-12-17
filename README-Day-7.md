**Name:** Gangula Aashritha

**Student Id:** STU-00039

# DAY-7

**Git Fetch:** Downloads the latest changes from the remote repository
without merging them into the current branch.

**Git Pull:** Downloads changes from the remote repository and
integrates them into the current branch.

**Git push:** Uploads local commits to a remote repository.

**Pull request:** A request to merge changes from one branch into
another branch after review.

## Step1: Cloning into your git repository

Clone the remote repository and open the cloned folder.

``` bash
git clone <repository-url>
cd <repository-folder>
ls
```

![Step 1 - Git repository cloning](Day-7_files/image001.png)

## Step2: Fetch

Commit changes in the README file in your Git repository on GitHub.

![Step 2 - Commit changes in README on GitHub](Day-7_files/image002.png)

Now download changes from the remote repository using **git fetch
origin** and see the commits.

``` bash
git fetch origin
git log --oneline main..origin/main
```

![Step 2 - Fetch remote changes](Day-7_files/image003.png)

But you will not be able to see the updated text in your local README
file yet.

``` bash
cat README.md
```

![Step 2 - Local README before pull](Day-7_files/image004.png)

## Step3: PULL

This helps to download changes from the remote repository and integrate
them into the main branch (current branch).

``` bash
git pull origin main
```

![Step 3 - Git pull command](Day-7_files/image005.png)

Now you will be able to see the updated text.

``` bash
cat README.md
```

![Step 3 - Updated README content](Day-7_files/image006.png)

## Step4: Push

It uploads commits to the remote repository.

Create a new file in another branch named `dev`.

``` bash
git switch -c dev
touch collaboration.txt
```

![Step 4 - Create a new file in dev branch](Day-7_files/image007.png)

Add the file and commit changes.

``` bash
git add collaboration.txt
git commit -m "Added collaboration file"
```

![Step 4 - Add and commit changes](Day-7_files/image008.png)

Push it into the remote repository.

``` bash
git push -u origin dev
```

![Step 4 - Push branch to remote repository](Day-7_files/image009.png)

In the remote repository, you will be able to see the commits.

![Step 4 - Commit visible on GitHub](Day-7_files/image010.png)

## Step5: Pull request

Open your repository and create a Pull Request. Select `main` as the
base branch and `dev` as the compare branch.

![Step 5 - Create a Pull Request](Day-7_files/image011.png)

Merge the Pull Request after reviewing the changes.

![Step 5 - Merge Pull Request](Day-7_files/image012.png)

![Step 5 - Confirm merge](Day-7_files/image013.png)

![Step 5 - Pull Request merged](Day-7_files/image014.png)

Now open the `main` branch and see whether the collaboration file is
available or not.

![Step 5 - Verify collaboration file in main
branch](Day-7_files/image015.png)

## Conclusion

Git Fetch downloads remote changes without merging them, Git Pull
downloads and integrates remote changes, Git Push uploads local commits
to the remote repository, and a Pull Request allows changes to be
reviewed and merged into another branch.
