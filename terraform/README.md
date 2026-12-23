# Terraform — Private EKS Platform Foundation

This directory defines a two-AZ VPC, a public ALB security group, EKS IAM roles, a private EKS control plane, a single NAT Gateway, and a managed worker node group.

## Resources defined

- One VPC with DNS support and DNS hostnames enabled.
- One internet gateway and two public subnets.
- Two private subnets across the same two Availability Zones.
- Public route table and private route table with subnet associations.
- One NAT Gateway in the first public subnet, with an Elastic IP.
- One ALB security group allowing inbound TCP 80 and 443 from IPv4 internet addresses.
- EKS cluster IAM role with `AmazonEKSClusterPolicy`.
- EKS node IAM role with worker-node, VPC CNI, and ECR pull-only managed policies.
- One EKS control plane deployed into the two private subnets with private API endpoint access only.
- One EKS managed node group deployed into the private subnets.

## Managed node group

Defaults:
- Instance type: `t3.medium`
- Capacity: On-Demand
- Desired nodes: 2
- Minimum nodes: 1
- Maximum nodes: 3
- Root disk: 20 GiB

The nodes use the EC2 trust role and attached EKS worker, CNI, and ECR pull policies.

## Private subnet outbound connectivity

Both private subnets use one NAT Gateway in the first public subnet for outbound IPv4 access. This allows nodes to reach required public AWS service endpoints and retrieve container images without assigning public IP addresses to worker nodes.

This is a cost-conscious learning compromise, not a highly available production design: the NAT Gateway is in one Availability Zone, so an outage in that AZ or NAT Gateway can interrupt outbound access for nodes in both private subnets. A production design would normally use one NAT Gateway per AZ or an intentionally designed VPC endpoint strategy.

## EKS API endpoint access

The Kubernetes API endpoint is private only. It is not directly reachable from a normal home or office internet connection. Before using kubectl from a laptop, provide a secure administration path such as VPN or an in-VPC management host. Do not enable unrestricted public access as a shortcut.

## Cost and security notes

- EKS control plane, NAT Gateway, NAT data processing, Elastic IP/public IPv4, and EC2 worker nodes can all incur ongoing charges.
- Two `t3.medium` On-Demand nodes are configured by default. Review regional pricing and your remaining credits before applying.
- No AWS resources are created until Terraform apply succeeds.
- This is a learning baseline, not a production-ready highly available design.

## Run locally

From this directory:

```powershell
git pull origin main
terraform fmt
terraform validate
```

Do not run `terraform apply` until the organization SCP restriction is resolved and the full plan and costs have been reviewed.

## State

Terraform currently uses local state for this initial learning stage. Never commit state files or state backups. A remote encrypted state backend with locking will be considered before team/CI workflows.


## EKS administrator access

The cluster uses the EKS access-entry authentication mode `API_AND_CONFIG_MAP`. This enables modern EKS access entries while retaining compatibility with the legacy `aws-auth` ConfigMap during migration.

An optional cluster administrator access entry is defined in `main.tf`. It is only created when `eks_admin_principal_arn` is set to a confirmed IAM user or role ARN. The entry is associated with the AWS-managed `AmazonEKSClusterAdminPolicy` at cluster scope.

Do not hard-code a personal ARN in the repository. Set the value in an untracked local `terraform.tfvars` file only after confirming which IAM identity should administer the cluster. Keep that file out of Git. The cluster access policy grants broad administrative permissions; use a separate least-privilege access entry for day-to-day read-only or namespace-scoped access.

Example local setting (replace with the exact intended IAM user or role ARN):

```hcl
eks_admin_principal_arn = "arn:aws:iam::ACCOUNT_ID:role/your-eks-admin-role"
```

The IAM principal also needs permission to call the AWS EKS authentication flow (for example, `eks:DescribeCluster`) and a network path to the private API endpoint. An access entry does not make the private endpoint reachable from the public internet.

No access entry is created while the variable is empty. Do not run `terraform apply` while the Organizations SCP denial remains unresolved.
