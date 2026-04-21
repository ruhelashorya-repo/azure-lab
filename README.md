# Azure Terraform Linux VM Lab

This project provisions Azure infrastructure using Terraform and deploys a Linux virtual machine with Nginx installed and exposed over the internet.

## What this project includes

- Azure Resource Group
- Virtual Network
- Subnet
- Network Security Group
- Public IP
- Network Interface
- Linux Virtual Machine
- Nginx web server

## Tools used

- Terraform
- Microsoft Azure
- Azure CLI
- Ubuntu Linux
- Nginx

## What I practiced

- Infrastructure as Code (IaC)
- Azure networking basics
- Linux VM provisioning
- SSH access to Azure VM
- Web server deployment
- Troubleshooting SKU, dependency, and NSG issues

## Deployment workflow

```bash
terraform init
terraform plan
terraform apply