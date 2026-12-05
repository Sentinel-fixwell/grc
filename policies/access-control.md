# Policy: Access control

Owner: Defender (GRC). Applies to everyone with access to Fixwell's GitHub organization or AWS account.

| # | Rule | Enforced by (ticket) |
|---|------|----------------------|
| 1 | The root user has MFA and no access keys, and is not used for daily work | Root-account checks in Prowler (CLD-01, GRC-04); alert on root login (SOC-03) |
| 2 | People sign in through IAM Identity Center. No IAM users with long-lived access keys | Identity Center setup and permission boundary (CLD-02); Prowler scan (GRC-04) |
| 3 | Everyone has MFA on AWS and 2FA on GitHub | Console login without MFA alert (SOC-03); GitHub org setting (DSO-01) |
| 4 | Least privilege: one permission set per track, one IAM role per Lambda function | Permission sets and boundary (CLD-02); function roles in Terraform (CLD-06) |
| 5 | Changes reach main only by pull request, with CODEOWNERS approval and signed commits | GitHub rulesets (DSO-01) |
| 6 | No AWS keys are stored in GitHub. Pipelines get short-lived credentials through OIDC | OIDC roles scoped to repo and branch (DSO-02) |
| 7 | Admin users of the Fixwell app must pass MFA | Cognito MFA setting (APP-02) |
| 8 | IAM changes made outside the pipeline trigger an alert and are reviewed | IAM change detection (SOC-03) |

## Exceptions
Until Identity Center is set up (CLD-02), the team uses IAM users with MFA and no access keys. This is temporary and must be closed before Gate 1.
