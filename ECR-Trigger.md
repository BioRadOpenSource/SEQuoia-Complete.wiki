# Automate Image Upload

## ECR Upload Triggers Lambda Function

### Method 1

1. CloudTrail logs into CloudWatch
1. CloudTrail records `PutImage` event
1. Create Logs Metric Filter for `PutImage` event
1. Add Alarm to Filter Publishing message to SNS Topic
1. Lambda Function subscribes to SNS topic and invoked when message arrives

### Method 2

1. CloudTrail logs into CloudWatch
1. CloudTrail records `PutImage` event
1. Create an Event Rule in Cloudwatch with a pattern as above except with eventName added limited to PutImage events.
1. Set Target to the Lambda function which is called each time a new image is uploaded

### Method 3

1. CloudTrail writes to S3
1. Set Lambda Function to trigger when CloudTrail writes to S3
1. Lambda Function filters for latest PutImage
