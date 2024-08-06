## Qualtrics Responses and API

Qualtrics stores all survey responses taken from the site, and we log response metadata to track which users still need to take a survey.

Qualtrics has an [API](https://api.qualtrics.com/) that we use.

One of the features of the API is the ability to export data from survey responses. We use this data to store information about which surveys a user needs to take in the ResponseLog DynamoDB table. We query that table to update the buttons displayed on the /survey page. 

## AWS Lambda

[AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) is an event driven, serverless computing platform. In order to get responses from Qualtrics and upload them to DynamoDB, there is an event/trigger group of Lambda functions that automates the process. Note that lambda functions cannot be renamed, so some of the names here are relics from when there were separate functions for each survey.

The functions execute in the following order:
1. On the execution of the API Gateway response, the lambda function sns_invoke is run. This function makes a request to Qualtrics and gets an authorization token needed to export the survey responses. This authorization token is then uploaded to AWS SNS.

2. On the upload of the authorization token to the SNS topic AuthToken, the next Lambda function (sns-upload-trigger) is executed. This function gets the response metadata of each survey in .zip format and uploads them to their respective S3 buckets. 

3. The zip upload to the S3 buckets triggers the next lambda function: month-zip-upload. This function unzips the newly uploaded files so they can be used as csv files.

4. The csv file upload to the S3 buckets triggers the last lambda function (s3-month-upload) which updates the dates each user last took each type of survey in the DynamoDB table.

