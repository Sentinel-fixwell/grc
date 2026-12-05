# Top 10 threats for Fixwell

| ID | Threat | Component | STRIDE | Ticket |
|----|--------|-----------|--------|--------|
| T-01 | Attacker signs in as an admin with a guessed or stolen password | Cognito | Spoofing | APP-02 |
| T-02 | Attacker uses a stolen or forged token to act as another user | API Gateway | Spoofing | APP-02 |
| T-03 | User A reads user B's booking by changing an ID (IDOR) | API Gateway / Lambda | Information disclosure | APP-03 |
| T-04 | Customer calls an admin-only route and gains admin power | API Gateway | Elevation of privilege | APP-02 |
| T-05 | Attacker edits a token to claim the admin group | Cognito | Tampering | APP-02 |
| T-06 | Attacker changes user ID or price in a request body | API Gateway | Tampering | APP-03 |
| T-07 | A script floods the API until it slows or costs money | API Gateway | Denial of service | APP-06 |
| T-08 | An action happens and no log shows who did it | CloudTrail | Repudiation | SOC-01 |
| T-09 | Attacker sends a forged "payment succeeded" webhook and gets free jobs | Payments webhook | Spoofing | APP-05 |
| T-10 | Attacker stops CloudTrail or deletes logs to hide their actions | CloudTrail | Tampering | SOC-01, SOC-03 |
