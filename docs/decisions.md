# Architecture Decision Records

Record important choices so future changes have context.

## ADR-001: Use Amazon EKS

- **Status:** Accepted
- **Decision:** Use Amazon EKS as the managed Kubernetes control plane.
- **Reason:** Practise Kubernetes operations in AWS, including node groups, load balancing, IAM integration, scaling, and upgrades.
- **Trade-off:** EKS has a control-plane charge and additional AWS resources incur costs.

## ADR-002: Use Terraform

- **Status:** Accepted
- **Decision:** Define and manage AWS infrastructure using Terraform.
- **Reason:** Learn repeatable provisioning, state, plans, drift, modules, and lifecycle management.
- **Trade-off:** Terraform state must be protected and managed carefully.

## ADR-003: GitHub Actions with AWS OIDC

- **Status:** Accepted
- **Decision:** Use GitHub Actions workflows and OIDC role assumption for AWS access.
- **Reason:** Avoid long-lived AWS access keys in GitHub secrets and practise CI/CD.
- **Trade-off:** IAM trust conditions and permissions must be configured correctly.

## ADR-004: Public-subnet worker nodes for the initial lab

- **Status:** Accepted for initial lab only
- **Decision:** Initially place worker nodes in public subnets and do not create a NAT Gateway.
- **Reason:** Avoid NAT Gateway hourly and data-processing charges in a limited-credit learning account.
- **Security conditions:** Restrict inbound rules; do not expose node management ports or the Kubernetes API publicly without appropriate controls.
- **Trade-off:** This is not the preferred production network posture. Add a private-node design with suitable egress (NAT or VPC endpoints) as an advanced iteration.

## ADR-005: Run PostgreSQL in Kubernetes initially

- **Status:** Accepted for initial lab only
- **Decision:** Run PostgreSQL as a StatefulSet with EBS-backed persistent storage.
- **Reason:** Practise StatefulSets, PVCs, storage classes, persistence, and recovery without introducing a separate managed database service initially.
- **Trade-off:** A single database pod is not highly available. Production database architecture needs stronger availability, backup, and recovery design.

## ADR-006: Use AWS ALB DNS instead of purchasing a domain

- **Status:** Accepted
- **Decision:** Expose the application through an internet-facing ALB and use its AWS-generated DNS hostname.
- **Reason:** Demonstrate external access without purchasing a domain or configuring Route 53.
- **Trade-off:** The hostname is AWS-generated; custom DNS and certificate management can be added later.
