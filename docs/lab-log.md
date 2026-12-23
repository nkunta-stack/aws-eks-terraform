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

## Session 2 — Root account MFA

- **Date:** 2026-12-23
- **Milestone:** Secure the AWS root user.
- **Objective:** Enable multi-factor authentication before using the account for project work.
- **User-reported result:** Root-account MFA setup completed successfully.
- **Security decision:** Do not create root-user access keys or use root credentials for CLI/Terraform. Set up a separate IAM Identity Center user and use temporary CLI credentials.
- **AWS resources:** No project infrastructure provisioned.
- **Status:** MFA reported complete; separate CLI identity and sign-in still pending.
- **Next:** Configure IAM Identity Center and AWS CLI SSO, then verify the active identity with `aws sts get-caller-identity`.
