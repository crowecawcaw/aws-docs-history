

# First-party integrations

For a first-party integration, Amplify checks that the resource exists in your account when you create the integration. When you connect the integration to an environment, Amplify sets the service’s environment variables. In the `scoped` mode, each deployment’s session policy limits your app to the actions that it needs on that resource. Amplify doesn’t add these actions to the environment’s role, so a role of your own must allow them. First-party integrations work in both role permissions modes, `scoped` and `full`.

The following table lists the first-party integrations.


| Service | Type | Description | 
| --- | --- | --- | 
|  [Amazon S3](integrations-amazon-s3.md)  |  `s3`  | Object storage for files and assets. For more information, see [Amazon S3](AmazonS3/latest/userguide/Welcome.html). | 
|  [Amazon Aurora DSQL](integrations-amazon-aurora-dsql.md)  |  `dsql`  | PostgreSQL-compatible serverless database. For more information, see [Amazon Aurora DSQL](aurora-dsql/latest/userguide/what-is-aurora-dsql.html). | 
|  [Amazon Bedrock](integrations-amazon-bedrock.md)  |  `bedrock`  | AI foundation models for generative AI. For more information, see [Amazon Bedrock](bedrock/latest/userguide/what-is-bedrock.html). | 