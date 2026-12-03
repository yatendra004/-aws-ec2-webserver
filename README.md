# Creating an Amazon EC2 Instance and Hosting a Web Server

## Aim
To successfully launch an Amazon EC2 Instance and host an Apache web server displaying a custom homepage.

## Requirements
* AWS Management Console Access (Region: us-east-1)
* Amazon Linux 2023 AMI & t2.micro instance type
* Key pair (`vockey`)
* Lab VPC & Public Subnet

## Architecture Overview
1. **EC2 Instance:** Acts as our virtual computer in the cloud.
2. **User Data Script:** Automated the installation and execution of the Apache (`httpd`) server upon boot.
3. **Security Group:** Configured as a virtual firewall allowing inbound **HTTP (Port 80)** traffic from anywhere (`0.0.0.0/0`).

## Deployment Steps
1. Launched a `t2.micro` instance named **Web Server** using the Amazon Linux 2023 AMI.
2. Attached the `vockey` key pair and selected **Lab VPC / PublicSubnet1**.
3. Injected the automated bash installation script via the **User Data** field under Advanced Details.
4. Monitored the server initialization until it successfully passed **2/2 status checks**.
5. Edited the inbound rules of the **Web Server Security Group** to accept public HTTP traffic on port 80.

## Lab Result
By entering the instance's **Public IPv4 Address** into a web browser, the webpage successfully loaded showing:
> **Hello From Your Web Server!**
