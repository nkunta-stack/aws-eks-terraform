# Architecture

**Status:** Proposed baseline; update as implementation is verified.

## Objective

Build a production-style learning platform on AWS to practise Infrastructure as Code, CI/CD, Kubernetes operations, resilience, monitoring, troubleshooting, and cost management.

## Baseline design

- AWS region: ap-south-1 (Mumbai).
- One VPC spanning two Availability Zones.
- Initial lab uses public subnets for the internet-facing ALB and worker nodes to avoid NAT Gateway cost.
- Worker-node security groups must restrict inbound access; public subnet placement does not mean exposing Kubernetes nodes directly.
- Amazon EKS managed control plane.
- EKS managed node group, initially two worker nodes; instance type and scaling limits to be confirmed against current pricing and account capacity.
- AWS Load Balancer Controller provisions an internet-facing Application Load Balancer from Kubernetes Ingress.
- Application: frontend, backend API, and PostgreSQL.
- PostgreSQL initially runs in Kubernetes with an EBS-backed PersistentVolumeClaim; this is a learning setup, not database HA.
- Amazon ECR stores application container images.
- CloudWatch provides selected AWS/Kubernetes logs, metrics, and alarms.
- GitHub Actions runs Terraform and application workflows.
- GitHub-to-AWS authentication uses OIDC and temporary role credentials.

## Traffic flow

1. A user opens the AWS-provided ALB DNS hostname; no custom domain is required.
2. The ALB receives external HTTP traffic.
3. The AWS Load Balancer Controller configures ALB listeners and target routing from Kubernetes Ingress.
4. Ingress rules route requests to frontend or backend Kubernetes Services.
5. Services direct traffic to healthy matching pods.
6. The backend communicates with PostgreSQL through an internal Kubernetes Service.

## CI/CD flow

1. Code is committed to GitHub.
2. GitHub Actions runs formatting, validation, and Terraform plan checks.
3. A protected/manual approval gates infrastructure apply.
4. Application workflow builds and scans container images, then pushes them to ECR.
5. Deployment workflow updates Kubernetes workloads.
6. Rollout status and application health are verified.

## Resilience design

- Multiple replicas for stateless frontend and backend workloads.
- Readiness, liveness, and startup probes where appropriate.
- Deployment rolling update settings: maxSurge and maxUnavailable.
- PodDisruptionBudgets for supported voluntary disruptions.
- Topology spread constraints across nodes and Availability Zones.
- HPA for pod scaling.
- Cluster Autoscaler for worker-node scaling, subject to configured node-group limits.
- Node maintenance and recovery runbooks.
- PostgreSQL persistence through EBS; database backup and recovery limitations documented separately.

## Cost and security caveats

- EKS, EC2, ALB, EBS, public IPv4 addresses, CloudWatch, and data transfer may incur charges.
- No NAT Gateway in the initial lab design.
- Destroy lab resources when not in use and verify cleanup.
- Budget alerts are notifications, not hard spending caps.
- Use least-privilege IAM, restricted security groups, Kubernetes RBAC, and secret management.
- Never commit credentials or Terraform state.

## Verification status

Do not describe proposed components as deployed until they have been created and verified. Add implementation evidence and dates as milestones are completed.
