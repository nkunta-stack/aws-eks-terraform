# Project Documentation

This directory is the project's living engineering notebook. Update it as the platform is designed, implemented, tested, and operated.

| File | Purpose |
|---|---|
| [architecture.md](architecture.md) | Architecture, components, traffic flow, responsibilities |
| [decisions.md](decisions.md) | What we chose and why |
| [learning-notes.md](learning-notes.md) | Concepts, explanations, and implementation links |
| [runbooks.md](runbooks.md) | Repeatable operational and troubleshooting procedures |
| [lab-log.md](lab-log.md) | Chronological practical work, commands, outcomes, and errors |
| [cost-tracker.md](cost-tracker.md) | Resource inventory, cost risks, cleanup checks |

## How to maintain the documentation

For every milestone:
1. Explain the concept and why the design is needed.
2. Record the code and AWS resources involved.
3. Record commands or workflows used.
4. Capture expected results and verification.
5. Record errors, root cause, fix, and lessons.
6. Update architecture and decisions when the design changes.

Document only what has actually been implemented and verified. Mark planned features as Planned.

Never commit credentials, access keys, tokens, kubeconfig contents, database passwords, Terraform state, or sensitive account details. Use placeholders in examples.
