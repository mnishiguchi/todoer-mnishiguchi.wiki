## 1. Create IAM roles for AppSync

- Go to [IAM console (Roles)](https://console.aws.amazon.com/iam/home#/roles)

- Create a role for accessing data source
  - grants AppSync access to DynamoDB tables or other data sources
  - [example](https://github.com/mnishiguchi/quizbiz_mnishiguchi/wiki/Data-source-access-policy-example)
- Create a role for logging
  - grants AppSync access to send logs to CloudWatch

## 2. Create a separate Amplify CLI user

- Go to [IAM console (Users)](https://console.aws.amazon.com/iam/home#/users)

- By having a new separate IAM user for AppSync, we can turn them off anytime.
- Grant the AppSync user access to administer IAM, S3, APPSync, CloudFormation and Cognito.
- IAM user config:
  - Programatic access only
  - AdministratorAccess policy

## 3. Run `amplify init`

- Apmlify will create CloudFormation stack and necessary resources as the IAM user created above.

```
$ amplify init
...
Using default provider  awscloudformation

For more information on AWS Profiles, see:
https://docs.aws.amazon.com/cli/latest/userguide/cli-multiple-profiles.html

? Do you want to use an AWS profile? No
? accessKeyId:  AKIA4DJKY6**********
? secretAccessKey:  N/lpJ71CoP3jVd9CgOSY********************
? region:  us-east-1
⠧ Initializing project in the cloud...
```

```
$ amplify status
Scanning for plugins...
Plugin scan successful

Current Environment: dev

| Category | Resource name | Operation | Provider plugin |
| -------- | ------------- | --------- | --------------- |
```




