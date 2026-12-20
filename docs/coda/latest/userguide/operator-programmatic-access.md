

# Get programmatic access to a customer account

In AWS IAM Cross Organization Delegation and Access (IAM CODA), you access a customer account by getting temporary credentials for the AWS Identity and Access Management (IAM) role of a capability grant. First you get a grant context from IAM CODA, and then you use it to assume the role with AWS Security Token Service (AWS STS). For more information, see [How access works](concepts-access-works.md).

The credentials are valid for up to 1 hour, or less if the delegation's end date is sooner.

Before you start, complete the prerequisites and make sure that the conditions for access are met. For more information, see [Prerequisites for operators](operator-prerequisites.md) and [Conditions for access](concepts-access-works.md#concepts-access-works-conditions).

If the session context mapping doesn't resolve for your principal, the request for a grant context fails with `ValidationException`. If another condition isn't met, the request fails with `AccessDeniedException`. For what to check, see [Getting a grant context fails](operator-troubleshooting.md#operator-troubleshooting-grant-context).

**Note**  
A capability grant with the status `ACTIVE` doesn't guarantee that the role is unchanged. If the customer deleted the role, or changed its trust policy so that it no longer allows you, the request to assume the role fails even though you got a grant context. If the customer changed the role's policies, the permissions of your session differ from those of the capability. IAM CODA doesn't detect or correct these changes. For what to check and when to contact the customer, see [Assuming the role fails, or the session's permissions differ from the capability](operator-troubleshooting.md#operator-troubleshooting-assume-role).

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Operations**.

1. Under **Access groups**, expand the access group that the capability grant is associated with. If you don't see the access group, choose **Show more**.

1. Under **Capability grants**, find the capability grant. In the **Actions** column, choose **Copy credentials**. The console copies commands that set the temporary credentials as environment variables.

1. Paste the commands into a Unix shell. You can then use the credentials with the AWS Command Line Interface (AWS CLI).

------
#### [ AWS CLI ]

1. Get a grant context for the capability grant. The grant context expires shortly after IAM CODA returns it. Before you run this command, create the `provided-contexts.json` file that the next step shows, so that you only need to add the `ContextAssertion` value to it. To find the Amazon Resource Names (ARNs) of the access group and the capability grant, see [List access groups](provider-access-groups.md#provider-access-groups-list).

   ```bash
   aws coda-access issue-grant-context \
       --access-group-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}} \
       --capability-grant-arn {{arn:aws:coda::111122223333:capability-grant/examplecapabilitygrant1}}
   ```

   The output contains a `GrantContext` with the following values:
   + `RoleArn` – The IAM role to assume.
   + `ProvidedContext` – The `ProviderArn` and `ContextAssertion` to pass to AWS STS.
   + `ExpiresAt` – The time by which you must use the grant context.
   + `RequestId` – The request ID of this call. The AWS CloudTrail event for the call has the same request ID. For how to use it, see [Matching a role session to its grant context request](logging-using-cloudtrail.md#logging-using-cloudtrail-correlate).

   The `ContextAssertion` value is sensitive. Don't log it or share it.

1. Assume the role. Run this command before the `ExpiresAt` time, as the same principal that ran the previous command. For `--role-session-name`, enter a name that identifies your session. The customer can see this name.

   ```bash
   aws sts assume-role \
       --role-arn {{role-arn}} \
       --role-session-name {{session-name}} \
       --provided-contexts file://provided-contexts.json
   ```

   The `provided-contexts.json` file contains the `ProviderArn` and `ContextAssertion` values from the grant context. Don't change the values.

   ```json
   [
       {
           "ProviderArn": "arn:aws:iam::aws:contextProvider/CODA",
           "ContextAssertion": "{{context-assertion}}"
       }
   ]
   ```

The output contains temporary credentials for the role in the customer account. To use them with the AWS CLI or an AWS SDK, set the `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN` environment variables to the `Credentials.AccessKeyId`, `Credentials.SecretAccessKey`, and `Credentials.SessionToken` values.

------