# DAY-16 & DAY-17 – AWS CLI

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## Introduction

AWS provides two ways to interact with its services:

- **GUI (Graphical User Interface):** Allows users to interact with a computer using graphical elements such as icons, buttons, menus, and windows.
- **CLI (Command Line Interface):** Allows users to interact with a computer by typing text-based commands into a terminal or command prompt.

## 1. Installing AWS CLI

1. If you are using Windows, select **Windows** on the AWS CLI download page.
2. Select the **MSI installer** and download it.
3. Open the downloaded file and complete the installation.

![AWS CLI installation – Windows](Day-16&17_files/image001.png)

![AWS CLI MSI installer](Day-16&17_files/image002.png)

## 2. Creating an IAM User Group

1. Search for **IAM** in the AWS Console and open it.
2. Select **User groups** and choose **Create group**.
3. Enter a group name.
4. Attach the **AmazonS3FullAccess** permission policy and create the group.
5. Confirm that the user group has been created.

![Open IAM](Day-16&17_files/image003.png)

![Create IAM user group](Day-16&17_files/image004.png)

![Enter group name](Day-16&17_files/image005.png)

![Attach S3 permissions](Day-16&17_files/image006.png)

![IAM group created](Day-16&17_files/image007.png)

## 3. Creating an IAM User

1. Start creating a new IAM user.
2. Enter the user name and configure console credentials.
3. Add the user to the group created above.
4. Review the details and create the user.
5. Save the console sign-in details securely and download the CSV file if offered.
6. Open a new tab and sign in using the new user's credentials.
7. Change the temporary password.
8. Confirm that the user account is ready.

![Create IAM user](Day-16&17_files/image008.png)

![Enter user details and credentials](Day-16&17_files/image009.png)

![Add user to group](Day-16&17_files/image010.png)

![Create user](Day-16&17_files/image011.png)

![Save sign-in details](Day-16&17_files/image012.png)

![Sign in as the new user](Day-16&17_files/image013.png)

![Change password](Day-16&17_files/image014.png)

![User account created](Day-16&17_files/image015.png)

## 4. Creating an S3 Bucket Using the GUI

1. Sign in to the newly created user account.
2. Open Amazon S3 and choose **Create bucket**.
3. Enter a globally unique bucket name and create the bucket.
4. Confirm that the bucket appears in the bucket list.

![Create S3 bucket](Day-16&17_files/image016.png)

![S3 bucket settings](Day-16&17_files/image017.png)

![Bucket created](Day-16&17_files/image018.png)

## 5. Creating an Access Key

1. Open the IAM user and go to **Security credentials**.
2. Select **Create access key**.
3. Choose the **CLI** use case.
4. Continue and create the access key.
5. Copy the access key and secret access key and store them securely.

![IAM security credentials](Day-16&17_files/image019.png)

![Create access key](Day-16&17_files/image020.png)

![Choose CLI use case](Day-16&17_files/image021.png)

![Confirm access key creation](Day-16&17_files/image022.png)

![Access key created](Day-16&17_files/image023.png)

> **Security:** Never upload access keys, secret keys, passwords, or credential CSV files to GitHub or share them in screenshots. If a key is exposed, deactivate or delete it and create a replacement.

## 6. Configure AWS CLI

Open Git Bash or a terminal and run:

```bash
aws configure
```

Enter the following when prompted:

- AWS Access Key ID
- AWS Secret Access Key
- Default region name
- Default output format: `json`

![AWS CLI configuration](Day-16&17_files/image024.png)

### Verify the configuration

```bash
aws sts get-caller-identity
```

This command displays the AWS account and identity associated with the configured credentials.

![Verify AWS identity](Day-16&17_files/image025.png)

## 7. List S3 Buckets

```bash
aws s3 ls
```

This command lists the S3 buckets available to the configured AWS identity.

![List S3 buckets](Day-16&17_files/image026.png)

## 8. Create an S3 Bucket Using CLI

The notes use the following command:

```bash
aws s3api create-bucket --bucket s3-demo-cli --region eu-north-1
```

For regions other than `us-east-1`, AWS requires a location constraint. Use this form when creating a bucket in `eu-north-1`:

```bash
aws s3api create-bucket \
  --bucket YOUR-UNIQUE-BUCKET-NAME \
  --region eu-north-1 \
  --create-bucket-configuration LocationConstraint=eu-north-1
```

Replace the placeholder with a globally unique bucket name. Verify the bucket in the CLI and AWS Console.

![Create bucket using CLI](Day-16&17_files/image027.png)

![Verify bucket in AWS Console](Day-16&17_files/image028.png)

## 9. View and Change Bucket Ownership Controls

View the current ownership controls:

```bash
aws s3api get-bucket-ownership-controls --bucket s3-demo-bucket-25-12
```

Set Object Writer ownership:

```bash
aws s3api put-bucket-ownership-controls \
  --bucket s3-demo-bucket-25-12 \
  --ownership-controls 'Rules=[{ObjectOwnership=ObjectWriter}]'
```

Verify the result in the AWS Console.

![Get bucket ownership controls](Day-16&17_files/image029.png)

