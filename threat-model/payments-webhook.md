# STRIDE: Payments webhook

| Letter | Threat | Control (ticket) |
|--------|--------|------------------|
| Spoofing | Attacker pretends to be the payment provider and sends a fake "payment succeeded" message | Verify the provider's signature on every message (APP-05) |
| Tampering | Attacker replays an old message or edits the amount | Replay protection, idempotency, check amount against our record (APP-05) |
| Information disclosure | Webhook secret is committed to Git, so anyone can forge messages | SSM Parameter Store SecureString; Gitleaks in PRs (APP-05, DSO-03, GRC-02) |
