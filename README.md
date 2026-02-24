# Highly Available AWS Web Architecture

## Overview
This project demonstrates the automated deployment of a secure and highly available web architecture on Amazon Web Services (AWS) using Infrastructure as Code (AWS CloudFormation). 

The infrastructure follows the principle of least privilege, making sure that compute and database resources are isolated from the public internet while remaining accessible via a load balancer.

## Architecture Highlights
* **High Availability:** Resources are distributed across two Availability Zones (AZs) to ensure continuity in case of an AZ-level failure.
* **Defense-in-Depth Security:**
  * **Public Subnets:** Application Load Balancer (ALB) and NAT Gateway.
  * **Private Subnets:** EC2 web servers, protected from direct internet exposure. Outbound traffic is routed through the NAT Gateway.
  * **Database Subnets:** The RDS MySQL instance is isolated in its own subnet group, inaccessible from the internet.
* **Strict Traffic Routing:** Security Groups ensure the ALB only accepts HTTP traffic from the internet, EC2 instances only accept traffic from the ALB, and the RDS database only accepts queries from the EC2 instances.

## Technologies Used
* **AWS Services:** CloudFormation, VPC, EC2, Application Load Balancer (ALB), NAT Gateway, RDS (MySQL).

## How to Deploy
1. Clone this repository or download the `cloudformation-architecture.yaml` file.
2. Log in to your AWS Management Console and navigate to **CloudFormation**.
3. Click **Create stack**.
4. Select **Upload a template file**, choose the `.yaml` file, and click Next.
5. Provide a stack name and proceed through the prompts to create the stack.
6. When deployment is complete (`CREATE_COMPLETE`), navigate to the **Outputs** tab to retrieve the public DNS URL of the Application Load Balancer to view the live web servers.
