

# Permissions to manage custom test templates

The following actions manage custom test templates. All of them except `ListTestTemplates` act on a `test-template` resource. All of them except `ListTestTemplates` and `CreateTestTemplate` support the `aws:ResourceTag/${TagKey}` condition key.


| Action | Grants permission to | 
| --- | --- | 
| resiliencehub:CreateTestTemplate | Create a custom test template. Supports the aws:RequestTag/${TagKey} and aws:TagKeys condition keys. The template has no ARN yet, so scope this action with tag conditions, not by ARN. | 
| resiliencehub:CreateTestTemplateVersion | Create a new version of a test template. | 
| resiliencehub:UpdateTestTemplate | Update the description and organization access of a test template. | 
| resiliencehub:DeleteTestTemplate | Delete a test template. | 
| resiliencehub:GetTestTemplate | Retrieve a test template. | 
| resiliencehub:ListTestTemplateVersions | List the versions of a test template. | 
| resiliencehub:ListTestTemplates | List available test templates. | 

To manage tags on a template after you create it, use `resiliencehub:TagResource`, `resiliencehub:UntagResource`, and `resiliencehub:ListTagsForResource`.

To create and edit templates in the console, you also need the following permissions. The console uses them to list the fault actions and their parameters, and to list SSM documents and read their parameters.

```json
{
  "Version": "2012-10-17"		 	 	 ,
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "fis:ListActions",
        "fis:GetAction",
        "ssm:ListDocuments",
        "ssm:DescribeDocument"
      ],
      "Resource": "*"
    }
  ]
}
```