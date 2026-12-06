

# IAM: Create templates in a member account under an organization-level provider

**Preview release**  
Agent and workload identity is in preview release for AWS Identity and Access Management (IAM) and is subject to change.

This example policy lets a platform team in a member account create and manage templates under its organization's provider, only under a path prefix that starts with the account ID. The provider's resource policy must also allow the account and prefix. The default resource policy that the IAM console writes allows each member account to use its own account ID as the prefix. This policy doesn't allow creating providers, which are managed in the account that owns the organization-level provider. For an account-level provider, use the first example on this page.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CreateTemplatesUnderOwnAccountPrefix",
      "Effect": "Allow",
      "Action": [
        "iam:CreateWorkloadIdentityTemplate",
        "iam:AssociateWorkloadIdentityTemplate"
      ],
      "Resource": "*",
      "Condition": {
        "StringLike": {
          "iam:WorkloadIdentityPathPrefix": ["${aws:PrincipalAccount}", "${aws:PrincipalAccount}/*"]
        }
      }
    },
    {
      "Sid": "ManageOwnTemplates",
      "Effect": "Allow",
      "Action": [
        "iam:GetWorkloadIdentityTemplate",
        "iam:DeleteWorkloadIdentityTemplate",
        "iam:PutWorkloadIdentityTemplateAttestationPolicy",
        "iam:GetWorkloadIdentityTemplateAttestationPolicy",
        "iam:DeleteWorkloadIdentityTemplateAttestationPolicy"
      ],
      "Resource": "arn:aws:iam::${aws:PrincipalAccount}:workload-identity-template/*"
    },
    {
      "Sid": "ReadProvidersAndUnlinkTemplates",
      "Effect": "Allow",
      "Action": [
        "iam:GetWorkloadIdentityProvider",
        "iam:ListWorkloadIdentityProviders",
        "iam:ListWorkloadIdentityTemplates",
        "iam:DisassociateWorkloadIdentityTemplate"
      ],
      "Resource": "*"
    }
  ]
}
```