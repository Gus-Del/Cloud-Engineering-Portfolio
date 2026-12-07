# Tech Challenge 2: EKS + Jenkins CI/CD + GitOps on AWS

End-to-end demonstration of containerizing a Node.js application, provisioning an EKS cluster with Terraform, deploying with Kubernetes (Deployment, Service, HPA, ALB Ingress), and implementing dual CI/CD pipelines (Jenkins on the main branch + GitHub Actions / Argo CD GitOps).

## In this project, I:

- Built and containerized a Node.js Hello World application with Docker
- Provisioned a production-style EKS cluster (Kubernetes 1.32) in us-east-1 using Terraform
- Created Kubernetes manifests for Deployment, LoadBalancer Service, Horizontal Pod Autoscaler (HPA), and ALB Ingress
- Installed the AWS Load Balancer Controller with Helm
- Implemented a declarative Jenkins pipeline that builds, pushes to ECR, and deploys to EKS
- Configured GitHub Actions + Argo CD GitOps workflow on a `gitops` branch
- Verified external access via Application Load Balancer
- Fully destroyed all infrastructure with Terraform to avoid ongoing costs

## Technologies

- AWS EKS, ECR, ALB, IAM
- Terraform
- Kubernetes (Deployment, Service, HPA, Ingress)
- Helm (AWS Load Balancer Controller)
- Docker
- Jenkins (Declarative Pipeline)
- GitHub Actions
- Argo CD (GitOps)
- Node.js

## What I Did

- Wrote a minimal Node.js app and multi-stage Dockerfile
- Used Terraform modules to create a VPC + EKS cluster with managed node groups (t3.small)
- Authored Kubernetes YAML for the application, HPA (50% CPU/memory), and ALB Ingress
- Deployed Jenkins on the cluster with privileged mode for Docker-in-Docker
- Built a Jenkinsfile that installs tools at runtime, authenticates to ECR, builds/pushes the image, and applies manifests
- Set up GitHub Actions workflow and Argo CD Application for GitOps deployments
- Exposed the app via ALB and confirmed “Hello, World!” in the browser
- Manually cleaned blocking ENIs, load balancers, and Elastic IPs, then completed `terraform destroy`

## Key Files

- `Dockerfile` — Node.js application container
- `k8s/deployment.yaml` — Application Deployment
- `k8s/hpa.yaml` — Horizontal Pod Autoscaler
- `k8s/ingress.yaml` — ALB Ingress
- `Jenkinsfile` — Full CI/CD pipeline (build → ECR → EKS)
- `terraform/main.tf` — EKS + VPC infrastructure

## Screenshots

| EKS Cluster | Ingress / ALB | Jenkins Pipeline |
|-------------|---------------|------------------|
| ![EKS](screenshots/eks-cluster.png) | ![ALB](screenshots/ingress-alb.png) | ![Jenkins](screenshots/jenkins-pipeline.png) |

| HPA | Cleanup / Destroy |
|-----|-------------------|
| ![HPA](screenshots/hpa.png) | ![Destroy](screenshots/terraform-destroy-complete.png) | 

## Outcome

This project demonstrates practical skills in Infrastructure as Code, Kubernetes orchestration, CI/CD automation, GitOps, and cost-conscious cloud resource management — all core requirements for a Cloud Engineer role.
