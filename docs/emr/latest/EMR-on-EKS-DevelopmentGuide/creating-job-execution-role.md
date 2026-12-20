

# Create a job execution role

To run workloads on Amazon EMR on EKS, you need to create an IAM role. We refer to this role as the *job execution role* in this documentation. For more information about how to create IAM roles, see [Creating IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create.html) in the IAM user Guide.

You must also create an IAM policy that specifies the permissions for the job execution role and then attach the IAM policy to the job execution role.

**To create a job execution role with the AWS CLI**

1. Create a trust policy file in your current directory, and then create the job execution role.

   ```bash
   cat <<'EOF' > emr-trust-policy.json
   {
     "Version": "2012-10-17",		 	 	 
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": {
           "Service": "elasticmapreduce.amazonaws.com"
         },
         "Action": "sts:AssumeRole"
       }
     ]
   }
   EOF
   
   aws iam create-role \
       --role-name EMRContainers-JobExecutionRole \
       --assume-role-policy-document file://emr-trust-policy.json
   ```

1. Create a permissions policy file in your current directory, and attach it to the role as an inline policy. Replace {{amzn-s3-demo-bucket}} with the name of the bucket that your jobs access.

   The policy allows the role to list the specified Amazon S3 bucket and read and write objects in it. For CloudWatch Logs, it allows the role to create log streams, write log events, and describe log groups and log streams.

   ```bash
   cat <<'EOF' > EMRContainers-JobExecutionRole.json
   {
     "Version": "2012-10-17",		 	 	 
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "s3:ListBucket"
         ],
         "Resource": "arn:aws:s3:::{{amzn-s3-demo-bucket}}"
       },
       {
         "Effect": "Allow",
         "Action": [
           "s3:GetObject",
           "s3:PutObject"
         ],
         "Resource": "arn:aws:s3:::{{amzn-s3-demo-bucket}}/*"
       },
       {
         "Effect": "Allow",
         "Action": [
           "logs:PutLogEvents",
           "logs:CreateLogStream",
           "logs:DescribeLogGroups",
           "logs:DescribeLogStreams"
         ],
         "Resource": [
           "arn:aws:logs:*:*:*"
         ]
       }
     ]
   }
   EOF
   
   aws iam put-role-policy \
       --role-name EMRContainers-JobExecutionRole \
       --policy-name EMR-Containers-Job-Execution \
       --policy-document file://EMRContainers-JobExecutionRole.json
   ```
**Note**  
Scope Amazon S3 access to the buckets and objects that your jobs require.

Before you run jobs, complete the next step to [Update the trust policy of the job execution role](setting-up-trust-policy.md). This step establishes the trust relationship between the job execution role and the EMR managed service account.

For more information, see [Using job execution roles with Amazon EMR on EKS](iam-execution-role.md), [Configure a job run to use Amazon S3 logs](emr-eks-jobs-s3.md), and [Configure a job run to use Amazon CloudWatch Logs](emr-eks-jobs-cloudwatch.md).