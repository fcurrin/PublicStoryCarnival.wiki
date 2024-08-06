Environment variables may need distinct values for different environments (e.g., local testing vs. development server vs. production server). These variables are defined in a `.env` file.

# What Environment Variables Need to Be Defined

```
USER_POOL_ID
REGION
COGNITO_CLIENT_ID
COGNITO_DOMAIN
COGNITO_CALLBACK_URL
SESSION_SECRET
GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET
DYNAMO_ENDPOINT
DYNAMO_LOG_TABLE
DYNAMO_USER_TABLE
SURVEY_TABLE
SURVEY_IDS
SURVEY_IDS_ES
HOME_ADDRESS
API_GATEWAY
LANDING_PAGE
RESEARCHERS
S3_BUCKET
S3_ENDPOINT
```

# Encrypting/Unencrypting Files

If you want to encrypt your `.env` files, consider using a tool like [git-secret](https://sobolevn.me/git-secret/).