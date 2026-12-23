# Terraform — VPC, IAM, and EKS Control Plane

This directory defines a two-AZ network foundation, an ALB security group, EKS IAM roles, and an EKS managed control plane.

## Resources defined

- One VPC with DNS support and DNS hostnames enabled.
- One internet gateway.
- Two public subnets and two private subnets across two available Availability Zones.
- Public and private route tables and four subnet associations.
- One ALB security group allowing inbound TCP 80 and 443 from IPv4 internet addresses.
- EKS cluster IAM role with `AmazonEKSClusterPolicy`.
- EKS node IAM role with worker-node, VPC CNI, and ECR pull-only managed policies.
- One EKS control plane deployed into the two private subnets.

## EKS API endpoint access

The Kubernetes API endpoint is configured for private access only. This means the API is reachable from within the VPC or a connected network, not directly from a normal home or office internet connection.

Before operating the cluster with kubectl, we must provide a secure administration path, such as an appropriately configured VPN or a controlled in-VPC management environment. Do not enable unrestricted public API access as a shortcut.

## Private subnet outbound connectivity

Private subnets currently have no default internet route. This is intentional to avoid NAT Gateway charges at this stage. Before creating managed worker nodes, we must add a suitable outbound design, such as required VPC endpoints or a NAT-based option. Without access to required AWS services, nodes may fail to bootstrap or pull images.

## Cost and security notes

- Creating the EKS control plane incurs an ongoing EKS cluster charge even when no worker nodes are attached.
- No EKS cluster has been created until Terraform apply succeeds.
- No NAT Gateway, EC2 instance, managed node group, load balancer, or Elastic IP is created by this configuration.
- IAM roles and policy attachments do not incur hourly charges.
- This is a learning baseline, not a production-ready design.

## Run locally

From this directory:

```powershell
git pull origin main
terraform fmt
terraform validate
```

Do not run `terraform apply` yet. Review the EKS control plane cost, organization permissions, and the private administration path first.

## State

Terraform currently uses local state for this initial learning stage. Never commit state files or state backups. A remote encrypted state backend with locking will be considered before team/CI workflows.
