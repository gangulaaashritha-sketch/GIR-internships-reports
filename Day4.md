# DAY-4 – Amazon VPC and Networking

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

---

## Amazon VPC and Networking

- **VPC:** Virtual Private Machine
- **CIDR:** Classless Inter Domain Routing
- From a CIDR block, we get IP addresses.

### Components needed for a VPC

#### 1. Subnet

- Subnets are defined by their IP ranges.
- Subnets are private by default when created.
- When a public route table is connected to subnets, they become public subnets.
- Private subnets cannot be accessed by anyone outside.
- Private subnets can communicate with each other because they are in the same network.

#### 2. Route table

- Route tables guide which subnets can be accessed.
- They are private by default when created.
- When connected with an Internet Gateway, they become public.

#### 3. Internet Gateway

---

## Creating a VPC

**Step 1:** Search for VPC in the Amazon Console and click on it.

![Search for VPC](./Day-4_files/image001.png)

**Step 2:** Click on **Create VPC**.

![Create VPC](./Day-4_files/image002.png)

**Step 3:** Click on **My VPC** and give the VPC a name.

![Name the VPC](./Day-4_files/image003.png)

**Step 4:** Enter the IPv4 CIDR block as `108.0.0.0/24` and keep the remaining options as they are.

- `24` is the subnet mask bit.

![Enter IPv4 CIDR block](./Day-4_files/image004.png)

**Step 5:** Click on **Create VPC**.

![Create the VPC](./Day-4_files/image005.png)

### The VPC

![Created VPC](./Day-4_files/image006.png)

---

## Creating Subnets

**Step 1:** Click on **Create subnet**.

![Create subnet](./Day-4_files/image007.png)

**Step 2:** Select the VPC ID that you created above.

![Select VPC ID](./Day-4_files/image008.png)

**Step 3:** Create four subnets. For each subnet:

- Give the subnet a name.
- Choose the Availability Zone.
- Enter the subnet CIDR IP.

### Subnet 1

![Subnet 1](./Day-4_files/image009.png)

### Subnet 2

![Subnet 2](./Day-4_files/image010.png)

### Subnet 3

![Subnet 3](./Day-4_files/image011.png)

### Subnet 4

![Subnet 4](./Day-4_files/image012.png)

**Step 4:** Click on **Create subnets**.

### The subnets

![Created subnets](./Day-4_files/image013.png)

---

## Creating Route Tables

**Step 1:** Click on **Create route table**.

![Create route table](./Day-4_files/image014.png)

**Step 2:** Give the route table a name and choose the VPC.

### Route table 1

![Route table 1](./Day-4_files/image015.png)

### Route table 2

![Route table 2](./Day-4_files/image016.png)

**Step 3:** Click on **Create route tables**.

### The route tables

![Created route tables](./Day-4_files/image017.png)

---

## Creating an Internet Gateway

**Step 1:** Click on **Create internet gateway**.

![Create Internet Gateway](./Day-4_files/image018.png)

**Step 2:** Give it a name and click on **Create**.

![Name and create Internet Gateway](./Day-4_files/image019.png)

### The Internet Gateways

![Created Internet Gateway](./Day-4_files/image020.png)

### Connecting the Internet Gateway

1. Attach the Internet Gateway to the VPC by clicking **Actions**, then **Attach to a VPC**.

   ![Attach Internet Gateway to VPC](./Day-4_files/image021.png)

2. Connect the Internet Gateway to the public route table.

   ![Connect Internet Gateway to public route table](./Day-4_files/image022.png)

3. Connect the public route table to the two public subnets.
