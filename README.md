# AWS VPC + EC2 + IAM via Terraform

This Terraform project deploys a **minimal AWS network** with a bastion host, private EC2 instance, and IAM role access.

## 🏗️ Architecture
- **VPC**: 10.0.0.0/16  
- **Public Subnet**: 10.0.1.0/24  
- **Private Subnet**: 10.0.2.0/24  
- **Internet Gateway** + **NAT Gateway**  
- **Bastion Host** (SSH access)  
- **Private EC2** (accessible only via Bastion)  
- **IAM Role** with S3 ReadOnlyAccess  

## 🚀 Deployment

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Provide your AWS key pair name:
```bash
terraform apply -var="key_pair_name=my-keypair"
```

## 🔐 Accessing Instances
1. SSH into Bastion:
   ```bash
   ssh -i my-key.pem ec2-user@<bastion_public_ip>
   ```
2. From Bastion to Private EC2:
   ```bash
   ssh ec2-user@<private_ec2_private_ip>
   ```

## 🗺️ Architecture Diagram
See `/diagrams/architecture-diagram.png`.

## 🧹 Cleanup
```bash
terraform destroy
```
