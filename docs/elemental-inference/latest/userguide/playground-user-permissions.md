

# User permissions

In addition to permission to use the Elemental Inference console, the IAM identity that you sign in with needs the following permissions to use the playground:
+ Elemental Inference – `CreateFeed`, `AssociateFeed`, `GetFeed`, `ListFeeds`, `DeleteFeed`, `PutMedia`, and `GetMetadata`. A preview runs in your browser, so the console calls these with your permissions.
+ MediaConvert – `GetQueue`, `CreateQueue`, `CreateJob`, `ListJobs`, `GetJob`, and `CancelJob` (to cancel the job when you stop a preview)
+ `iam:PassRole` on the service role (MediaConvert requires this to run a job as the role)
+ IAM read permissions – `GetRole`, `ListAttachedRolePolicies`, `GetPolicy`, `GetPolicyVersion`
+ To let the console create the service role – `iam:CreateRole`, `iam:CreatePolicy`, `iam:AttachRolePolicy`
+ To let the console update the service role – `iam:CreatePolicyVersion`, `iam:DeletePolicyVersion`
+ Amazon S3 – `ListAllMyBuckets`, `ListBucket`, and `GetObject` on the input and output buckets, and `PutObject` on the output bucket (to save the results)

The IAM permissions in the preceding list apply to the service role and its policy, whose ARNs include the path `/service-role/`. For the ARNs, see [Service role](playground-service-role.md).

If the output bucket uses SSE-KMS with a customer managed key, your IAM identity also needs `kms:Decrypt` on that key to read a preview's segments and to play an earlier Smart Cropping job's output. To save a preview's results, it needs `kms:GenerateDataKey` on that key.