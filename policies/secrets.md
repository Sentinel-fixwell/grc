# Policy: Secrets

Owner: Defender (GRC). Applies to all repositories, which are public.

| # | Rule | Enforced by (ticket) |
|---|------|----------------------|
| 1 | No secrets in Git: access keys, tokens, passwords, webhook secrets, .env files, tfstate files, or real personal data | Gitleaks on every pull request (DSO-03); Gitleaks pre-commit hook on each laptop |
| 2 | Real AWS account IDs and full ARNs are not committed. Use GitHub environment variables | PR checklist item and reviewer check (DSO-01) |
| 3 | Runtime secrets, such as the payment webhook secret, live in SSM Parameter Store as SecureString and are read at runtime | Terraform plan review (DSO-04); Lambda role allows only its own parameter (CLD-06) |
| 4 | Secrets are never put inside a JWT or written to logs | Code review and tests (APP-02, SOC-04) |
| 5 | If a secret is committed, it is deactivated or rotated first, then reported to the on-call intern and the mentor. Deleting the commit is not enough | Leaked key runbook (SOC-08) |
| 6 | .gitignore covers .env, .terraform/ and *.tfstate* in every repo | Repo template (DSO-01); Gitleaks (DSO-03) |

## Notes
Reporting a leaked secret quickly is never penalized.
