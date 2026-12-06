

# Fine-grained access control with simplified trusted identity propagation

With simplified trusted identity propagation, Lake Formation authorizes the caller through a trusted session tag, which is the same mechanism that fine-grained access control uses without trusted identity propagation. Lake Formation evaluates a union of grants at the user, group, and IAM role level, and permits access when any of them matches. For an overview of simplified trusted identity propagation, see [Simplified trusted identity propagation](emr-tip-simplified.md).

**Important**  
Before you opt your IAM Identity Center instance in to simplified trusted identity propagation, recreate any Amazon EMR cluster that uses Lake Formation fine-grained access control with trusted identity propagation on release 8.2 or higher, and set up the trusted session tag. Workloads on earlier releases lose access to Lake Formation data as soon as the instance is opted in.

To set up fine-grained access control with simplified trusted identity propagation on Amazon EMR on EC2, complete the following steps:

1. Set the authorized session tag value in the Lake Formation console. Set `AuthorizedSessionTagValue` to `Amazon EMR`, the same as in [Step 3: Set up Lake Formation-based column, row, or cell-level permissions with Amazon EMR runtime roles](emr-lf-enable.md#emr-lf-fgac-perms). Lake Formation matches this value exactly, including case.

1. Register Amazon EMR as an authorized caller in the Lake Formation console.

1. Allow `sts:TagSession` in the cluster's instance profile role.

1. Add `sts:TagSession` to the trust policy of each execution role. The following trust policy allows the instance profile role to assume the execution role and tag the session. In the role ARN, replace the account ID placeholder with your own account ID.

   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Effect": "Allow",
               "Principal": {
                   "AWS": "arn:aws:iam::{{<AWS-account-id>}}:role/EMR_EC2_DefaultRole"
               },
               "Action": "sts:AssumeRole"
           },
           {
               "Effect": "Allow",
               "Principal": {
                   "AWS": "arn:aws:iam::{{<AWS-account-id>}}:role/EMR_EC2_DefaultRole"
               },
               "Action": "sts:TagSession",
               "Condition": {
                   "StringEquals": {
                       "aws:RequestTag/LakeFormationAuthorizedCaller": "Amazon EMR"
                   }
               }
           }
       ]
   }
   ```