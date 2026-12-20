

# Service role

The console creates `ElementalInferencePlaygroundServiceRole` when you choose **Create service role** on the **Create preview** page, after you enter the input and output locations. It creates the role and its permissions policy, `ElementalInferencePlaygroundServiceRolePolicy`, with the IAM path `/service-role/`. In the following ARNs, replace `{{111122223333}}` with your AWS account ID:
+ `arn:aws:iam::{{111122223333}}:role/service-role/ElementalInferencePlaygroundServiceRole`
+ `arn:aws:iam::{{111122223333}}:policy/service-role/ElementalInferencePlaygroundServiceRolePolicy`

AWS Elemental MediaConvert assumes the role (`sts:AssumeRole`). The role's Elemental Inference permissions are scoped to resources in your account, and its Amazon S3 permissions are scoped to your buckets:
+ Elemental Inference – `CreateFeed`, `AssociateFeed`, `PutMedia`, `GetMetadata`, `DeleteFeed`, and `TagResource`. `TagResource` is limited to the tag `ManagedByService` with the value `AWSElementalMediaConvert`.
+ Amazon S3 – `GetObject` on the input bucket and `PutObject` on the output bucket

The role runs only the MediaConvert job, and a preview's MediaConvert job doesn't call Elemental Inference. The console creates the preview's feed with your own permissions. For more information, see [User permissions](playground-user-permissions.md).

If a later preview uses other buckets, choose **Update role permissions**. The update adds those buckets and keeps the ones that the role already covers. The console can update the role only while the permissions policy that it created, `ElementalInferencePlaygroundServiceRolePolicy`, is attached to the role. Otherwise, for example if you created the role yourself, the console says that it doesn't manage the role after you enter the input and output locations. It then offers neither **Create service role** nor **Update role permissions**. Make sure that the role has the permissions in the preceding list for your input and output buckets.

If your output bucket uses SSE-KMS with a customer managed AWS KMS key, add a policy to the role that allows `kms:GenerateDataKey` and `kms:Decrypt` on that key, only through Amazon S3 in the bucket's Region (`kms:ViaService`, for example `s3.us-east-1.amazonaws.com`). Otherwise, the preview fails with an access denied error.