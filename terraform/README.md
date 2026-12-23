# Terraform — VPC, ALB Security Group, and EKS IAM Foundation

This directory defines the initial two-AZ network foundation, the security group reserved for the future internet-facing Application Load Balancer, and IAM roles for the EKS control plane and worker nodes.

## Resources defined

- One VPC with DNS support and DNS hostnames enabled.
- One internet gateway.
- Two public subnets and two private subnets across two available Availability Zones.
- One public route table with a default route to the internet gateway.
- One private route table with local VPC routing only.
- Four subnet-to-route-table associations.
- One ALB security group allowing inbound TCP 80 and 443 from IPv4 internet addresses.
- One EKS cluster IAM role trusted by `eks.amazonaws.com`, with `AmazonEKSClusterPolicy`.
- One EKS node IAM role trusted by `ec2.amazonaws.com`, with worker-node, VPC CNI, and ECR pull-only managed policies.

## IAM role purpose

The EKS cluster role is assumed by the EKS service. It allows the control plane to manage the AWS resources required for cluster operation.

The node role is assumed by EC2 worker instances. Its attached policies allow nodes to join and communicate with the cluster, configure pod networking, and pull container images from ECR.

These roles are not IAM users and do not contain access keys. The trust policy defines which AWS service can assume each role.

The VPC CNI policy is attached to the node role for this initial learning configuration. A later hardening step can move CNI permissions to a dedicated role using EKS Pod Identity or IRSA, reducing permissions on the node role.

## Traffic design

Public subnets have a default route to the internet gateway. Private subnets do not have a default internet route and do not receive automatic public IPv4 addresses.

The ALB security group is intended for the future ALB, not worker nodes. Its outbound rule is currently broad because the application target port and target security group have not yet been selected. Restrict it when those are defined.

We are not creating a separate EKS node security group at this stage. EKS creates a cluster security group, and node-group security-group requirements will be configured alongside the EKS cluster to avoid conflicting or duplicated rules.

Private EKS nodes will need intentional outbound access to required AWS services before deployment, such as NAT or suitable VPC endpoints. NAT Gateways are intentionally omitted at this stage because of their ongoing cost.

## Cost and security notes

- No NAT Gateway, EC2 instance, EKS cluster, load balancer, or Elastic IP is created by this configuration.
- IAM roles and policy attachments do not incur hourly charges.
- The VPC, subnets, internet gateway, route tables, associations, and security group do not themselves incur hourly compute charges. Resources added later can incur charges.
- This is a learning baseline, not a production-ready network or IAM design.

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
