# GIR Technologies Internship

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## Day 2 Report

## EC2 Pricing Models

1. **On Demand**
   - Re-claim is not possible.
   - No long-term commitment.
   - Pay for what you use.

2. **Spot Instance**
   - During high demand it can be used.
   - It can be re-claimed.
   - They give time notice and discounts.

3. **Reserved Instances**
   - Pre-paid.
   - Up to 72% off.
   - Instance type matters.
   - Range: 1–3 years.

4. **Savings Plan**
   - Hourly plans.
   - Up to 72% discount.

## Creating a Spot Instance

**Step 1:** Open Advanced Details.

![Step 1 – Open Advanced Details](./Day-2%20GIR_files/image001.jpg)

**Step 2:** Choose Purchasing Options, select Spot Instances, and click **Customize Spot Instance Options**.

![Step 2 – Customize Spot Instance Options](./Day-2%20GIR_files/image002.jpg)

**Step 3:** Select **No Maximum Price** and **No Request Expiry Date**.

![Step 3 – Spot Instance options](./Day-2%20GIR_files/image003.jpg)

**Step 4:** Click **Launch Instance** and open **Instances**.

![Step 4 – Launch instance](./Day-2%20GIR_files/image004.jpg)

![Launched instance](./Day-2%20GIR_files/image005.jpg)

## How to Stop a Spot Instance

**Step 1:** In **Instances**, go to **Spot Requests**.

![Step 1 – Spot Requests](./Day-2%20GIR_files/image006.jpg)

**Step 2:** Select the Spot Instance, click **Actions**, and choose **Cancel Request**.

![Step 2 – Cancel request](./Day-2%20GIR_files/image007.jpg)

**Step 3:** Go to **Instances**, select the Spot Instance, and under **Instance State**, click **Stop Instance**.

![Step 3 – Stop instance](./Day-2%20GIR_files/image008.jpg)

## Linux Commands

| Command | Purpose (as recorded in the report) |
|---|---|
| `pwd` | To know the directory |
| `ls` | Listing all files |
| `ls -a` | Gives present directory |
| `ls -la` | Long information about the files |
| `cd .` | Takes us to present directory |
| `cd ..` | Takes us to previous directory |
| `sudo -i` | Changes to root |
| `touch <filename>` | To create multiple files |
| `nano` | Text editor; also used to create files |
| `echo` | To display message on the screen/text editor |
| `mkdir` | To create a directory |

![Linux permissions example](./Day-2%20GIR_files/image009.jpg)

## Linux File Permissions for USERS,GROUP & OTHERS respectively

The permission notation shown in the report:

- `d`: Directory
- `r`: Read
- `w`: Write
- `x`: Execute
- `U`: Users
- `G`: Group
- `O`: Other users

There are two types of notations:

### 1. Symbolic notation

- `U-X`: Execute permission is removed for users.
- `G+X`: Execute permission is added for group.
- `O=W`: Others have only write permission.

### 2. Octal notation

- `r` → `4`
- `w` → `2`
- `x` → `1`

**`chmod 755`:** Indicates that users have all permissions, while group and others have read and execute permissions.

**`777`:** It is a dangerous permission.
