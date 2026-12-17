# Automated-ETL-Data-Pipeline-on-AWS
# Serverless ETL Pipeline on AWS

An event-driven pipeline that cleans CSV files and sends email alerts.

## Architecture
S3 (raw) → EventBridge → Lambda (etl-cleaner) → S3 (clean) → SNS email

## Services
Amazon S3, EventBridge, Lambda, SNS, IAM, CloudWatch

## Testing
- `sales_raw.csv`: cleaned file written to the clean bucket, email received
- `bad.csv`: failure alert received

## Troubleshooting
SNS publish failed with `AuthorizationError`. Fixed by allowing
`sns:Publish` on the topic in the Lambda execution role.

## What I learned
- Each AWS service needs explicit IAM permission for each action
- CloudWatch logs show who was denied, which action and which resource
