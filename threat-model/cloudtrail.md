# STRIDE: CloudTrail

| Letter | Threat | Control (ticket) |
|--------|--------|------------------|
| Tampering | Attacker stops the trail or deletes log files to hide their actions | Locked bucket that denies deletes, log-file validation, alert on trail stopped (SOC-01, SOC-03) |
| Repudiation | No record of who changed what, so nobody can prove who did it | CloudTrail on, plus structured app logs (SOC-01, SOC-04) |
