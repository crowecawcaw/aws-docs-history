

# Associate or disassociate your IAM Identity Center instance

You don't need to associate an AWS IAM Identity Center instance with your S3 Access Grants instance if it uses the [simplified experience for trusted identity propagation](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html), or if your users sign in through IAM federation. With the simplified experience, IAM Identity Center adds the user's identity to each AWS session. IAM Identity Center instances, including new ones, use the legacy experience until you turn on the simplified experience. If your instance uses the legacy experience, choose one of these options.
+ Turn on the simplified experience. You don't need to associate the instance with your S3 Access Grants instance. Application-scoped grants stop matching. To keep access for those users, create grants without an application ARN.
+ Keep the legacy experience, and associate the instance with your S3 Access Grants instance.

For more information, see [S3 Access Grants and corporate directory identities](access-grants-directory-ids.md).

If your IAM Identity Center instance uses the simplified experience for trusted identity propagation, you can disassociate it from your S3 Access Grants instance. Your existing grants that use IAM Identity Center user and group IDs continue to match. Application-scoped grants stop matching after the instance uses the simplified experience. Before you disassociate, confirm that your users can still access their data.

You can associate an IAM Identity Center instance by using the AWS Command Line Interface (AWS CLI), the Amazon S3 REST API, and the AWS SDKs. You can disassociate an IAM Identity Center instance by using the Amazon S3 console, the AWS CLI, the Amazon S3 REST API, and the AWS SDKs.

## Using the S3 console
<a name="access-grants-instance-idc-console"></a>

In the Amazon S3 console, you can disassociate an IAM Identity Center instance. To associate an IAM Identity Center instance, use the AWS CLI, the Amazon S3 REST API, or the AWS SDKs.

**To disassociate an IAM Identity Center instance from an S3 Access Grants instance**

1. Sign in to the AWS Management Console and open the Amazon S3 console at [https://console.aws.amazon.com/s3/](https://console.aws.amazon.com/s3/).

1. In the left navigation pane, choose **Access Grants**. 

1. On the **S3 Access Grants** page, choose the Region that contains the S3 Access Grants instance that you want to work with.

1. Choose **View details** for the instance. 

1. On the details page, in the **IAM Identity Center** section, choose **Deregister**. This section appears only if an IAM Identity Center instance is associated with your S3 Access Grants instance.
**Important**  
After you deregister an IAM Identity Center instance, its users and groups lose access to S3 data through your grants, unless the instance uses the simplified experience for trusted identity propagation.  
Your grants aren't deleted, and grants for IAM users and roles aren't affected.
Application-scoped grants stop giving access, even if the instance uses the simplified experience. To keep access for those users, create grants without an application ARN.
After you deregister, you can't register an instance again in the Amazon S3 console.
Before you deregister, confirm that the instance uses the simplified experience so that your users keep access to data.
Learn more about the [simplified experience for trusted identity propagation](https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html).

## Using the AWS CLI
<a name="access-grants-instance-idc-cli"></a>

To install the AWS CLI, see [Installing the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) in the *AWS Command Line Interface User Guide*. 

To use the following example command, replace the `{{user input placeholders}}` with your own information.

**Example – Associate an IAM Identity Center instance with an S3 Access Grants instance**  

```
aws s3control associate-access-grants-identity-center \
 --account-id {{111122223333}} \
 --identity-center-arn arn:aws:sso:::instance/ssoins-{{1234a567bb89012c}} \
 --profile {{access-grants-profile}} \
 --region {{eu-central-1}}
     
// No response body
```

**Example – Disassociate an IAM Identity Center instance from an S3 Access Grants instance**  

```
aws s3control dissociate-access-grants-identity-center \
 --account-id {{111122223333}} \
 --profile {{access-grants-profile}} \
 --region {{eu-central-1}}
     
// No response body
```

## Using the REST API
<a name="access-grants-instance-idc-rest-api"></a>

For information about the Amazon S3 REST API support for managing the association between an IAM Identity Center instance and an S3 Access Grants instance, see the following sections in the *Amazon Simple Storage Service API Reference*:
+  [AssociateAccessGrantsIdentityCenter](https://docs.aws.amazon.com/AmazonS3/latest/API/API_control_AssociateAccessGrantsIdentityCenter.html) 
+  [DissociateAccessGrantsIdentityCenter](https://docs.aws.amazon.com/AmazonS3/latest/API/API_control_DissociateAccessGrantsIdentityCenter.html) 