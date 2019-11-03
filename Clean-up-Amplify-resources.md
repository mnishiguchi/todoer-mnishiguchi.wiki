## Before

- `git add and push` for all the changes
  - ex. `schema.graphql`
- Take a back up for database in needed

## With `amplify delete` command

- Run `amplify delete`
  - All resources managed by Amplify will be deleted such as DunamoDB tables, IAM toles, AppSync resolvers and S3 buckets
- Disable or delete user for Amplify

## Manually

Alternatively we can manually clean up resources

- Delete AppSync API
- DeleteDynamoDB tables
- Delete IAM roles
  - db access
  - logging