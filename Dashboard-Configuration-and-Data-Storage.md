AWS QuickSight is a service that allows users to create interactive dashboards. AWS Services mentioned:

- S3
- EC2
- IAM
- Glue
- Athena
- QuickSight

## Filtering out Logs of Researchers' Activities

When research team members sign up for an account, we need to denote them as a researcher in the log files so we can filter out their activitity when we analyze the data. 

To do this, when a research team member creates a new account, we need to look up their email address in the Cognito user pool (through the AWS console) and grab their "username" (id). We will add this id to the list stored in the RESEARCHERS env variable.

If there is pre-existing activity from this account in the log files that is not marked appropriately, we can retroactively take care of this by running the python file `update-log-file-research-team.py`. **Note that this replaces the log files, so it is a good idea to make a backup just to play it safe.**

## Data Storage

QuickSight connects to data stored in AWS Athena. To access log data in QuickSight:

1. Append logs to csv files stored in the untracked `/logs` project folder (see `started-stories.csv`, `completed-stories.csv`, and `agent-actions.csv` as examples). This can be done with [fast-csv format](https://c2fo.github.io/fast-csv/docs/formatting/examples/) -- see `app.js` for examples with the existing log files.
2. In `app.js` there is a call to `cron.schedule` which uploads the log files to an S3 bucket every Friday at midnight. The bucket name and endpoint must be specified in environment variables on the EC2 instances (the EC2 instances have an IAM policy attached to them which gives them permission to upload files to S3).
   1. For new files, you will need to add a new folder to the S3 buckets and add it as a resource in the IAM policy.
   2. Add a call to `uploadLogFile` to `cron.schedule` in `app.js` specifying the folder and filename.
   3. Add the newly created folders as resources in the permissions policy for the EC2 instances.
3. Add the new folders as data sources in the appropriate crawlers in Glue. This will grab the data from S3 and insert it into a database that Athena can query.
4. At this point, you should be able to go to AWS Athena, select the database 'story-crawler' and see your newly added table appear. You can execute test queries in Athena or directly in QuickSight.

## AWS QuickSight

Within QuickSight, you have the option to add datasets, analyses, and dashboards. Adding a new Athena dataset allows you to select tables from Athena and add SQL queries. Once you add a dataset, the analyses option allows you to visualize the data using charts and figures. You can have multiple datasets from different tables in one analysis. Once you have a completed analysis, you can share it to a dashboard. Dashboards can be shared among users who have a QuickSight subscription.