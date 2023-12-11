# Welcome wiki page about Lambda-Function Rest API 

## Project Summary

To summarize this project I will use a few steps:
* Developing this project using Python 3.x and Terraform was an excellent opportunity to improve my 
understanding of how AWS lambda functions work and how Terraform can be used.

* I can also consider here that the step related to creating documentation about the CICD process was important 
because I highlighted my understanding of the importance of Continuous Integration and Continuous Delivery in the code life cycle.

* For the Optional part of the Assignment, I did not write anything on the code. But instead Terrrform/Python script I will explain more about this step here:
  - Description: Optional: At a weekly interval, a summary file containing the total number of items of the DB should be generated from the datastore and stored in an S3 bucket.
  
  - Comments: To attempt to this request, I can use another AWS lambda function to run an additional Python script, 
  on this script, we can have and simple DynamoDB table scan create and text file, and publish it to an s3 bucket. 
  To setup a cron scheduler for this lambda I can use the following terraform resources:
  aws_cloudwatch_event_target, and aws_cloudwatch_event_rule with schedule_expression parameter set to weekly interval.