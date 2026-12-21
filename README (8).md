# DAY-14: NAT Gateway

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## Definitions

### VPC
A VPC (Virtual Private Cloud) is a logically isolated virtual network in AWS where you can launch and manage AWS resources such as EC2 instances, databases, and other services.

### Subnet
A subnet is a smaller division of a VPC network.

- It divides a VPC into smaller networks.
- Each subnet belongs to one Availability Zone.
- Subnets can be public or private.

### Route Table
A route table is a set of rules that determines where network traffic from a subnet should go.

- It controls the direction of network traffic.
- It contains destination IP ranges and targets.
- Each subnet must be associated with a route table.

### Internet Gateway
An Internet Gateway is a VPC component that allows communication between resources in a VPC and the internet.

### NAT Gateway
A NAT Gateway allows resources in a private subnet to access the internet without allowing the internet to directly initiate connections to those resources.

- It is generally created in a public subnet.
- It uses an Elastic IP for public internet connectivity.
- It allows outbound internet access from private subnets.
- It prevents unsolicited inbound internet connections to private instances.

### Elastic IP
An Elastic IP is a static public IPv4 address provided by AWS that you can allocate to your AWS account.

- It can be associated with supported AWS resources.
- It is commonly used with NAT Gateways.

## Steps to Create a NAT Gateway

### Step 1: Open the AWS Console
Open the AWS Management Console and click on **VPC**.

![Open VPC in AWS Console](DAY14_files/image001.png)

### Step 2: Create a VPC
Create a new VPC.

![Create VPC](DAY14_files/image002.png)

Give the VPC a name and enter an IPv4 CIDR block.

![Enter VPC name and IPv4 CIDR](DAY14_files/image003.png)

### Step 3: Create the VPC
Keep the remaining settings as they are and create the VPC.

![Create VPC with remaining settings](DAY14_files/image004.png)

### Step 4: Create and Attach an Internet Gateway
Create an Internet Gateway, select the newly created VPC, and attach the Internet Gateway to it.

![Create and attach Internet Gateway](DAY14_files/image005.png)

### Step 5: Create Two Subnets
Create two subnets: one public subnet and one private subnet.

**Public subnet:** Select an Availability Zone and enter the IPv4 CIDR block.

![Create public subnet](DAY14_files/image006.png)

**Private subnet:**

![Create private subnet](DAY14_files/image007.png)

### Step 6: Create Route Tables
Create a public route table and a private route table. Give each route table a name and select the VPC.

**Public route table:**

![Create public route table](DAY14_files/image008.png)

**Private route table:**

![Create private route table](DAY14_files/image009.png)

### Step 7: Create a NAT Gateway
Start creating the NAT Gateway.

![Create NAT Gateway](DAY14_files/image010.png)

Allocate an Elastic IP and create the NAT Gateway.

![Allocate Elastic IP and create NAT Gateway](DAY14_files/image011.png)

### Step 8: Configure Route Table Associations and Routes

In the route tables section, open **Subnet associations** for the private route table and associate the private subnet.

![Private route table subnet associations](DAY14_files/image012.png)

Add a route to the NAT Gateway for internet-bound traffic and save the changes.

![Add NAT Gateway route](DAY14_files/image013.png)

Open the public route table, associate the public subnet, and add a route to the Internet Gateway. Save the changes.

![Public route table and Internet Gateway route](DAY14_files/image014.png)

### Step 9: Create and Test EC2 Instances
Create two EC2 instances: one in the public subnet and another in the private subnet.

Connect to the public instance and check whether it can access the internet.

![Connect to public EC2 instance](DAY14_files/image015.png)

Copy the `.pem` key into Notepad as shown in the practical.

![Copy PEM key](DAY14_files/image016.png)

![PEM key details](DAY14_files/image017.png)

Now connect to the private instance from the same terminal. After connecting, you should see the different IP addresses.

![Connect to private EC2 instance](DAY14_files/image018.png)
