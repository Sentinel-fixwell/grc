# Fixwell components

| # | Component | What it does |
|---|-----------|--------------|
| 1 | CloudFront + S3 web app | Serves the website over HTTPS; forwards /api calls to API Gateway |
| 2 | Cognito | Signs users in and issues tokens (JWTs); groups for customer, artisan, admin |
| 3 | API Gateway | The API's front door: checks every token and throttles abuse |
| 4 | Lambda services | Business logic: bookings, artisans, payments webhook |
| 5 | DynamoDB | Stores users, bookings and artisan profiles |
| 6 | S3 documents bucket | Holds artisan ID documents (private) |
| 7 | VPC, ops box, admin Lambda | Private network for admin tools |
| 8 | CloudTrail + CloudWatch Logs | Records every AWS API call and app logs |
| 9 | EventBridge + SNS | Matches dangerous events and sends alerts to chat and email |
| 10 | GitHub Actions + OIDC | Builds, scans and deploys Fixwell with no stored keys |
