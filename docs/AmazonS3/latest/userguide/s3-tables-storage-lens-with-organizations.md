

# Using Amazon S3 Storage Lens for Tables with AWS Organizations

If you use AWS Organizations, you can create an organization-level Amazon S3 Storage Lens for Tables configuration that collects metrics across the accounts in your organization. An organization-level configuration gives you a single view of table bucket storage, activity, and maintenance across your member accounts.

To use an organization-level configuration, you enable Amazon S3 Storage Lens for Tables trusted access by using your AWS Organizations management account. After enabling trusted access, you can optionally register a member account as a delegated administrator so that it manages organization-level configurations on behalf of the management account. Amazon S3 Storage Lens for Tables uses a service-linked role to collect and aggregate metrics across your member accounts. For more information about trusted access and the permissions required, see [Setting Amazon S3 Storage Lens for Tables permissions](s3-tables-storage-lens-permissions.md).

**Topics**
+ [Enabling trusted access for Amazon S3 Storage Lens for Tables](s3-tables-storage-lens-organizations-enable-access.md)
+ [Disabling trusted access for Amazon S3 Storage Lens for Tables](s3-tables-storage-lens-organizations-disable-access.md)
+ [Registering a delegated administrator for Amazon S3 Storage Lens for Tables](s3-tables-storage-lens-organizations-register-admin.md)
+ [Deregistering a delegated administrator for Amazon S3 Storage Lens for Tables](s3-tables-storage-lens-organizations-deregister-admin.md)