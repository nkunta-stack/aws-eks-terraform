# Learning Notes

Use this file as a concise index of concepts learned. Add details and links as each feature is implemented.

## Terraform
- [ ] Provider and provider configuration
- [ ] Resources, data sources, variables, outputs, locals
- [ ] Modules and environment structure
- [ ] init, fmt, validate, plan, apply, destroy
- [ ] State, remote state, locking, and state security
- [ ] Drift detection and import
- [ ] Dependencies, lifecycle, and replacement

## AWS networking
- [ ] VPC and CIDR planning
- [ ] Public/private subnets and Availability Zones
- [ ] Internet Gateway and route tables
- [ ] Security groups
- [ ] ALB and target groups
- [ ] NAT Gateway and VPC endpoints (advanced comparison)

## EKS and Kubernetes
- [ ] EKS control plane and managed node groups
- [ ] Pods, Deployments, ReplicaSets, Services
- [ ] Ingress and AWS Load Balancer Controller
- [ ] ConfigMaps and Secrets
- [ ] Requests, limits, and QoS
- [ ] Liveness, readiness, and startup probes
- [ ] Rolling updates: maxSurge and maxUnavailable
- [ ] PodDisruptionBudget
- [ ] Topology spread and affinity
- [ ] HPA and Cluster Autoscaler
- [ ] StatefulSets, PV, PVC, and EBS CSI
- [ ] Node cordon, drain, upgrade, and recovery

## Security and delivery
- [ ] GitHub Actions workflow triggers and jobs
- [ ] OIDC trust relationship and IAM role permissions
- [ ] ECR image build, scan, and push
- [ ] Kubernetes RBAC and workload identity
- [ ] Secret handling and encryption

## Observability and operations
- [ ] Kubernetes events and logs
- [ ] CloudWatch logs, metrics, and alarms
- [ ] CrashLoopBackOff, ImagePullBackOff, Pending, OOMKilled
- [ ] Node NotReady and resource pressure
- [ ] Deployment rollout status and rollback
- [ ] Cost checks and resource teardown

For each topic, record: what it is, why we need it, how it works, where it appears in this repository, commands used, and a real failure scenario.
