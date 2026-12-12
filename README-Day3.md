# GIR Technologies Internship

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

# DAY-3

## S3 – Simple Storage Service

- It is an object-level storage service.
- Its purpose is to store files, logs, images, videos, etc.
- It can also store static websites.
- 99.99% durability (no fear of data loss).
- It gives high availability.

## Steps to Create Buckets

**Step 1:** Search for S3 and click on **Create buckets**.

![Step 1 – Search S3 and create bucket](./Day-3%20GIR_files/image001.gif)

**Step 2:** Click on **General purpose**, as it is recommended.

- Directory is only for one Availability Zone.

![Step 2 – General purpose bucket](./Day-3%20GIR_files/image002.jpg)

**Step 3:** Choose the bucket namespace.

- **Global Namespace:** The name must be unique across all regions.
- **Account regional Namespace:** Across your account, the name must be unique.

**Step 4:** ACLs disabled on object ownership (i.e. all objects are owned by this account only).

![Step 4 – Object ownership](./Day-3%20GIR_files/image003.jpg)

**Step 5:** Block all public access.

**Step 6:** Keep the remaining settings as they are and click **Create bucket**.

![Create bucket settings](./Day-3%20GIR_files/image004.jpg)

![Bucket created](./Day-3%20GIR_files/image005.jpg)

**Step 7:** Upload objects.

![Upload objects](./Day-3%20GIR_files/image006.jpg)

![Uploaded objects](./Day-3%20GIR_files/image007.jpg)

**Step 8:** Click on the file, copy the object URL, and search for it in the browser.

![Copy object URL](./Day-3%20GIR_files/image008.jpg)

### On searching

![Object URL search result](./Day-3%20GIR_files/image009.jpg)

This happened because we didn’t give bucket and object permissions.

**Step 9:** Now give the bucket and object permissions.

### Bucket permissions

**Step 1:** Click on **Permissions**.

![Bucket permissions](./Day-3%20GIR_files/image010.jpg)

**Step 2:** Disable all **Block public access** settings.

**Step 3:** Enable ACLs.

![Enable ACLs](./Day-3%20GIR_files/image011.jpg)

![ACL settings](./Day-3%20GIR_files/image012.jpg)

**Step 4:** Save changes.

### Object permissions

**Step 1:** Click on the object inside your bucket and click on **Permissions**.

![Object permissions](./Day-3%20GIR_files/image013.jpg)

**Step 2:** Edit ACLs and give public access.

![Edit ACLs and give public access](./Day-3%20GIR_files/image014.jpg)

**Step 3:** Save changes.

**Step 10:** Now copy the URL and search for it in the browser.

![Open object URL](./Day-3%20GIR_files/image015.jpg)

![Bucket and object overview](./Day-3%20GIR_files/image016.jpg)

The diagram identifies the section holding all your containers (buckets), the specific bucket you created, and the object present in that bucket.
