

# Tagging IAM CODA resources

In AWS IAM Cross Organization Delegation and Access (IAM CODA), service providers tag the resources in their account, and IAM CODA adds its own tags to the resources that it creates in customer accounts. For more information, see the page that applies to you:
+ Service providers – For the resources that you can tag and the rules for their tags, see [Tagging IAM CODA resources as a service provider](provider-tagging.md).
  + [Resources that you can tag](provider-tagging.md#provider-tagging-resources)
  + [How IAM CODA uses tags](provider-tagging.md#provider-tagging-rules)
  + [Delegation tags and role tags](provider-tagging.md#provider-tagging-role-tags)
  + [Rename or tag an access group](provider-access-groups.md#provider-access-groups-update)
  + [ABAC with IAM CODA](security_iam_service-with-iam.md#security_iam_service-with-iam-tags)
  + [Creating a resource with tags fails](provider-troubleshooting.md#provider-troubleshooting-tagging)
+ Customers – For the tags that IAM CODA adds to the stack, the StackSet, and the roles in your accounts, see [What IAM CODA creates when you accept](customer-role-deployment.md#customer-role-deployment-resources). The roles can also have tags that the service provider specified. To view those tags, see [Accept or reject a delegation request](customer-delegation-request.md).