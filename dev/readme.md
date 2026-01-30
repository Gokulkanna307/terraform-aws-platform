# AWS Multi-Account Infrastructure with Terraform & SSO

## Overview
This project demonstrates a production-style AWS setup using:
- AWS Organizations for multi-account management
- IAM Identity Center (SSO) for authentication
- Service Control Policies (SCPs) for guardrails
- Terraform with SSO-based authentication (no access keys)

## Accounts
- Management
- Dev
- Shared
- Prod

## Infrastructure
- Dev VPC provisioned using Terraform
- CIDR: 10.10.0.0/16
- Authenticated via AWS SSO (AdministratorAccess)

## How to Run
```bash
aws configure sso
terraform init
terraform plan
terraform apply

