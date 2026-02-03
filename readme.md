# AWS EC2 Provisioning Using Console and Terraform

## 📌Overview
This focuses on understanding **AWS core services** and **Infrastructure as Code (IaC)** using **Terraform**. The objective is to provision an Amazon EC2 instance using two approaches:
1. Manual provisioning via AWS Management Console
2. Automated provisioning using Terraform

---

## AWS Core Concepts

### Amazon EC2 (Elastic Compute Cloud)
EC2 provides resizable compute capacity in the cloud. Instances are launched using Amazon Machine Images (AMIs) and can be customized using instance types based on CPU, memory, and networking requirements.

### Regions and Availability Zones
- **Region**: A geographically isolated AWS location (e.g., `us-east-1`)
- **Availability Zone (AZ)**: One or more isolated data centers within a region designed for high availability and fault tolerance

### Amazon Machine Image (AMI)
An AMI is a pre-configured template containing the operating system and required configurations used to launch EC2 instances.

### Security Groups
Security Groups act as stateful virtual firewalls that control inbound and outbound traffic to EC2 instances.

### IAM (Identity and Access Management)
IAM is used to securely manage access to AWS resources using policies, users, and roles.

---

## EC2 Provisioning via AWS Management Console

### Steps Performed
1. Logged into the **AWS Management Console**
2. Navigated to **EC2 → Launch Instance**
3. Selected **Amazon Linux 2 AMI**
4. Chose instance type: `t2.micro`
5. Configured key pair for SSH access
6. Created a Security Group with:
   - Inbound rule: SSH (TCP 22)
7. Launched the instance

### Verification
- Instance state: `running`
- Public IPv4 assigned
- Instance reachable via SSH

---

## EC2 Provisioning Using Terraform

### Infrastructure as Code (IaC)
Terraform enables declarative infrastructure management, allowing cloud resources to be version-controlled and reproducible.

---

### Directory Structure
terraform-ec2/
├── main.tf
├── provider.tf
├── variables.tf
└── Output.tf

-Terraform Workflow
terraform init    # Initializes provider plugins
terraform plan    # Shows execution plan
terraform apply   # Provisions infrastructure

terraform destroy # Cleanup the infrastructure

Terraform maintains the infrastructure state using a state file (terraform.tfstate), enabling accurate tracking and lifecycle management of resources.

