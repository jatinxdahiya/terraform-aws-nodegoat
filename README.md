# Terraform AWS Infrastructure – NodeGoat

This project provisions AWS infrastructure using Terraform
to host the NodeGoat vulnerable application on an EC2 instance.

It demonstrates Infrastructure as Code (IaC) fundamentals
and serves as the infrastructure foundation for a complete
CI/CD and DevSecOps pipeline.

---

## Project Overview

This Terraform project automates the creation of:

✔ AWS EC2 instance (Ubuntu)  
✔ Security Group with controlled inbound access  
✔ Public IP output for application access  

The EC2 instance created by this project can be used to deploy
the NodeGoat application manually or via Jenkins CI/CD pipelines.

---

## Tools & Technologies

- Terraform
- AWS EC2
- AWS Security Groups
- Ubuntu Linux

---

## Infrastructure Components

### EC2 Instance
- Ubuntu-based EC2 instance
- Configurable instance type
- SSH access using key pair

### Security Group Rules
- **Inbound**
  - SSH (22)
  - Application Port (4000)
- **Outbound**
  - All traffic allowed

### Outputs
- Public IP of the EC2 instance

---

## Project Workflow

1. Initialize Terraform
2. Review execution plan
3. Provision AWS resources
4. SSH into EC2 instance
5. Deploy NodeGoat application

---

## Repository Structure

```bash 
.
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars.example
├── .gitignore
├── screenshots/
│   ├── Terraform_Apply.png
│   ├── NodeGoat_EC2.png
│   └── AWS_EC2.png
└── README.md
```

---

## Usage Instructions

### Clone Repository

git clone https://github.com/jatinxdahiya/terraform-aws-nodegoat.git
cd terraform-aws-nodegoat

---

### Initialize Terraform

terraform init

---

### Review Execution Plan

terraform plan

---

### Apply Infrastructure

terraform apply

Type `yes` when prompted.

---

## SSH Access

Once Terraform completes, it outputs the EC2 public IP.

ssh -i <your-key.pem> ubuntu@<EC2_PUBLIC_IP>

---

## Terraform Outputs

- **ec2_public_ip**
  - Used to access NodeGoat from browser
  - Used by Jenkins pipelines for deployment

---

## Screenshots

### Terraform Apply
![Terraform Apply](screenshots/terraform-apply.png)

### Application Running on EC2
![NodeGoat EC2](screenshots/nodegoat-ec2-browser.png)


### AWS EC2 Instance
![AWS EC2](screenshots/aws-ec2-instance-running.png)

---

## Security Considerations
- SSH access is open for learning purposes
- Restrict SSH to specific IPs in production
- Protect private key files
- Follow least-privilege principles

---

## Integration with DevSecOps Project

This Terraform project acts as the **infrastructure layer** for a full DevSecOps pipeline.

It integrates with:
- Jenkins CI/CD
- SonarQube (SAST)
- OWASP Dependency-Check (SCA)
- OWASP ZAP (DAST)
- Quality Gates enforcement

---

## Key Learnings

- Infrastructure as Code (Terraform)
- AWS EC2 provisioning
- Security Group configuration
- Terraform variables & outputs
- CI/CD-ready infrastructure design

---

## Cleanup

terraform destroy

---

## 👨‍💻 Author

Jatin Dahiya  
DevOps / DevSecOps Engineer  
TCS – System Engineer  

---

## Note

This project is built for learning and portfolio demonstration
and forms the foundation for advanced DevSecOps pipelines.

