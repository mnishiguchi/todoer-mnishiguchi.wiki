## Velocity Template Language(VTL)

- A simple programming language.
- Your input is variables such as `$context` and the output is a JSON document.
- Strings, lists, maps and numbers can be altered in VLT
- Can be used to:
  - set defaults
  - normalize values using built-in functions such as `String.upper()` or `$util.defaultNull`
- Because GraphQL can include Cognito user and group information, resolvers can perform object-level authorization.

## Resolver

- a transformation written using Velocity Template Language(VTL)
- consists of:
  - request mapping template
  - response mapping template

```
                         _______schama________
                        |                     |
client -> request template  -> data source -> response template -> client
           $ctx.args.input     (DynamoDB etc)  $ctx.result
           Format request                      Dump JSON
```

- docs: https://docs.aws.amazon.com/appsync/latest/devguide/resolver-util-reference.html

## Queries

- example queries: https://gist.github.com/mnishiguchi/afdb9863cefdea21f9543871c2f4991b

## Amplify Schema Annotations

- GraphQL transform doc: https://aws-amplify.github.io/docs/cli-toolchain/graphql
- can be added either on a type or attribute
- amplify generates schema based on a basic schema with annotations

```
type MyType @HERE {
  AttributeWhatever: SomeType @HERE
}
```

### `@model`

- Create a DynamoDB table
- Create a bunch of methods for queries, mutations and subscriptions

### `@versioned`

- Add an increamenting counter to a model
- Great for offline conflict resolution

### `@auth`

- requires Cognito
- can automatically add an `owner` field to a model
- can access Cognito groups, user name and ID
- can restrict to a custom cognito group as in `@auth(rules: [{allow: owner}])`

### `@connection`

- support for one-to-one or one-to-many relationships
- used for objects that have children such as quizzes with questions
- can help avoid DynamoDB record size limit

### `@searchable`

- automatically streams records to ElasticSearch
- search by match, matchPhrase, multiMatch etc
- DynamoDB still maintains records but ElasticSearch is used for searches

## Examples

- https://github.com/ACloudGuru-Resources/Course_Introduction_to_AWS_AppSync/tree/master/schemas

```
type Todo @model @versioned @auth(rules: [{allow: owner}]) {
  id: ID!
  name: String!
  status: String!
}
```

```
type Question @model @versioned {
  id: ID!
  text: String!
  tags: [String]
  links: [String]
  explanation: String
  answers: [Answer] @connection(name: "QuestionChoices")
}

type Answer @model @versioned {
  id: ID!
  text: String
  correct: Boolean
  question: Question @connection(name: "QuestionChoices")
}

type Quiz @model(queries: {list: "listQuizzes", get: "getQuiz"}) @versioned {
  id: ID!
  title: String!
  questions: [Question] @connection
}
```