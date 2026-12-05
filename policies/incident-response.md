# Policy: Incident response

Owner: Defender (GRC). Applies to every alert, drill and real incident.

| # | Rule | Enforced by (ticket) |
|---|------|----------------------|
| 1 | Someone is on call 09:00 to 17:00 WAT from go-live and watches the alerts channel | On-call rota and handover notes (handbook repo) |
| 2 | Every alert is acknowledged within 15 minutes and an incident issue is opened | Alert route to chat and email (SOC-02); time to acknowledge measured in drills (SOC-08) |
| 3 | Incidents are rated SEV 1, 2 or 3. SEV 1 is escalated to the mentor immediately | Severity table in this policy; alert text names the severity (SOC-03) |
| 4 | Contain first, investigate second. Deactivate, do not delete, so evidence survives | Runbooks for leaked key, compromised admin, public bucket, cost spike (SOC-08) |
| 5 | Every action is logged with a timestamp in the incident issue | Incident issue template (DSO-01) |
| 6 | A blameless postmortem is written within 2 working days of any real incident or drill | Postmortem template in the handbook repo; checked at each gate |
| 7 | A personal-data breach is reported to the Nigeria Data Protection Commission within 72 hours (NDPA 2023) | Leaked key and customer-data steps in the runbooks (SOC-08) |
| 8 | Any real AWS charge is treated as SEV 1 and follows the cost-spike runbook | Budget alerts (CLD-03); weekly cost review (GRC-08) |

## Severity levels

| Level | Examples | Response |
|-------|----------|----------|
| SEV 1 | Root account used; real key leaked; customer data exposed; logging stopped; any real AWS charge | Escalate to the mentor now, then continue with the runbook |
| SEV 2 | Firewall opened to the world; IAM policy changed outside the pipeline; prod down | Contain within the hour; tell the mentor; postmortem required |
| SEV 3 | Noisy detection; dev resource misbehaving; failed scheduled job | Fix or ticket the same day; note at handover |