![Set Object Writer ownership](Day-16&17_files/image030.png)

![Verify ownership controls in GUI](Day-16&17_files/image031.png)

## 10. View and Change Public Access Block Settings

Check the current public access block settings:

```bash
aws s3api get-public-access-block --bucket s3-demo-bucket-25-12
```

The following command disables all four public-access-block settings for this bucket:

```bash
aws s3api put-public-access-block \
  --bucket s3-demo-bucket-25-12 \
  --public-access-block-configuration '{
    "BlockPublicAcls": false,
    "IgnorePublicAcls": false,
    "BlockPublicPolicy": false,
    "RestrictPublicBuckets": false
  }'
```

Verify the settings in the AWS Console.

![Check public access block](Day-16&17_files/image032.png)

![Update public access block](Day-16&17_files/image033.png)

![Verify public access settings in GUI](Day-16&17_files/image034.png)

> **Security warning:** Disabling these protections can expose data if other permissions allow public access. Keep S3 Block Public Access enabled unless public access is explicitly required and approved.

## 11. View and Change Bucket ACL

View the bucket ACL:

```bash
aws s3api get-bucket-acl --bucket s3-demo-bucket-25-12
```

The notes demonstrate setting a public-read ACL:

```bash
aws s3api put-bucket-acl \
  --bucket s3-demo-bucket-25-12 \
  --acl public-read
```

Verify the result in the AWS Console.

![View bucket ACL](Day-16&17_files/image035.png)

![Set bucket ACL](Day-16&17_files/image036.png)

![Verify bucket ACL in GUI](Day-16&17_files/image037.png)

> **Security warning:** A public-read ACL can expose bucket contents. This operation may also be blocked when S3 Object Ownership is set to **Bucket owner enforced** or when account/bucket settings prohibit ACLs. Do not make a bucket public for practice unless you understand the impact.

## 12. Upload an Object to S3

Upload `file.txt` to the bucket:

```bash
aws s3 cp file.txt s3://s3-demo-bucket-25-12/
```

Verify that the object appears in the AWS Console.

![Upload file using AWS CLI](Day-16&17_files/image038.png)

![Verify uploaded object in GUI](Day-16&17_files/image039.png)

## 13. View and Change Object ACL

View the ACL of `file.txt`:

```bash
aws s3api get-object-acl \
  --bucket s3-demo-bucket-25-12 \
  --key file.txt
```

The notes demonstrate setting the object ACL to public-read:

```bash
aws s3api put-object-acl \
  --bucket s3-demo-bucket-25-12 \
  --key file.txt \
  --acl public-read
```

Verify the ACL in the AWS Console.

![View object ACL](Day-16&17_files/image040.png)

![Change object ACL](Day-16&17_files/image041.png)

![Verify object ACL in GUI](Day-16&17_files/image042.png)

## 14. Open the Object URL

Copy the object's URL from the AWS Console and open it in a new browser tab. The object will only be accessible if the relevant permissions and public-access settings allow it.

![Copy object URL](Day-16&17_files/image043.png)

![Open object URL](Day-16&17_files/image044.png)

## 15. Upload Multiple Files Using `sync`

Synchronize the current directory with the S3 bucket:

```bash
aws s3 sync . s3://s3-demo-bucket-25-12/
```

Verify the uploaded files in the AWS Console.

![Sync multiple files](Day-16&17_files/image045.png)

![Verify synchronized files](Day-16&17_files/image046.png)

## 16. Synchronize Files with an ACL

The notes demonstrate synchronizing files with a public-read ACL:

```bash
aws s3 sync . s3://s3-demo-bucket-25-12/ --acl public-read
```

Verify the results in the AWS Console. Use public-read only when public access is intentionally required and permitted.

![Sync files with ACL](Day-16&17_files/image047.png)

![Verify ACL on synchronized files](Day-16&17_files/image048.png)

## 17. Delete the S3 Bucket (Cleanup)

A bucket must be empty before it can be removed with the normal remove-bucket command:

```bash
aws s3 rb s3://s3-demo-bucket-25-12
```

To delete the bucket and all objects inside it:

```bash
aws s3 rb s3://s3-demo-bucket-25-12 --force
```

**Caution:** `--force` permanently deletes the objects in the bucket as well as the bucket. Confirm that the data is no longer needed before running it.

![Remove bucket](Day-16&17_files/image049.png)

![Force delete bucket contents](Day-16&17_files/image050.png)

Check whether the bucket still exists using the CLI and verify in the AWS Console.

![Check bucket after cleanup](Day-16&17_files/image051.png)

![Verify cleanup in GUI](Day-16&17_files/image052.png)

## Important Notes

- **GET** operations are used to view or retrieve the current configuration and permissions.
- **PUT** operations are used to create or update configuration and permissions.
- AWS CLI allows users to manage AWS services using commands from a terminal.
- Always protect IAM credentials and avoid granting public access unless it is necessary.

## Conclusion

In this practical, AWS CLI was installed and configured, an IAM group and user were created, and S3 buckets and objects were managed using CLI commands. The results were checked in the AWS Management Console (GUI).
