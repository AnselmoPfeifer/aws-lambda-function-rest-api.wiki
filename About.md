# About this project
On this section I will describe a quick overview of this project:

These Terraform scripts creates several AWS resources for a Lambda function, including an S3 bucket, an S3 object (uploading a Lambda function code), 
a DynamoDB table, an IAM role, an IAM policy, and the Lambda function itself. Additionally, it sets up an IAM policy attachment, 
allowing the Lambda function to access necessary resources. Let's break down the main components created by this script:

- S3 Bucket (aws_s3_bucket):
A random string is generated to ensure a unique bucket name.
The S3 bucket is created with a name composed of a label and a random string.

- S3 Object (aws_s3_object):
Uploads the Lambda function code (a zip file) to the S3 bucket.
The S3 object depends on the data.archive_file.lambda (the zip file) and the aws_s3_bucket.s3_bucket.

- DynamoDB Table (aws_dynamodb_table):
Creates a DynamoDB table named "Tasks" with specific attributes (task_id, task_name, task_owner).
Defines a global secondary index on task_name and task_owner.

- IAM Role (aws_iam_role):
Creates an IAM role assumed by the Lambda function.
The role is assumed by the Lambda service, allowing the Lambda function to use this role.

- IAM Policy (aws_iam_policy):
Defines an IAM policy allowing necessary permissions for the Lambda function:
  - Logs permissions for CloudWatch Logs.
  - S3 permissions for getting objects and listing buckets.
  - DynamoDB's permissions for all actions.

- IAM Policy Attachment (aws_iam_policy_attachment):
Attaches the IAM policy to the IAM role.

- Lambda Function (aws_lambda_function):
Depends on the S3 object and IAM role.
Creates a Lambda function with specific settings (name, runtime, handler, memory, timeout, etc.).
Uses the IAM role created earlier.
The function's code is sourced from the uploaded zip file in the S3 bucket.

- Lambda Function URL (aws_lambda_function_url):
Creates an AWS Lambda proxy integration endpoint for API Gateway.
Specifies CORS settings for the Lambda function.