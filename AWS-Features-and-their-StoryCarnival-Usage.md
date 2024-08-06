
## Athena

[AWS Athena](https://docs.aws.amazon.com/athena/) is a feature that allows users to analyze data stored in S3 buckets using SQL.

#### _StoryCarnival Usage_

All queryable tables (demographic, log, month, responselog, session, usability, users, and week) can be made available here to test queries and analyze data. This is more of a middle ground between S3 data and AWS Quicksight. Use of this feature is not required, but all data is available here for viewing. 

## Cognito

[AWS Cognito](https://docs.aws.amazon.com/cognito/) lets you add user sign-up, sign-in, and access control to your web and mobile apps.

#### _StoryCarnival Usage_

We currently use the built-in Cognito UI to handle sign up, log in, and log out. The Cognito-provided UI has been buggy and has limited customizability (for example, we cannot display the UI in multiple languages with [[i18n|Multi-Language-Support-Using-i18n]]). An alternative option would be to create our own UI and use the [Cognito endpoints](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-userpools-server-contract-reference.html). 

AWS Cognito has both user pools and identity pools. We only use user pools (there are a few inactive identity pools that I believe can be safely deleted).

##### User Pools

This project uses three user pools: storycarnival, storycarnival-dev, and storycarnival-test. When a user navigates to the website, login/registration is facilitated using Cognito. User names, emails, creation/update dates, and account status are all stored within the different user pools, depending on the site configuration. From AWS, users can be disabled, added to groups, or forced to reset their passwords. 

Callback and logout urls as well as the domain name are also defined in the App integration section on AWS Cognito. 

In the Federation section, currently the only external federated identity provider that users can sign up through is Google.

Further information on set up can be found on the Wiki Page: [[AWS Cognito User Pool Set Up|AWS-Cognito-User-Pool-Set-Up]].

## Comprehend
[AWS Comprehend](https://docs.aws.amazon.com/comprehend/) is a suite of natural language processing (NLP) features which can be used to analyze text, notably to identify potentially sensitive information (names, addresses, etc.).

#### _StoryCarnival Usage_
The `censor-logs` lambda function uses Comprehend to identify personally identifiable information (PII) and censor it (replacing the PII with asterisks). This lambda function is not currently triggered by anything but its intent is to be used if at some point user-generated text is saved in system logs to ensure PII is not logged. Importantly, this Comprehend functionality is only available in English currently, so that would need to be taken into account before making this feature public.

## DynamoDB

[AWS DynamoDB](https://docs.aws.amazon.com/dynamodb/) is a key-value and document database.


#### _Story Carnival Usage_

DynamoDB is used to create tables like:

- ResponseLog
   - Stores user id and the status of survey responses in Qualtrics. Used to verify if a user has taken the surveys that pop up when they login. 
- Users
   - Stores user information from the production server, their role (parent or professional), make-your-own stories they have saved, and other preferences. 

## EC2

[AWS EC2](https://docs.aws.amazon.com/ec2/) is a web service that provides secure, resizable compute capacity in the cloud.

#### _Story Carnival Usage_

EC2 is where our servers are hosted. Credentials for using AWS services can be tied to these EC2 instances.


## Glue

[AWS Glue](https://docs.aws.amazon.com/glue/) is a serverless data integration service.

### _StoryCarnival Usage_

AWS Glue crawlers are used to accesses two data stores, extract metadata, and create table definitions in the AWS Glue Data Catalog. These are used to prep data for Athena/Quicksight.

## Lambda

[AWS Lambda](https://docs.aws.amazon.com/lambda/) is a serverless compute service that runs code in response to events and automatically manages the underlying compute resources.

### _StoryCarnival Usage_

There are 4 Lambda functions currently in use for [[Qualtrics Responses|AWS-Lambda-and-Qualtrics-Responses]]:

- s3-month-upload
   - Description: Uploads per month survey responses from Qualtrics csv to DynamoDB table
   - This is a python function
   - To trigger its execution:
      - CSV files added to the S3 buckets for each survey
   - This function updates the ResponseLog DynamoDB table when there are new survey responses to reflect the next time users should be prompted to take a survey.
   - Detailed comments regarding the code can be found in the AWS Lambda function
- month-zip-upload
   - Description: Unzips files with Qualtrics survey data in S3 and uploads data to folders in the S3 bucket `csv-storcarnival`
   - This is a python function
   - To trigger its execution:
      - Zip files added to the S3 buckets for each survey zip file
   - Detailed comments regarding the code can be found in the AWS Lambda function
- sns-upload-trigger
   - Description: Gets authorization token from SNS and gets the Qualtrics survey response as zip file to upload to csv-storycarnival/…
   - This is a node.js function
   - 1 event triggers its execution:
      - SNS message posted to AuthToken 
- sns_invoke
   - Description: Sends a request to Qualtrics for the survey response files, and uploads the AuthToken to AWS SNS.
   - This is a node.js funcion
   - 1 event triggers its execution:
      - API Gateway request

1 lambda function is used to send an email to users after they confirm their email address:

- sendPostVerificationEmail
   - Description: triggered by the AWS Cognito user pools, this function emails a user a link to the website when they complete email verification.
   - This is a nodejs function
   - To use: configure a test event specifying your email address as in the following example:
   ```
   {
     "request": {
       "userAttributes": {
       "email": "your-email@uiowa.edu",
       "email_verified": true
     }
   },
     "response": {}
   }
   ```
   - Known bugs: emails sent via SES triggered by Cognito may be automatically blocked by certain email accounts, especially organization-managed accounts. 

1 lambda function can be called manually to send an announcement email to users in a Cognito User Pool:

- sendAnnouncementEmail
   - Description: gets email addresses for all users in a specified user pool and uses AWS SES to send an email to them.
   - This is a nodejs function
   - To use: update the subject and body fields to specify the content of the email, deploy your changes, configure a test event matching the format specified below, and then run the test to send an email to all the users in the user pool specified in the event. **You can create a test user pool in AWS Cognito with just yourself as a user to do a trial run before sending an email to the entire dev/production pool.**
   ```
   {
     "request": {
     "userPoolId": "insert-user-pool-id"
     },
    "response": {}
   }
   ```

1 lambda function can be called manually to semi-automate the process of generating audio for premade stories:

- generateStoryAudio
   - Description: Used to generate mp3 files with AWS Polly speech synthesis given a speaker name, text to synthesize into speech, and filename. Will zip mp3 files and upload to a given s3 bucket.
   - This is a python function
   - To use: In the `lambda_handler` specify a descriptive `folder_name` for the zipped output to be stored in (for example, "Missing_Bunny_en"), replace existing `myzip.write...` statements with statements that match the following format: `myzip.write(generate_audio_file("Cat", "This is the text I will say!", "slide01")). Run a test with an empty event, navigate to the S3 bucket called `premade-story-audio-temp`, open the folder that matches the name you specified, and download the zip archive with all the map3 files for the story.

1 lambda function can be called manually to update data on users that have been sent MiniBird kits in the mail:

- updateUserTable
   - Description: Used as needed to denote when users have been sent a voice agent kit in the mail.
   - This is a python function
   - To use: put the embedded data `val` from each Qualtrics survey response in the toReplace array, then run a test (you may first need to configure a test with the event `{}`). 

1 lambda function is used in the not yet fully implemented censored logging:
- censor-logs
   - Description: can be used to log user-entered text and replace personal information (identified using AWS Comprehend) with asterisks to censor it.
   - This is a nodejs function
   - To use: trigger events will need to be configured to use this function (for example, when `agent-actions.csv` is uploaded to the `storycarnival-logs` s3 bucket). For now, it records output in `agent-actions/censored-agent-actions.csv`. You may need to configure a test event like the one outlined in [[Logging User Text Inputs|Logging-User-Text-Inputs]].



## Polly

[AWS Polly](https://docs.aws.amazon.com/polly/) is a speech synthesizer with several customizable options to generate text-to-speech and save generated audio files. This customization can be done using the markup language SSML.

##### _StoryCarnival Usage_

We use Polly to generate the audio files for stories and for the voice agent. 

To generate audio files for the stories: 
1. Pull up Polly in the AWS console
1. Select "Standard" voices
1. Switch to the SSML view
1. Edit the SSML tags for the appropriate voice (see below for details)
1. Enter the text the character should say
1. (Optional) Listen to the generated speech
1. Download the speech as an mp3

**English Audio Voices Settings for AWS Polly**
* Narrator:
British-Emma-70% rate

* Bear:
Australian-Nicole-85% rate-+30% pitch

* Cat:
Justin-85% rate-+30% pitch

* Dog:
US-Salli-85% rate-+40% pitch

* Monkey:
Indian-Aditi-85% rate-+30% pitch

* Horse:
Welsh-Geraint-85% rate-+50% pitch

* MiniBird:
US-Ivy-85% rate-+100% pitch

**Spanish Audio Voices Settings for AWS Polly**
* Narrator:
US-Penélope-85% rate
amazon:effect vocal-tract-length="+5%"

* Bear:
US-Lupe-85% rate-+30% pitch

* Cat:
US-Penélope-85% rate-+30% pitch

* Dog:
Mexican-Mia-80% rate-+60% pitch
amazon:effect vocal-tract-length="-10%"

* Monkey:
Mexican-Mia-85% rate-+30% pitch

* Horse:
US-Miguel-85% rate-+50% pitch

* MiniBird:
US-Lupe-85% rate-+100% pitch
amazon:effect vocal-tract-length="-15%"

In scripts/ChattyKathy.js, there is a post request made to `/polly`. In app.js, the behavior for this call is defined -- it makes the call to `Polly.synthesizeSpeech` and sends back the resulting audio file in its response.

## Quicksight

[AWS Quicksight](https://docs.aws.amazon.com/quicksight/) is a scalable, serverless, embeddable, machine learning-powered business intelligence (BI) service built for the cloud that lets you easily create and publish interactive dashboards.

### _StoryCarnival Usage_

Each team member can create their own dashboard with analyses based on the Athena datasets (e.g., with log data).

Information on how the Quicksight dashboard is configured and the steps to get data from DynamoDB to Quicksight can be found on the Wiki page: [Dashboard Configuration and Data Storage](Implemented-Features/Dashboard-Configuration-and-Data-Storage). 

## S3

[AWS S3](https://aws.amazon.com/s3/) is an object storage service that offers industry-leading scalability, data availability, security, and performance. 

#### _StoryCarnival Usage_

S3 buckets are essentially folders for storing different types of data in the AWS console.

## SES

[AWS SES](https://docs.aws.amazon.com/ses/) is an email service (Simple Email Service) which allows us to email storycarnival users programmatically from a set email account. 

#### _StoryCarnival Usage_
SES is used in Cognito User Pools to customize email messages sent to users automatically when they create an account and vverify their email address. SES is used to send messages in the `sendPostVerificationEmail` and `sendAnnouncementEmail` lambda functions. Some inboxes (especially organization-managed systems) will block messages sent by SES, so we may want to consider alternatives.