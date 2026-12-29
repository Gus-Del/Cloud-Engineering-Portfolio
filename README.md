# Cloud Engineering Portfolio

Welcome to my cloud engineering portfolio. This repository documents my hands-on projects, labs, architecture designs, scripts, and technical learning as I build practical experience in cloud infrastructure, Linux administration, networking, automation, and security.

Drawing on my insurance industry background, these projects demonstrate practical skills in cloud infrastructure, databases, automation, and access security relevant to supporting insurance operations and protecting business data.


### [AWS EC2 and Linux Fundamentals](https://github.com/Gus-Del/Cloud-Engineering-Portfolio/tree/main/01-AWS-EC2-Linux-Project)

In this project, I:

- Created and configured an AWS EC2 security group.
- Launched an Ubuntu Server 24.04 LTS EC2 instance.
- Connected securely from Windows using SSH and a private key.
- Created Linux directories and files from the command line.
- Managed file permissions with `chmod`.
- Wrote and executed a Bash script.
- Archived and compressed files with `tar` and `gzip`.

### [EC2 MySQL Lab: one_percent](https://github.com/Gus-Del/Cloud-Engineering-Portfolio/tree/main/ec2-mysql-one-percent)

In this project, I:

- Launched an Ubuntu t3.micro EC2 instance named database-server
- Installed and ran MySQL 8
- Created database one_percent with coffee_table, customer_name, and customer_order
- Restricted SSH inbound to my IP only
- Terminated the instance when the lab was finished

### [AWS IAM Access Design](https://github.com/Gus-Del/Cloud-Engineering-Portfolio/tree/main/aws-iam-access-design)

In this project, I:

- Created an IAM user and a developer group with shared permissions.
- Configured an EC2 IAM role for S3 access without storing access keys on the instance.
- Tested S3 access from EC2 using `aws s3 ls`.
- Created a custom policy granting read access to one market-data bucket.
- Enabled multi-factor authentication (MFA) for the IAM user.
- Terminated the test instance and documented the work with screenshots and a JSON policy.


### [Ansible NGINX Web Fleet](https://github.com/Gus-Del/Cloud-Engineering-Portfolio/tree/main/ansible-nginx-web-fleet)

In this project, I:

- Used Terraform to provision one Ansible control node and three Amazon Linux 2023 web servers (t3.micro)
- Configured a dedicated control node so configuration management stays separate from the application hosts
- Wrote an Ansible inventory and playbook for Amazon Linux (using `dnf`)
- Installed and started NGINX on all three web servers from the control node
- Managed SSH keys securely (private key copied to the control node and locked down with `chmod 400`)
- Verified NGINX was active on the web servers
- Stopped the instances after verification to avoid ongoing charges

This project shows repeatable infrastructure provisioning with Terraform and configuration management with Ansible.


### [Terraform EC2 and S3](https://github.com/Gus-Del/Cloud-Engineering-Portfolio/tree/main/terraform-aws-ec2-s3)

In this project, I:

- Wrote Terraform configuration to provision an Amazon Linux 2023 EC2 instance (t3.micro) and an S3 bucket
- Refactored the EC2 instance into a reusable module
- Performed an in-place update by changing the instance Name tag (plan showed 1 to change)
- Used `force_destroy` on the S3 bucket so cleanup would not fail
- Ran `terraform destroy` to remove all resources cleanly
- Kept no access keys, state files, or secrets in the repository

This project demonstrates infrastructure-as-code principles: defining desired state, applying changes, and destroying resources when finished.


### [Dockerized Flask App with Kubernetes](https://github.com/Gus-Del/Cloud-Engineering-Portfolio/tree/main/docker-kubernetes-flask)

In this project, I:

- Containerized a Python Flask application with Docker
- Built and ran the image with port mapping
- Deployed NGINX to a local Kubernetes cluster
- Created a Deployment and Service
- Scaled the Deployment to 3 replicas


### [Jenkins CI/CD on AWS EC2 with Docker](https://github.com/Gus-Del/Cloud-Engineering-Portfolio/tree/main/jenkins-ec2-docker-cicd)

In this project, I:

- Launched a free-tier Amazon Linux 2023 EC2 instance (t3.micro)
- Configured security group rules for SSH, HTTP, and Jenkins (port 8080)
- Installed Docker and ran the official Jenkins LTS container
- Completed Jenkins initial setup and plugin installation
- Created declarative Jenkinsfiles for application pipelines and Docker builds
- Terminated the instance after documenting the work

This project demonstrates practical CI/CD, containerization, and AWS infrastructure skills.


### [WordPress Migration to AWS EC2](08-wordpress-ec2-migration)

In this project, I:

