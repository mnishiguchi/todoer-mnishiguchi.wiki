```sh
# Set up Congnito
amplify add auth
amplify push

# Verify that Cognito is installed
cat src/aws-exports.js
```

```sh
# Switch from API key to Amazon Cognito User Pool (if applicable)
amplify api update
amplify push

# Create resolvers based on annotated graphql schema in amplify/backend/api/[api-name]/schema.graphql
amplify api gql-compile

# Generate code for queries, mutations and subscriptions
amplify codegen add
```

## Create a user in AWS console

https://console.aws.amazon.com/cognito/users

- a user that logs into the app
- a user for our AWS console use