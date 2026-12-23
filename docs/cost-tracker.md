# Cost and Resource Tracker

The project uses a limited AWS credit balance. Record resource creation and cleanup, and check actual charges in AWS Billing/Cost Explorer.

## Cost-sensitive resources

| Resource | Why it may cost money | Cleanup check |
|---|---|---|
| EKS cluster | Cluster control-plane hourly charge | Delete cluster after lab |
| EC2 worker nodes | Instance runtime and attached resources | Confirm instances terminated |
| Application Load Balancer | ALB hours and capacity units | Confirm ALB deleted |
| EBS volumes/snapshots | Provisioned storage and retained snapshots | Check unattached volumes and snapshots |
| Public IPv4 addresses | Public IPv4 usage may be charged | Check allocated addresses |
| NAT Gateway | Hourly and data processing charges | Avoid initially; verify none remain |
| CloudWatch | Log ingestion, storage, metrics, alarms | Review log groups and retention |
| ECR | Stored image data | Review unused images and repositories |
| Data transfer | Internet and cross-AZ transfer | Review usage |

## Budget safeguards

- Starting credit estimate: approximately USD 86 (user-reported; verify current balance and expiry in AWS Billing).
- Configure budget notifications at suitable thresholds.
- Budget notifications do not stop resources or cap spending.
- Check Billing/Cost Explorer after practical sessions.
- Never assume Terraform destroy removed every separately managed or retained resource.

## Lab session inventory

| Date | Resources created | Resources destroyed | Cleanup verified? | Cost observation |
|---|---|---|---|---|
| Not started | — | — | — | — |

## Teardown checklist

- [ ] Run the intended Terraform destroy workflow/command.
- [ ] Confirm EKS cluster and node groups are gone.
- [ ] Confirm ALB and target groups are gone.
- [ ] Confirm EC2 instances are terminated.
- [ ] Check EBS volumes and snapshots.
- [ ] Check NAT gateways and Elastic IP/public IPv4 allocations.
- [ ] Check ECR, CloudWatch log groups, and other retained resources.
- [ ] Review Billing/Cost Explorer later for delayed usage records.