- Launched an Ubuntu EC2 instance and configured a security group
- Connected securely via SSH using an RSA .pem key pair
- Installed the LAMP stack (Apache, MySQL, PHP)
- Deployed WordPress, created a dedicated database and user, and configured wp-config.php
- Completed the WordPress installation and created a database dump backup
- Terminated the instance after documenting the work

This project demonstrates EC2 provisioning, Linux administration, web server setup, database configuration, and application deployment on AWS.

### [EKS WordPress Deployment with Helm](eks-wordpress-helm)

In this project, I:

- Provisioned an Amazon EKS cluster with a managed node group using eksctl
- Installed the Amazon VPC CNI addon so nodes could become Ready
- Created a Helm chart and deployed WordPress
- Fixed liveness/readiness probe failures that caused CrashLoopBackOff
- Verified the application using kubectl port-forward
- Created a Horizontal Pod Autoscaler (min 1, max 10)

This project demonstrates EKS provisioning, Helm chart customization, Kubernetes troubleshooting, and autoscaling on AWS.

### [ECS Fargate Deployment with Terraform](./tech-challenge-1-ecs-fargate)

In this project, I:
- Provisioned a full ECS Fargate environment with Terraform (VPC, cluster, services, task definitions, ALB, ECR, IAM)
- Configured an Application Load Balancer with path-based routing (`/` → frontend, `/api` → backend)
- Built and pushed Docker images for the React frontend and Express backend to private ECR repositories
- Set task definitions to 0.5 vCPU / 1 GB and forced new deployments after image updates
- Implemented Application Auto Scaling (min 1, max 4, target 50% average CPU utilization)
- Stood up Jenkins in a Docker container and created a working pipeline job
- Verified end-to-end functionality with the frontend displaying a UUID from the backend
- Documented the live ALB URL, Jenkins details, and reproduction steps

This project demonstrates serverless container deployment on AWS using ECS Fargate, Infrastructure as Code with Terraform, load balancing, auto-scaling, and CI/CD with Jenkins.

## [EKS + Jenkins CI/CD + GitOps](tech-challenge-2-eks-jenkins-gitops)

In this project, I:

- Containerized a Node.js application with Docker and pushed images to Amazon ECR
- Provisioned an EKS cluster (Kubernetes 1.32) and VPC using Terraform
- Deployed the application with Kubernetes Deployment, Service, Horizontal Pod Autoscaler, and ALB Ingress
- Installed and configured the AWS Load Balancer Controller
- Built a declarative Jenkins pipeline that builds, pushes to ECR, and deploys to EKS
- Implemented a GitOps workflow with GitHub Actions and Argo CD
- Verified external access through an Application Load Balancer
- Destroyed all resources with Terraform to eliminate ongoing costs

This project demonstrates Infrastructure as Code, Kubernetes orchestration, dual CI/CD pipelines (Jenkins + GitOps), load balancing, and cost-aware cloud engineering on AWS.

## [Terraform + Ansible on AWS](tech-challenge-3-portfolio)

In this project, I:

- Provisioned an EC2 instance, S3 bucket, IAM role, and security group with Terraform
- Configured the instance with Ansible to install Nginx and deploy a “Hello, World!” page
- Resolved real issues including Python version compatibility (switched to Amazon Linux 2023) and SSH key placement across Windows and WSL
- Documented the full setup and verified the live web page

This project demonstrates end-to-end Infrastructure as Code, configuration management, and practical troubleshooting on AWS.

## Current Learning

I am continuing to develop hands-on experience with:

- AWS IAM, S3, and EC2
- VPC networking and security groups
- Infrastructure as code with Terraform
- Configuration management with Ansible
- Docker and Kubernetes
- CI/CD pipelines with Jenkins
- Cloud security and automation
- Web application deployment (LAMP stack and WordPress on EC2)
- Amazon EKS, Helm, and Kubernetes workload management
- AWS ECS Fargate and serverless container deployments
- Application Load Balancer path-based routing and target groups
- Amazon ECR for container image storage
- AWS ECS Fargate auto-scaling with target tracking (CPU)
- Jenkins CI/CD pipelines running in Docker
- Path-based routing and target groups on an Application Load Balancer
- GitOps with Argo CD
- Horizontal Pod Autoscaler (HPA) on EKS
- AWS Load Balancer Controller with ALB Ingress
- Dual CI/CD pipelines (Jenkins + GitHub Actions / Argo CD)
- Cost-conscious infrastructure teardown and dependency cleanup
- Amazon Linux 2023 (and Python version compatibility with Ansible)
- Windows Subsystem for Linux (WSL) for running Ansible alongside PowerShell

## Portfolio Goal

My goal is to build and document practical cloud projects that demonstrate secure infrastructure deployment, Linux administration, troubleshooting, automation, and continuous technical growth.
