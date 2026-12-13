

# Execution IAM policy

With Amazon EMR Serverless, you can use an execution AWS Identity and Access Management (IAM) policy to restrict permissions for an individual job run without changing its job runtime role. Your job run can use only the permissions that both the runtime role and the execution IAM policy allow.

Use an inline policy to provide a policy document for a job run. Use managed policy ARNs to reference existing policies. You can also specify both in the same request. The following examples show each option.

## Prerequisites
<a name="jobs-cli-execution-getting-started"></a>

Before you run the examples, make sure you have the following:
+ The AWS Command Line Interface (AWS CLI) installed and configured with credentials that allow you to submit jobs and pass the job runtime role. For information about permissions, see [Grant permissions to use EMR Serverless](getting-started.md#gs-permissions).
+ An EMR Serverless application and a job runtime role with permissions for your workload. For information about creating a runtime role, see [Create a job runtime role](getting-started.md#gs-runtime-role).
+ A Bash or Zsh shell and the `jq` command-line JSON processor for the inline policy examples.

In each command, replace the following placeholders with your values:
+ `{{my-region}}`: The AWS Region that contains your application.
+ `{{my-application-id}}`: Your application ID.
+ `{{my-execution-role-arn}}`: Your job runtime role ARN.
+ `{{my-job-driver-options}}`: The job driver JSON for your workload. Enclose this JSON in single quotes.

For information about job driver options, see [Using Spark configurations when you run EMR Serverless jobs](jobs-spark.md) or [Using Hive configurations when you run EMR Serverless jobs](jobs-hive.md).

## Submitting jobs with an execution IAM policy
<a name="jobs-cli-execution-examples"></a>

Choose one of the following examples to submit a job with an inline policy, managed policies, or both.

**To submit jobs with an inline policy**

1. Save the following inline IAM policy as `policy.json` on your local machine. Replace the example resources with the resources that your job needs.

------
#### [ JSON ]

****  

   ```json
   {
     "Version":"2012-10-17",		 	 	 
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "s3:GetObject",
           "s3:ListBucket"
         ],
         "Resource": [
           "arn:aws:s3:::my-test-bucket",
           "arn:aws:s3:::my-test-bucket/*"
         ],
         "Sid": "AllowS3Getobject"
       }
     ]
   }
   ```

------

1. From the same directory, run the following commands to encode the inline policy as a JSON string and submit your job. The `&&` operator runs `start-job-run` only if `jq` succeeds:

   ```bash
   jq -e '{policy: tojson}' policy.json > execution-policy.json && \
   aws emr-serverless start-job-run --region {{my-region}} \
         --application-id {{my-application-id}} \
         --execution-role-arn {{my-execution-role-arn}} \
         --job-driver {{my-job-driver-options}} \
         --execution-iam-policy file://execution-policy.json
   ```

   If `jq` fails, check that `policy.json` exists in the current directory and contains a valid JSON policy. Correct the file and rerun both commands together.

The example managed policies grant broad access. Replace them with policies that grant only the permissions your job needs.

To submit a job with managed policies, specify their ARNs in the following AWS CLI command:

```
aws emr-serverless start-job-run --region {{my-region}} \
      --application-id {{my-application-id}} \
      --execution-role-arn {{my-execution-role-arn}} \
      --job-driver {{my-job-driver-options}} \
      --execution-iam-policy '{
          "policyArns": [
          "arn:aws:iam::aws:policy/AmazonS3FullAccess",
          "arn:aws:iam::aws:policy/CloudWatchLogsFullAccess"
          ]
    }'
```

**To submit jobs with both an inline policy and managed policies**

1. Save your inline policy in a local file named `policy.json`.

1. From the same directory, run the following commands to create `combined-execution-policy.json` and submit your job. Replace the example ARNs with managed policies that grant only the permissions your job needs. The `&&` operator submits the job only if `jq` succeeds:

   ```bash
   jq -e '{
         policy: tojson,
         policyArns: [
           "arn:aws:iam::aws:policy/AmazonS3FullAccess",
           "arn:aws:iam::aws:policy/CloudWatchLogsFullAccess"
         ]
       }' policy.json > combined-execution-policy.json && \
   aws emr-serverless start-job-run --region {{my-region}} \
         --application-id {{my-application-id}} \
         --execution-role-arn {{my-execution-role-arn}} \
         --job-driver {{my-job-driver-options}} \
         --execution-iam-policy file://combined-execution-policy.json
   ```

   If `jq` fails, correct the missing, empty, or malformed `policy.json` file and rerun both commands together.

After a successful submission, `start-job-run` returns a job run ID. Submission does not mean that the job has completed. For information about checking the job run, see [Running jobs from the AWS CLI](jobs-cli.md).

## Important Notes
<a name="jobs-cli-execution-important-notes"></a>
+ The `execution-role-policy`'s `policy` field can have a maximum length of 2048 chars.
+ Encode the inline policy as a JSON string in the `policy` field of `execution-iam-policy`.

  Use the `jq` commands in these examples to escape quotes and remove formatting newlines.
+ A list of up to 10 managed policy ARNs can be specified as a value to the `execution-iam-policy`'s `policyArns` field.
+ Managed policy ARNs must be a list of valid AWS or Customer managed policy ARN, when a Customer managed policy ARN is specified, the policy must belong to the same AWS account of the EMR-S JobRun.
+ When both inline IAM policy and managed policies are used, the plaintext that you use for the inline and managed policies combined can't exceed 2,048 characters.
+ The resulting permissions assumed by the JobRun is the intersection of the permissions in the Execution Role and the specified Execution IAM Policy.

## Policy Intersection
<a name="jobs-cli-execution-policy-intersection"></a>

The resulting permissions assumed by the job run is the intersection of the permissions in the Execution Role and the specified Execution IAM Policy. Which means any required permission will have to be specified in both places in order for JobRun to work. However, it's possible to specify an additional blanket allow statement in the inline policy for any permissions that you don't intend to update or overwrite.

Example

Given the following execution IAM role policy:

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:*"
      ],
      "Resource": [
        "*"
      ],
      "Sid": "AllowS3"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:DescribeLogGroups"
      ],
      "Resource": [
        "arn:aws:logs:us-west-2:123456789012:log-group::log-stream"
      ],
      "Sid": "AllowLOGSDescribeloggroups"
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:DescribeTable"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/MyCompany1table"
      ],
      "Sid": "AllowDYNAMODBDescribetable"
    }
  ]
}
```

------

And the following inline IAM policy:

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-test-bucket/tenant1",
        "arn:aws:s3:::my-test-bucket/tenant1/*"
      ],
      "Sid": "AllowS3Getobject"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:*",
        "dynamodb:*"
      ],
      "Resource": [
        "*"
      ],
      "Sid": "AllowLOGS"
    }
  ]
}
```

------

The resulting permissions assumed by the JobRun is::

------
#### [ JSON ]

****  

```json
{
  "Version":"2012-10-17",		 	 	 
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-test-bucket/tenant1",
        "arn:aws:s3:::my-test-bucket/tenant1/*"
      ],
      "Sid": "AllowS3Getobject"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:DescribeLogGroups"
      ],
      "Resource": [
        "arn:aws:logs:us-west-2:123456789012:log-group::log-stream"
      ],
      "Sid": "AllowLOGSDescribeloggroups"
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:DescribeTable"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/MyCompany1table"
      ],
      "Sid": "AllowDYNAMODBDescribetable"
    }
  ]
}
```

------