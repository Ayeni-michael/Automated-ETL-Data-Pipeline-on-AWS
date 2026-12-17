# Automated-ETL-Data-Pipeline-on-AWS
# Serverless ETL Pipeline on AWS

An event-driven pipeline that cleans CSV files and sends email alerts.

## Architecture
S3 (raw) → EventBridge → Lambda (etl-cleaner) → S3 (clean) → SNS email

## Services
Amazon S3, EventBridge, Lambda, SNS, IAM, CloudWatch

## Testing
- `sales_raw.csv`: 8 rows read, 3 clean rows written,
  1 duplicate removed, 4 rows rejected
- `bad.csv`: failed with "Missing required columns" and sent an alert
- Output is organised into `clean/` and `rejected/` folders

## Troubleshooting
SNS publish failed with `AuthorizationError`. Fixed by allowing
`sns:Publish` on the topic in the Lambda execution role.

## What I learned
- Each AWS service needs explicit IAM permission for each action
- CloudWatch logs show who was denied, which action and which resource
 ## Screenshots

### 1. Trigger setup
![S3 EventBridge notifications](screenshot/01-s3-eventbridge-on.png)
![EventBridge rule](screenshot/02-eventbridge-rule.png)
![EventBridge target](screenshot/03-eventbridge-target.png)

### 2. Lambda and permissions
![Lambda code](screenshot/04-lambda-code.png)
![Environment variables](screenshot/05-lambda-env-variables.png)
![IAM role](screenshot/06-iam-role.png)

### 3. Results
![Clean bucket](screenshot/07-clean-bucket.png)
![Success email](screenshot/08-success-email.png)
![Failure email](screenshot/09-failed-email.png)

### 4. Troubleshooting
![Authorization error log](screenshot/10-troubleshooting-log.png) 
