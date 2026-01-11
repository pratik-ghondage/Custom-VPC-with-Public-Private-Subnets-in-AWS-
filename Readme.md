# Implementing a Custom VPC with Public & Private Subnets in AWS (Step-by-Step)

## Introduction

In modern cloud architectures, security and controlled access play a critical role. Instead of exposing all servers directly to the internet, AWS allows us to design isolated network environments using Virtual Private Cloud (VPC).

In this project, I implemented a custom VPC with public and private subnets, where:

- The web server is placed in a public subnet  
- The database server is placed in a private subnet for security  
- A jump server (bastion host) is used to securely access private resources  

A jump server is an EC2 instance deployed in a public subnet that acts as a secure entry point to access private instances. This prevents exposing sensitive resources like databases directly to the internet.

Keeping the database in a private subnet is extremely important because:

- Databases store sensitive data  
- They should not be accessible from public networks  
- Access should be limited only to trusted internal resources  

This project demonstrates how AWS networking components work together to build a secure, scalable, and production-ready infrastructure.

## Project Objectives

The main objectives of this project are:

- To create a custom VPC instead of using the default VPC  
- To understand the difference between public and private subnets  
- To deploy EC2 instances in both subnets  
- To implement a jump server for secure private instance access  
- To configure Internet Gateway for public subnet connectivity  
- To configure NAT Gateway for private subnet outbound internet access  

## Architecture Overview

The architecture is designed using standard AWS networking principles.

![Myimage](./images/Custom_VPC.jpg)

### Components Used

- Custom VPC (CIDR Block: 10.0.0.0/16)  

- Public Subnet (CIDR Block: 10.0.0.0/20)  
  Hosts: Web Server, Jump Server  
  Internet access via Internet Gateway  

- Private Subnet (CIDR Block: 10.0.16.0/20)  
  Hosts: Database Server  
  No direct internet access  

- Internet Gateway (IGW)  
  Enables inbound and outbound internet access for public subnet  

- NAT Gateway  
  Allows private subnet instances to access the internet outbound only  
  Prevents inbound internet traffic  

- Route Tables  
  Public subnet route table: (0.0.0.0/0 → Internet Gateway)  
  Private subnet route table: (0.0.0.0/0 → NAT Gateway)  

## Traffic Flow Summary

- Internet → Internet Gateway → Public EC2 (Web / Jump Server)  
- Public EC2 → Private EC2 (SSH access)  
- Private EC2 → NAT Gateway → Internet (outbound only)  

## Step-by-Step Implementation

### 1. Create a Custom VPC

- VPC Name: Test_VPC  
- CIDR Block: 10.0.0.0/16  

This CIDR block allows up to 65,536 IP addresses, sufficient for scaling.

![Myimage](./images/VPC.png)

### 2. Create Subnets Inside the VPC

#### Public Subnet

- Name: Test_VPC_Public_Subnet  
- CIDR Block: 10.0.0.0/20  
- Enable: Auto-assign Public IPv4 Address  

This setting ensures that instances launched here automatically receive a public IP.


#### Private Subnet

- Name: Test_VPC_Private_Subnet  
- CIDR Block: 10.0.16.0/20  

Instances here will not receive public IPs.

![Myimage](./images/Subnets.png)

### 3. Create and Attach Internet Gateway

- Created an Internet Gateway  
- Attached it to Test_VPC  

#### Route Table Update (Main Route Table)

Added:  
0.0.0.0/0 → Internet Gateway  

This enables internet access for the public subnet.

![Myimage](./images/IG.png)

### 4. Launch EC2 Instances

#### Public EC2 (Web / Jump Server)

- Subnet: Test_VPC_Public_Subnet  
- Public IP: Enabled  
- Used for:
  - Hosting a web server  
  - Acting as a jump server for private EC2 access  

#### Private EC2 (DB Server)

- Subnet: Test_VPC_Private_Subnet  
- Public IP: Disabled  
- Accessible only via the public EC2  

![Myimage](./images/EC2_Instances.png)

### 5. Configure Web Server on Public EC2

SSH into the Public EC2 and run:

```
sudo yum install httpd -y
sudo systemctl enable httpd
sudo systemctl start httpd
cd /var/www/html/
sudo vim index.html
```

Add:

```
<h1>Hello</h1>
```

The web server is now accessible from the browser using the public IP.


![Myimage](./images/Configure_Web_Server.png)

### 6. Access Private EC2 Using Jump Server

From the Public EC2, SSH into the Private EC2:

```
ssh -i key-pair ec2-user@<private-ip>
```

- Successfully accessed the private instance  
- Verified directory access  

![Myimage](./images/Access_Private_EC2.png)

### 7. Verify No Internet Access in Private Subnet

Tried installing MariaDB on the private EC2:

```
sudo yum install mariadb105-server -y
```

- Failed — expected behavior  
- No internet access in private subnet  

This confirms network isolation is working correctly.

### 8. Create NAT Gateway for Private Subnet

- Created a NAT Gateway in the Public Subnet  
- Associated it with an Elastic IP  

#### Route Table Update (Private Route Table)

Added:  
0.0.0.0/0 → NAT Gateway  

- This allows outbound internet access from the private subnet  
- Still prevents inbound internet access  

![Myimage](./images/NAT.png)

### 9. Verify Internet Access from Private EC2

After NAT Gateway setup:

```
sudo yum install mariadb105-server -y
ping google.com
```

- MariaDB installed successfully  
- Internet connectivity confirmed via NAT Gateway  

![Myimage](./images/Verify_Internet_Access.png)

## Conclusion

This project successfully demonstrates how to build a secure and scalable AWS network architecture using a custom VPC with public and private subnets. By using a jump server for controlled access and keeping the database in a private subnet, the setup follows AWS best practices for security. The implementation of Internet Gateway and NAT Gateway clearly shows how traffic flow is managed in real-world environments, making this project a strong foundation for understanding AWS VPC networking in production scenarios.

