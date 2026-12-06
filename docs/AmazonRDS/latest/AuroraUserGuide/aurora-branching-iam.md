

# Controlling access to database branches with IAM

You can use AWS Identity and Access Management (IAM) to control who can create, view, and delete database branches, and to control which branches a developer or AI agent can connect to. A common approach is to give each developer or agent access only to the branches they own. In this approach, each branch is tagged with a `branch-owner` tag whose value is the identity that created the branch, and the policy allows branch management and connection only when that tag matches the calling identity.

The following example IAM identity policy grants permission to create, view, and delete branches, to tag branches, and to connect to branches by using IAM database authentication. It uses a `branch-owner` tag set to the principal's unique identifier (`${aws:userid}`) so that each principal can manage and connect to only the branches they own.

```json
{
 "Version": "2012-10-17",
 "Statement": [
  {
   "Effect": "Allow",
   "Action": ["rds:CreateBranch", "rds:DeleteBranch", "rds:DescribeBranches"],
   "Resource": "arn:aws:rds:*:{{123456789012}}:cluster:*"
  },
  {
   "Effect": "Allow",
   "Action": "rds:CreateBranch",
   "Resource": "arn:aws:rds:*:{{123456789012}}:branch:*",
   "Condition": {
    "StringEquals": {
     "aws:RequestTag/branch-owner": "${aws:userid}",
     "aws:ResourceTag/branch-owner": "${aws:userid}"
    }
   }
  },
  {
   "Effect": "Allow",
   "Action": "rds:DescribeBranches",
   "Resource": "arn:aws:rds:*:{{123456789012}}:branch:*"
  },
  {
   "Effect": "Allow",
   "Action": ["rds:DeleteBranch", "rds:AddTagsToResource", "rds:RemoveTagsFromResource", "rds:ListTagsForResource"],
   "Resource": "arn:aws:rds:*:{{123456789012}}:branch:*",
   "Condition": { "StringEquals": { "aws:ResourceTag/branch-owner": "${aws:userid}" } }
  },
  {
   "Effect": "Allow",
   "Action": "rds:AddTagsToResource",
   "Resource": "arn:aws:rds:*:{{123456789012}}:branch:*",
   "Condition": { "StringEquals": { "aws:RequestTag/branch-owner": "${aws:userid}" } }
  },
  {
   "Effect": "Deny",
   "Action": "rds:AddTagsToResource",
   "Resource": "arn:aws:rds:*:{{123456789012}}:branch:*",
   "Condition": {
    "ForAnyValue:StringEquals": { "aws:TagKeys": "branch-owner" },
    "StringNotEquals": { "aws:RequestTag/branch-owner": "${aws:userid}" }
   }
  },
  {
   "Effect": "Deny",
   "Action": "rds:AddTagsToResource",
   "Resource": "arn:aws:rds:*:{{123456789012}}:branch:*",
   "Condition": {
    "ForAnyValue:StringEquals": { "aws:TagKeys": "branch-owner" },
    "StringNotEquals": { "aws:ResourceTag/branch-owner": "${aws:userid}" },
    "Null": { "aws:ResourceTag/branch-owner": "false" }
   }
  },
  {
   "Effect": "Deny",
   "Action": "rds:RemoveTagsFromResource",
   "Resource": "arn:aws:rds:*:{{123456789012}}:branch:*",
   "Condition": { "ForAnyValue:StringEquals": { "aws:TagKeys": "branch-owner" } }
  },
  {
   "Effect": "Allow",
   "Action": "rds-db:connect",
   "Resource": "arn:aws:rds-db:*:{{123456789012}}:dbuser:br-*/*",
   "Condition": { "StringEquals": { "aws:ResourceTag/branch-owner": "${aws:userid}" } }
  }
 ]
}
```

The policy includes the following permissions:

1. Allows creating, deleting, and describing branches on any cluster in the account.

1. Allows creating a branch only when the request tags the new branch with a `branch-owner` tag set to the calling identity. When the branch is created from an existing branch, the source branch must also be owned by the calling identity.

1. Allows describing branches. No tag condition is applied, because the describe operation lists branches that don't carry an owner tag at the cluster level.

1. Allows deleting, tagging, untagging, and listing tags only on branches that the calling identity owns (branches whose `branch-owner` tag matches the identity).

1. Allows adding the `branch-owner` tag when a branch is created.

1. Denies setting the `branch-owner` tag to any value other than the calling identity.

1. Denies claiming a branch that already has a different identity's `branch-owner` tag.

1. Denies removing the `branch-owner` tag.

1. Allows IAM database authentication (`rds-db:connect`) only to branch database users (user names that begin with `br-`) on branches that the calling identity owns.