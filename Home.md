Welcome to the PublicStoryCarnival wiki!

# Overview of App Structure & Notes:
- The app.js file contains the node routes and content you would generally find in node modules. In the future, it would be useful to break this file up and make it more modular.
- HTML files are stored in `/views` and JavaScript files are stored in `/scripts`. Images and audio files for the premade stories and slideshows are stored in `/public` and images and audio files for the make-your-own templates are stored in `/assets`. Dictionary files in `/dicts` define the content used in the English (en) and Spanish (es) versions of the site. This content is slotted into the HTML using the [ejs](https://ejs.co/) templating language and the [i18n-2](https://www.npmjs.com/package/i18n-2) package. 
- Certain features of the app rely on various AWS services, which is outlined [here](https://research-git.uiowa.edu/story-carnival/story-carnival-app/-/wikis/Resources/AWS-Features-and-their-StoryCarnival-Usage) and on feature-specific pages.
- The current version of the app uses v2 of the AWS API. Support for this version of the API will end in September of 2025, at which point the app should ideally be fully migrated over to [v3](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/introduction/). Here are the [update notes](https://github.com/aws/aws-sdk-js-v3/blob/main/UPGRADING.md) and a [potentially useful guide](https://cloudonaut.io/migrating-to-aws-sdk-js-v3-lessons-learned/).

# Running the app locally:
1. [Install Node.js](https://nodejs.org/en/download/)

2. Clone the repository. 

3. Configure the environment variables to fill in information about sensitive resources (AWS services that require credentials, etc.). There are also some constants in `app.js` that will need to be filled in. You will need to define, minimally:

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

4. Install dependencies via
 `   $ npm install`

5. Run the app 
 `   $ node ./bin/www`