Welcome to the AWS-Arch wiki!

# Sample AWS Architecture

## Architecture Diagram

![Architecture Diagram](https://github.com/spkash-co-in/AWS-Arch/blob/master/spkash-co-in%20AWS%20Arch.jpg)


***

## AWS Mobile Hub
### Auto-generate Mobile iOS/Android code
1. AWS Mobile Hub can be used to auto generate client side SDK
2. AWS Mobile Hub auto-creates cloud side Cognito Identity Pools & IAM roles/policies
3. Available options/features on SDK generation
 * User Sign-in
 * User Data Storage
 * App Analytics
 * Push Notifications
![AWS Mobile Hub ]( https://github.com/spkash-co-in/AWS-Arch/blob/master/spkash-co-in%20AWS%20MobileHub.JPG)







## AWS Cognito User Pools
### User Identity Management
1. Cognito Fully Managed User Directory can be used to create users (Standard+custom Attributes available)
2. Cognito User Pools can be used as Identity Authentication provider
3. Optionally Facebook/Twitter/Google/SAML can be used
(Table 3 - User Sign-in Identity Provider)

## Registering users
1. Send Registration request
2. SMS/Email verification
3. Confirm registration
4. Successful registration
(Table 1 - Register, Sign-in)

## Sign-in
1. Authenticate (SRP)
2. Optional - CAPTCHA, custom 2FA
3. JWT Tokens ( Id+Access+Refresh)

## AWS Cognito Federated Identities
### Request AWS Credentials
1. Exchange JWT Tokens  for temp AWS Credentials from AWS Cognito Federated Identities (uses AWS Security Token Service)
2. Temp AWS Credentials (Access Key+Secret Key + Session Token) are provided

## Cognito Sync 
### User Cloud sync across devices
