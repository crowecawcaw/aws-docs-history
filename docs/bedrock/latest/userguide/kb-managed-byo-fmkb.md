

# Amazon Quick integration with managed knowledge bases

You can connect a managed Amazon Bedrock knowledge base to Amazon Quick as a knowledge source. Amazon Quick uses the provided IAM actions on your knowledge base to pull data from your index. You can connect up to 2 managed knowledge bases per Amazon Quick instance. Access control list (ACL)-enabled connectors are supported — Amazon Quick automatically passes the user's identity for document-level access control.

## Prerequisites
<a name="kb-managed-byo-fmkb-requirements"></a>
+ Administrator-level permissions in Amazon Quick to manage AWS resource integrations.
+ A managed Amazon Bedrock knowledge base.
+ The knowledge base and Amazon Quick instance must be in the same AWS Region.
+ For cross-account access: the ability to attach a resource policy to the knowledge base, or coordination with the knowledge base owner to attach the policy.

## Connect a managed knowledge base to Amazon Quick
<a name="kb-managed-byo-fmkb-setup"></a>

To connect your managed knowledge base to Amazon Quick, complete the following steps.

**To connect a managed knowledge base to Amazon Quick**

1. **Create the managed knowledge base.** In the knowledge base owner account, create a managed knowledge base. See [Create a managed knowledge base](kb-managed-create.md).

   Note the knowledge base ARN. The ARN format is:

   ```
   arn:aws:bedrock:{{REGION}}:{{ACCOUNT_ID}}:knowledge-base/{{KB_ID}}
   ```

   You can find the ARN in the Amazon Bedrock console on the knowledge base details page, or by calling the `GetKnowledgeBase` API.

1. **(Optional) Grant Quick cross-account access.** Skip this step if the knowledge base and your Amazon Quick instance are in the same AWS account. Same-account setups do not need a resource policy.

   In the knowledge base owner account, attach a resource policy to the knowledge base granting your Amazon Quick service role `bedrock:Retrieve` and `bedrock:GetDocumentContent`:

   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Effect": "Allow",
               "Principal": {
                   "AWS": "arn:aws:iam::{{QUICK_ACCOUNT_ID}}:role/{{quick-service-role}}"
               },
               "Action": [
                   "bedrock:Retrieve",
                   "bedrock:GetDocumentContent"
               ],
               "Resource": "arn:aws:bedrock:{{REGION}}:{{KB_OWNER_ACCOUNT_ID}}:knowledge-base/{{KB_ID}}"
           }
       ]
   }
   ```

   To grant access to multiple Quick instances, list each role ARN in `Principal.AWS` as an array.

   For more information about managing resource policies, see [Resource policies for managed knowledge bases](kb-managed-cross-account.md).

1. **Connect the knowledge base in Amazon Quick.**
   + Add the knowledge base ARN under **Admin** > **AWS Resources**. Amazon Quick automatically creates and attaches the `AWSQuickSightBedrockAccess` managed IAM policy to the Quick service role, scoped to the entered ARN.
   + Create a knowledge base under **Integrations**, selecting **Bedrock knowledge base** as the data source type.

   After connection completes, add the knowledge base to spaces. Amazon Quick automatically queries the knowledge base during chat.

## Identity settings for connected knowledge bases
<a name="kb-managed-byo-fmkb-identity"></a>

On every retrieval request, Amazon Quick sends the signed-in user's identity to Amazon Bedrock in two ways:
+ As an identity-enhanced session. Amazon Quick propagates the user's IAM Identity Center identity by using trusted identity propagation. AWS issues this identity, so it can't be substituted.
+ As the user's email address in the `userContext` of the request.

The `userContextModeForRetrieval` setting of the knowledge base decides which of the two the knowledge base uses:
+ `API_INPUT_ONLY` (default): the knowledge base ignores the propagated identity and uses the `userContext` in the request.
+ `IDENTITY_ENHANCED_SESSION_ELSE_API_INPUT`: the knowledge base uses the propagated identity when the request has one. Otherwise, it uses the `userContext` in the request.
+ `IDENTITY_ENHANCED_SESSION`: the knowledge base uses only the propagated identity and ignores the `userContext`.

Because Amazon Quick always sends both, you don't change anything in Amazon Quick to switch a connected knowledge base to one of the identity-enhanced modes. You change the mode on the knowledge base.

**Important**  
An administrator must turn on the *simplified experience for trusted identity propagation* setting in IAM Identity Center for Amazon Quick to propagate the identity. If the setting is off and the knowledge base uses `IDENTITY_ENHANCED_SESSION` mode, Amazon Quick users see results only from data sources without ACLs.

The identity source of an Amazon Quick session is the IAM Identity Center identity store that contains the user. If that identity store is in a different AWS account from the knowledge base, add its ARN to the knowledge base's `trustedIdentitySources`. For the modes, trusted identity sources, and setup steps, see [Use IAM Identity Center identities for ACL-aware retrieval](kb-managed-identity-idc.md).

## Related documentation
<a name="kb-managed-byo-fmkb-more-info"></a>

For detailed setup instructions, permissions configuration, monitoring, and troubleshooting, see [Bring Your Own Bedrock Managed Knowledge Base](https://docs.aws.amazon.com/quick/latest/userguide/quick-byo-bedrock-kb.html) in the *Amazon Quick User Guide*.