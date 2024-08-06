1. Open Cognito in the AWS Console
1. Follow the steps to create a new User Pool
    1. Attributes: 
        - email - allow users to sign up and sign in with their email address (rather than a username)
        - name
    1. Password Policy
        - 8 char, require number, require uppercase, require lowercase
    1. Verification
        - Require email verification
        - create a new role for sending SMS messages
    1. Message Customizations
        - optional, customized email verification to send a link instead of a code
    1. App Clients
        - Add a new app client
        - This will create an App Client ID and App Client Secret. These are needed to access the user pool from the application.


1. Finalize the settings to create the new User Pool. After creation there will be a Pool ID generated. This is needed for use in the application.
1. After the User Pool has been created, navigate to App Integration > Domain Name and select a domain name for the app client. This domain/URL is needed for the next step.

## Set Up Identity Providers
To enable sign-in with google, google must be added as an identity provider
[Follow these steps](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-social-idp.html)

After the Google app client has been created, return to the Cognito Console to add the Client ID and Client Secret to the User Pool Settings at Federation > Identity Providers

- enter the Client ID, Client Secret
- 'authorize scope' should be `profile email openid`

Go to Federation > Attribute mappings
Set the Google attribute "name" to map to User Pool attribute "name" (this is only required if "name" was selected as a required attribute in the first step)
 

## App Client Settings

After Google has been added as an identity provider, navigate to App Integration > App client settings

- Select 'Google' and 'Cognito User Pool' as identity providers
- Set the callback URLs accordingly`
- Set the logout URLs
- Allowed OAuth Flows
    - select 'Authorization Code Grant'
- Allowed OAuth Scope
    - email, openid, profile, aws.cognito.signin.user.admin (the last one is important or the sign in/up won't work)
