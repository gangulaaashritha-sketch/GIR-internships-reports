# DAY-15: AWS IAM (Identity and Access Management)

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## 1. Introduction to IAM

**IAM (Identity and Access Management)** is an AWS service used to securely manage users, groups, roles, and permissions to access AWS resources.

## 2. Basic IAM Concepts

### IAM User
- Represents an identity.
- Can have credentials.
- Used for individual access.

### IAM Group
- Contains multiple users.
- Does not have login credentials.
- Used to manage permissions collectively.

### IAM Role
- Provides temporary permissions.
- Can be assumed by trusted identities.
- Used for temporary or delegated access.

### IAM Policy
An **IAM Policy** is a document in AWS that defines permissions. It specifies which actions are allowed or denied on AWS resources.

## 3. Practical: Creating an IAM User and Assigning Permissions

### Step 1: Open IAM
Search for **IAM** in the AWS Console and open the IAM service.

![Open IAM](Day15_files/image001.png)

### Step 2: Create a user
Choose **Users** and start creating an IAM user.

![Open IAM users](Day15_files/image002.png)

![Create user](Day15_files/image003.png)

### Step 3: Enter the user details
Enter the username, select access to the AWS Management Console, and click **Next**.

![Enter user details](Day15_files/image004.png)

### Step 4: Continue without attaching a policy
Select **Attach policies directly**. Do not select a policy at this stage, then click **Next**.

![Attach policies directly](Day15_files/image005.png)

### Step 5: Create the user
Review the details and click **Create user**.

![Create user](Day15_files/image006.png)

### Step 6: Save the sign-in details securely
Copy the username and password and store them securely.

![User sign-in details](Day15_files/image007.png)

> **Security note:** Never publish passwords, access keys, or other credentials in a GitHub repository or README file.

### Step 7: Sign in as the new user
Open the sign-in URL in another browser tab. Enter the username and password, then sign in.

![Sign in as IAM user](Day15_files/image008.png)

### Step 8: Change the password
Change the initial password and log in.

![Change password](Day15_files/image009.png)

### Step 9: Open the user console
After signing in, the new user reaches the AWS console.

![User console](Day15_files/image010.png)

### Step 10: Try accessing Amazon S3
Open **S3** and try to upload objects.

![Open S3](Day15_files/image011.png)

The user cannot perform the requested actions because no permissions have been assigned yet.

### Step 11: Open the user's permissions
Return to the administrator account, open the **DEV** user, go to **Permissions**, and choose **Create inline policy**.

![Open user permissions](Day15_files/image012.png)

![Create inline policy](Day15_files/image013.png)

### Step 12: Add the policy
Configure and add the required policy permissions.

![Configure policy](Day15_files/image014.png)

![Review policy](Day15_files/image015.png)

### Step 13: Verify the permissions
Refresh the user console and try creating an S3 bucket.

![Create S3 bucket](Day15_files/image016.png)

The user is now able to create a bucket because the required permissions have been granted.

## 4. Conclusion

IAM helps administrators securely control access to AWS resources. In this practical, an IAM user was created, access was tested before permissions were assigned, and an inline policy was added. After the policy was attached, the user could perform the permitted S3 action.
