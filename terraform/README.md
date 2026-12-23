# Terraform — VPC and ALB Security Group Foundation

This directory defines the initial two-AZ network foundation and the security group reserved for the future internet-facing Application Load Balancer.

## Resources defined

- One VPC with DNS support and DNS hostnames enabled.
- One internet gateway.
- Two public subnets and two private subnets across two available Availability Zones.
- One public route table with a default route to the internet gateway.
- One private route table with local VPC routing only.
- Four subnet-to-route-table associations.
- One ALB security group allowing inbound TCP 80 and 443 from IPv4 internet addresses, with outbound traffic currently allowed.

The public subnets are tagged for internet-facing load balancer discovery. Private subnets are tagged for internal load balancer discovery.

## Traffic design

Public subnets have a default route to the internet gateway. Private subnets do not have a default internet route and do not receive automatic public IPv4 addresses.

The ALB security group is intended to be attached to the future ALB, not to worker nodes. Its outbound rule is temporarily broad because the application target port has not yet been selected. Tighten this rule to the required target port and destination security group when the target design is implemented.

We are not creating a separate EKS node security group at this stage. EKS creates a cluster security group, and node-group security-group requirements will be configured alongside the EKS cluster to avoid conflicting or duplicated rules.

Private EKS nodes will need intentional outbound access to required AWS services before deployment, such as NAT or suitable VPC endpoints. NAT Gateways are intentionally omitted at this stage because of their ongoing cost.

## Cost and security notes

- No NAT Gateway, EC2 instance, EKS cluster, load balancer, or Elastic IP is created by this configuration.
- The VPC, subnets, internet gateway, route tables, associations, and security group do not themselves incur hourly compute charges. Resources added later can incur charges.
- Public subnets have automatic public IPv4 assignment enabled. This does not create EC2 instances, but future instances launched there may receive public IPv4 addresses and incur public IPv4 charges.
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

## State

Terraform currently uses local state for this initial learning stage. Never commit state files or state backups. A remote encrypted state backend with locking will be considered before team/CI workflows.
