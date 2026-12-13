

# Delegated administrator setup errors


| Error | Cause | Resolution | 
| --- | --- | --- | 
| `AWSOrganizationsNotInUseException` | Organizations not enabled | Enable AWS Organizations with all features. | 
| `AccountNotRegisteredException` | Account is not a member of the organization | Verify account membership. | 
| `ConstraintViolationException` | Service trust not enabled | Run enable-aws-service-access first. | 
| `AccessDeniedException`: "This account is not in an organization with AWS Resilience Hub trusted access enabled, or the organization sync has not completed yet." | You set up the Organizations integration recently and organization operations aren't available yet, or your account isn't in an organization with trusted access enabled. | Wait and try again. If the error continues, verify that trusted access is enabled for resiliencehub.amazonaws.com. | 
| `AccessDeniedException`: "Only the delegated administrator or management account can enable policy sharing" (or "system sharing") | You're calling from a member account. | Enable sharing from the delegated administrator or management account. | 