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
