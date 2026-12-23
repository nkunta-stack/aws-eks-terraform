# AWS EKS Platform Engineering Project

A production-style learning project to build, deploy, operate, monitor, and recover a Kubernetes application platform on AWS.

## Project goals

- Provision AWS networking and Amazon EKS using Terraform.
- Automate infrastructure and application delivery with GitHub Actions.
- Authenticate GitHub Actions to AWS using OIDC and short-lived credentials.
- Expose the application through an internet-facing AWS Application Load Balancer (ALB) using its AWS-provided DNS name.
- Deploy a frontend, backend API, and PostgreSQL database.
- Practise Kubernetes resilience: probes, rolling updates, PodDisruptionBudgets, topology spread, HPA, and node autoscaling.
- Monitor and troubleshoot node, pod, and application health.
- Keep costs controlled by provisioning only for practical sessions and destroying resources afterwards.

## Project documentation

See the [documentation hub](docs/README.md) for the architecture, design decisions, learning notes, operational runbooks, practical lab journal, and cost tracker. We will update these alongside each implementation milestone.

## Initial lab design

- AWS region: `ap-south-1` (Mumbai).
- One VPC across two Availability Zones.
- Public subnets for the initial lab ALB and worker nodes.
- No NAT Gateway in the initial design.
- EKS managed node group, initially two small worker nodes (instance type to be selected after checking account pricing and capacity).
- AWS Load Balancer Controller and ALB for external access.
- PostgreSQL in Kubernetes with EBS-backed persistent storage for the first iteration.
- CloudWatch for selected logs, metrics, and alarms.

This is a cost-conscious learning environment, not a production-ready reference architecture. Public-subnet worker nodes will have restrictive security groups and no unrestricted inbound access. A private-node design can be added as an advanced iteration.

## Delivery stages

1. Repository and AWS account preflight.
2. Terraform networking foundation.
3. EKS cluster, IAM/OIDC and managed node group.
4. AWS Load Balancer Controller and external application access.
5. Application images, ECR and Kubernetes workloads.
6. Resilience, autoscaling, monitoring and failure exercises.
7. Cost review and teardown.

## Cost and safety

EKS, EC2, ALB, EBS, public IPv4 addresses, CloudWatch and data transfer may incur charges. GitHub Actions workflows will separate plan from apply; infrastructure creation and destruction must be deliberate. Configure AWS Budget alerts and verify resources are removed after each lab session. Budget alerts are notifications, not hard spending caps.

Never commit AWS access keys, kubeconfig files, Terraform state, database passwords, or other secrets.

## Repository layout

```text
terraform/       Terraform infrastructure code
application/     Frontend and backend source/Dockerfiles
kubernetes/      Kubernetes manifests and configuration
.github/         CI/CD workflows
monitoring/      Dashboards, alerts, and operational notes
scripts/         Helper and validation scripts
docs/            Architecture, decisions, notes, runbooks, lab log, cost tracker
```

## Current status

- [x] Repository initialized
- [x] Documentation structure created
- [ ] AWS account and budget preflight
- [ ] Terraform networking foundation
- [ ] EKS and worker nodes
- [ ] ALB and application deployment
- [ ] Resilience and monitoring exercises
