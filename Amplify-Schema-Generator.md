## Create a new API from annotated graphql schema

```
amplify api add
? Do you have an annotated GraphQL schema? Yes
? Provide your schema file path:

amplify push

| Category | Resource name   | Operation | Provider plugin   |
| -------- | --------------- | --------- | ----------------- |
| Api      | quizbiz         | Create    | awscloudformation |
| Hosting  | S3AndCloudFront | No Change | awscloudformation |
? Are you sure you want to continue? Yes
? Do you want to generate code for your newly created GraphQL API (Y/n) n
```

## `schema.graphql`

- Annotated graphql schema file is stored in `amplify/backend/api/[api-name]/schema.graphql`.
- Can be modified later.

## Compile annotated graphql schema

```
$ amplify api gql-compile

GraphQL schema compiled successfully.

$ amplify status

Current Environment: dev

| Category | Resource name     | Operation | Provider plugin   |
| -------- | ----------------- | --------- | ----------------- |
| Api      | todoerMnishiguchi | Update    | awscloudformation |
| Hosting  | S3AndCloudFront   | No Change | awscloudformation |
| Auth     | todoerMnishiguchi | No Change | awscloudformation |

$ amplify push
```

## Graphql Schema Examples

- https://github.com/ACloudGuru-Resources/Course_Introduction_to_AWS_AppSync/tree/master/schemas