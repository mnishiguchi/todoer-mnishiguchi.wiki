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