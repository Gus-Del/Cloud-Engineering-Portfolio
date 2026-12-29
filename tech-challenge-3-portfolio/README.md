# Tech Challenge 3 – Terraform + Ansible on AWS

Infrastructure as Code project that provisions an EC2 instance, S3 bucket, IAM role, and security group with Terraform, then uses Ansible to install Nginx and deploy a simple “Hello, World!” page.

## What This Demonstrates
- Provisioning AWS resources with Terraform (EC2, S3, IAM, security groups)
- Configuration management with Ansible
- Troubleshooting real issues (Python version compatibility, SSH key placement, AMI selection)
- Working across Windows PowerShell and WSL

## Resources Created
- EC2 instance (Amazon Linux 2023, t3.micro)
- S3 bucket
- IAM role + instance profile with S3 access
- Security group (SSH on 22, HTTP on 80)

## Web Page
The page was live at `http://34.228.31.41` during the challenge. Resources were destroyed after verification to avoid ongoing costs.

## Project Structure
```
tech-challenge-3-portfolio/
├── terraform/
│   ├── providers.tf
│   ├── variables.tf
│   ├── main.tf
│   ├── outputs.tf
│   └── terraform.tfvars
├── ansible/
│   ├── playbook.yml
│   ├── inventory.ini
│   └── files/index.html
└── screenshots/
```

## How to Run
1. Configure AWS credentials (`aws configure`)
2. `cd terraform && terraform init && terraform apply`
3. Update the IP in `ansible/inventory.ini` with the new public IP from the outputs
4. From WSL: `cd ansible && ansible-playbook -i inventory.ini playbook.yml`
5. Open `http://<public-ip>` in a browser

## Screenshots
- `screenshots/hello-world-live.png` – Live page
- `screenshots/playbook.png` – Ansible playbook
- `screenshots/terraform-plan.png` – Terraform plan
- `screenshots/variables-tf-ami.png` – AMI configuration
- `screenshots/ssh-key.png` – SSH key placement
- `screenshots/aws-identity.png` – AWS credential verification

## Notes
- Amazon Linux 2023 was chosen because modern Ansible requires Python 3.9+ on the target.
- PowerShell was used for Terraform and AWS CLI; WSL Ubuntu was used for Ansible.
- Private keys and Terraform state files are excluded from version control.
