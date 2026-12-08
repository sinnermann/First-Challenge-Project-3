# Step-by-Step Walkthrough: Building an Amazon VPC

This guide walks through creating an isolated **Amazon VPC**, configuring a **Public Subnet** with auto-assigned public IPv4 addresses, and attaching an **Internet Gateway**—first via the **AWS Management Console**, and then programmatically via **AWS CloudShell (AWS CLI)**.

---

## Architecture Diagram

![Architecture Diagram](images/architecture.png)

---

## Part 1: AWS Management Console Implementation

### Step 1: Inspect the VPC Dashboard & Default VPC

1. Sign in to the AWS Management Console, select your target region (**Frankfurt `eu-central-1`**), and open the **VPC Dashboard**.
2. Click **Your VPCs** in the left navigation menu to inspect the pre-provisioned **Default VPC** (`vpc-00b5604475b1627aa`).
   - _Why this matters:_ AWS creates a default VPC in every region so beginners can launch EC2 instances immediately. Creating a custom VPC provides strict network isolation, custom IP ranges, and granular traffic rules.

![VPC Dashboard](images/vpc_dashboard.png)

![Default VPC](images/default-VPC.png)

---

### Step 2: Create a Custom VPC

1. Click **Create VPC** in the top-right corner.
2. Select **VPC only** to configure each networking layer manually.
3. Configure the VPC settings:
   - **Name tag:** `First-VPC-Project-Challenge`
   - **IPv4 CIDR block:** `IPv4 CIDR manual input`
   - **IPv4 CIDR:** `10.0.0.0/16`
   - **IPv6 CIDR block:** `No IPv6 CIDR block`
   - **Tenancy:** `Default`
4. Click **Create VPC** and confirm its state shows **Available**.

![VPC Setup](images/VPC-setup.png)

![Created VPC](images/createdVPC.png)

---

### Step 3: Create a Public Subnet & Enable Auto-Assign Public IPv4

1. Click **Subnets** in the left navigation pane (displaying the 3 default subnets across Availability Zones) and click **Create subnet**.

![Available Subnets](images/availableSubnets.png)

2. Under **VPC ID**, select **`First-VPC-Project-Challenge`**.
3. Configure the subnet settings:
   - **Subnet name:** `ProjectChallengePublic1`
   - **Availability Zone:** `eu-central-1a`
   - **IPv4 VPC CIDR block:** `10.0.0.0/16`
   - **IPv4 subnet CIDR block:** `10.0.0.0/24`
4. Click **Create subnet**.

![Create Subnet](images/CreateSubnet1.png)

![Created Subnet](images/CreatedSubnet.png)

#### Enable Auto-Assign Public IPv4 Addresses

By default, EC2 instances launched into a new custom subnet only receive private IP addresses. To ensure instances launched here automatically receive a public IPv4 address:

1. Select the checkbox next to **`ProjectChallengePublic1`**.
2. Click **Actions** → **Edit subnet settings**.
3. Check **Enable auto-assign public IPv4 address** and click **Save**.

![Auto-Assign Public IPv4 Addresses](images/auto-assign-IP-addresses.png)

---

### Step 4: Create & Attach an Internet Gateway

1. Click **Internet gateways** in the left navigation pane (showing the default internet gateway attached to the default VPC) and click **Create internet gateway**.

![Default Internet Gateway](images/defaultGateway.png)

2. Set the **Name tag** to `ProjectChallengeIG` and click **Create internet gateway** (initial state: `Detached`).

![Created Internet Gateway](images/IG.png)

3. Select **`ProjectChallengeIG`** → click **Actions** → **Attach to VPC**.
4. Select **`First-VPC-Project-Challenge`** and click **Attach internet gateway** (state updates to `Attached`).

![Attach Internet Gateway to VPC](images/attach-IG-to-VPC.png)

![Internet Gateway Attached](images/attached-to-VPC.png)

---

## Part 2: AWS CloudShell (AWS CLI) Automation

### Step 1: Create the VPC, Subnet & Internet Gateway via CLI

Open **AWS CloudShell** from the top navigation bar and run the following commands:

```bash
# 1. Create a custom VPC and print its VPC ID
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/24 \
  --query 'Vpc.VpcId' \
  --output text \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=VPC-Challenge-Project}]'

# 2. Create a subnet inside the new VPC (replace with your returned VPC ID)
aws ec2 create-subnet \
  --vpc-id vpc-0ecb2706e6f9015c0 \
  --cidr-block 10.0.0.0/24

# 3. Create an Internet Gateway and print its IGW ID
aws ec2 create-internet-gateway \
  --query 'InternetGateway.InternetGatewayId' \
  --output text \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=VPC-Project-InetGateway}]'

# 4. Attach the Internet Gateway to the VPC
aws ec2 attach-internet-gateway \
  --vpc-id vpc-0ecb2706e6f9015c0 \
  --internet-gateway-id igw-0d5cd1b3149f6cccc
```

### Step 2: Verify Topology in the Resource Map

Open **Your VPCs**, select **`VPC-Challenge-Project`**, and click the **Resource map** tab to confirm the VPC, subnet (`subnet-00444c548ac67e276`), route table, and attached Internet Gateway (`igw-0d5cd1b3149f6cccc`).

![VPC Resource Map](images/ResourceMap.png)

![Attached CLI Internet Gateway](images/createdVPC2.png)

---

### Step 3: Clean Up Resources (Dependency-Safe Teardown Order)

Delete the CLI-created resources in strict reverse dependency order:

```bash
# 1. Detach the Internet Gateway from the VPC
aws ec2 detach-internet-gateway \
  --internet-gateway-id igw-0d5cd1b3149f6cccc \
  --vpc-id vpc-0ecb2706e6f9015c0

# 2. Delete the Internet Gateway
aws ec2 delete-internet-gateway \
  --internet-gateway-id igw-0d5cd1b3149f6cccc

# 3. Delete the Subnet
aws ec2 delete-subnet \
  --subnet-id subnet-00444c548ac67e276

# 4. Delete the VPC
aws ec2 delete-vpc \
  --vpc-id vpc-0ecb2706e6f9015c0
```
