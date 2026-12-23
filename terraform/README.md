# Terraform — VPC Foundation

This directory contains the first infrastructure milestone: a two-AZ VPC foundation for the AWS EKS Platform Engineering project.

## Resources defined

- One VPC with DNS support and DNS hostnames enabled.
- One internet gateway.
- Two public subnets, one in each of two available Availability Zones.
- Two private subnets, one in each of the same Availability Zones.
- One public route table with a default route to the internet gateway and associations to both public subnets.
- One private route table with local VPC routing only and associations to both private subnets.

Public subnets are tagged for future internet-facing load balancer discovery. Private subnets are tagged for future internal load balancer discovery.

## Traffic design

Public subnets have a default route to the internet gateway. Private subnets do not have a default internet route and do not receive automatic public IPv4 addresses.

The private subnets are currently isolated from the internet. EKS worker nodes in these subnets will need an intentional outbound-access design before deployment, such as NAT or suitable VPC endpoints. We are not adding NAT Gateways at this stage because of their ongoing cost.

## Cost and security notes

- No NAT Gateway, EC2 instance, EKS cluster, load balancer, or Elastic IP is created by this configuration.
- The VPC, subnets, internet gateway, route tables, and associations do not themselves incur hourly compute charges. Other resources added later can incur charges.
- Public subnets have automatic public IPv4 assignment enabled. This does not create EC2 instances, but future instances launched there may receive public IPv4 addresses and incur public IPv4 charges.
- Do not place workloads or expose management ports publicly without reviewing security groups and access requirements.
- This is a learning baseline, not a production network design.

## Run locally

From this directory in the VS Code PowerShell terminal:

```powershell
terraform init
terraform fmt -check
terraform validate
terraform plan
```

Review the plan before applying. Do not run `terraform apply` until the planned resources, region, account, permissions, and expected costs have been checked.

## Variables

The defaults are in `variables.tf`. Copy `terraform.tfvars.example` to a local `terraform.tfvars` only if you want to override them. Keep local state and any real `terraform.tfvars` file out of Git.

## State

Terraform currently uses local state for this initial learning stage. The state file can contain sensitive infrastructure metadata. Never commit state files or state backups. A remote encrypted state backend with locking will be considered before team/CI workflows.
