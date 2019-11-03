## Two options

### S3

- simple
- no caching
- less management

### S3 + CloudFront

- content is cached close to users
- fine-grained control over cache lifecycles
- custom SSL certifications
- multiple domain names

```bash
amplify status

amplify hosting add
amplify publish

amplify status
```

## `amplify push` vs `amplify publish`

### Both

- Update resources in CloudFormation
- Pushes API, CDN and other changes

### Only `amplify publish`

- Build React app
- Publishes static content to S3
