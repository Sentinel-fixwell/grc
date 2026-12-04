# STRIDE: Cognito

| Letter | Threat | Control (ticket) |
|--------|--------|------------------|
| Spoofing | Attacker guesses or steals an admin's password and signs in as an admin | MFA for admins; lockout after failed logins (APP-02, APP-06) |
| Tampering | Attacker edits the token's contents to claim the admin group | Tokens are signed; API Gateway rejects a bad signature (APP-02) |
| Information disclosure | A secret is placed inside a token that anyone holding it can read | Never put secrets in a JWT; use SSM Parameter Store (APP-02, APP-05) |
| Elevation of privilege | A customer ends up in the admin group or calls an admin route | Only admins change groups; authorizer checks group per route; least privilege (APP-02, CLD-02) |
