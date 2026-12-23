# Lab Log

Use one entry per practical session. Record what was actually done, not what was merely planned.

## Session template

### Date and milestone
- **Date:**
- **Milestone:**
- **Objective:**

### What we changed
- Files created or modified:
- AWS resources created/changed:
- GitHub workflow or commit:

### Commands and execution

```text
Record commands here. Remove or redact credentials, tokens, account-sensitive data, and secret values.
```

### Result and verification
- Expected result:
- Actual result:
- Verification commands/output summary:
- Status: Planned / In progress / Complete / Blocked

### Problems and resolution
- Symptom:
- Investigation:
- Root cause:
- Fix:
- Lesson learned:

### Cost and cleanup
- Resources left running:
- Resources destroyed:
- Cleanup verified:
- Any unexpected charges or usage:

---

## Session 0 — Repository initialization

- **Objective:** Initialize project repository and documentation.
- **Completed:** Added project README and .gitignore; created documentation index, architecture baseline, decision records, learning index, runbook templates, and this lab log.
- **AWS resources:** None provisioned.
- **Next:** Complete AWS account, CLI, region, MFA, and budget preflight.

## Session 1 — Local tooling preflight

- **Date:** 2026-12-23
- **Milestone:** Verify local development tools in the VS Code integrated PowerShell terminal.
- **Objective:** Confirm Terraform, Git, AWS CLI, and Docker availability before configuring AWS access.
- **Verified tools:**
  - Terraform: v1.15.6 (installed; update not required for this initial stage).
  - Git: 2.54.0.windows.1 (installed).
  - AWS CLI: v2.44.7 (installed and verified).
  - Docker: not installed / not yet available; deferred until the containerization stage.
- **AWS CLI installation:** Used the official AWS PowerShell installer: `irm https://awscli.amazonaws.com/v2/install.ps1 | iex`.
- **Issue and resolution:** The AWS CLI installer completed successfully, but the current VS Code PowerShell session could not resolve `aws` because the user install directory was not on the active PATH. Verified the executable directly, then added the install directory to the current session using `$env:Path += ";$env:LOCALAPPDATA\Programs\Amazon\AWSCLIV2"`.
- **Verification:** `aws --version` returned `aws-cli/2.44.7 Python/3.14.10 Windows/11 script-exe/AMD64`.
- **AWS resources:** None provisioned. No AWS credentials configured yet.
- **Status:** Complete for tool verification; AWS account authentication remains pending.
- **Cost and cleanup:** No AWS resources created; no project infrastructure charges incurred in this session.
- **Next:** Complete AWS account security and authentication preflight.

## Session 2 — Root account MFA and IAM CLI identity

- **Date:** 2026-12-23
- **Milestone:** Secure root sign-in and authenticate the AWS CLI using a separate IAM user.
- **Root MFA:** User reported that MFA was successfully enabled on the AWS root account.
- **IAM user:** User reported creating `eks-project-admin` and attaching the AWS managed `AdministratorAccess` policy.
- **CLI credentials:** User reported creating an IAM access key and configuring it locally with `aws configure`. No credential values were shared in chat or written to this repository.
- **Verification command:** `aws sts get-caller-identity`.
- **Verified result:** Returned an ARN identifying `arn:aws:iam::<redacted-account-id>:user/eks-project-admin`; AWS CLI authentication succeeded.
- **Security note:** This IAM user currently has broad AdministratorAccess and a long-lived access key. This is a high-privilege learning-account setup, not a production recommendation. Do not reuse the key in GitHub Actions; use GitHub OIDC with a narrowly scoped role later. Keep the key private and rotate/revoke it when no longer needed.
- **AWS infrastructure:** No VPC, EC2, EKS, or other project resources provisioned yet.
- **Status:** CLI identity verification complete.
- **Next:** Confirm configured region and review account budget/credits before provisioning the first VPC resources.

## Session 3 — Terraform VPC foundation

- **Date:** 2026-12-23
- **Milestone:** Create and validate the initial Terraform configuration for the VPC foundation.
- **Files created in GitHub:** `terraform/providers.tf`, `variables.tf`, `main.tf`, `outputs.tf`, `terraform.tfvars.example`, and `README.md`.
- **Local commands:** User ran `terraform init`, `terraform fmt -check`, and `terraform validate` from the repository root, which initially had no Terraform configuration. After moving into the `terraform/` directory, validation succeeded.
- **Plan result:** Terraform began planning VPC resources but failed while reading the `aws_availability_zones` data source. The partial plan showed 3 resources, but this is not the complete intended plan because the data source failed.
- **Error:** AWS returned `UnauthorizedOperation` for `ec2:DescribeAvailabilityZones`, explicitly identifying a Service Control Policy (SCP) deny.
- **Interpretation:** An explicit SCP deny overrides the IAM user's attached AdministratorAccess policy. Adding more IAM permissions to this user cannot override the SCP.
- **AWS resources:** No resources applied or created. Do not run `terraform apply` while the plan is incomplete.
- **Status:** Blocked pending AWS Organizations/SCP administrator review.
- **Next:** Establish whether this is a personal standalone account or an account governed by an AWS Organization. If governed by an organization, ask its management-account administrator to review the applicable SCP and permitted EC2/network actions. Do not attempt to bypass the organization guardrail by hardcoding Availability Zones or changing identities without authorization.
