# STRIDE: API Gateway

| Letter | Threat | Control (ticket) |
|--------|--------|------------------|
| Spoofing | Attacker sends a stolen or forged token and acts as another user | JWT authorizer checks signature and expiry (APP-02) |
| Tampering | Attacker changes booking ID, user ID or price in a request | Validate input; take user ID from the verified token (APP-03) |
| Repudiation | An action is performed and no log shows who did it | CloudTrail and structured app logs (SOC-01, SOC-04) |
| Information disclosure | Errors reveal internals, or one user's data goes to another | Generic errors; object-level checks, 404 for others (APP-03) |
| Denial of service | A script floods the API until it slows or costs money | Throttling per route and per user (APP-06) |
| Elevation of privilege | A customer calls an admin-only route | Group checks in the authorizer; least-privilege roles (APP-02, CLD-06) |
