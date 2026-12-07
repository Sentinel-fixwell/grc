# STRIDE: S3 documents bucket

| Letter | Threat | Control (ticket) |
|--------|--------|------------------|
| Information disclosure | Bucket is public or a link never expires, so ID documents leak | Private bucket; short-lived presigned URLs only (APP-04) |
| Tampering | Attacker uploads a wrong-type or oversized file | Type and size limits on upload (APP-04) |
| Denial of service | Attacker uploads thousands of big files, blocking real users | Throttling and per-user upload limits (APP-04, APP-06) |
