

# Account-level subscription filters

**Important**  
There is a risk of causing an infinite recursive loop with subscription filters that can lead to a large increase in ingestion billing if not addressed. To mitigate this risk, we recommend that you use selection criteria in your account-level subscription filters to exclude log groups that ingest log data from resources that are part of the subscription delivery workflow. For more information on this problem and determining which log groups to exclude, see [Log recursion prevention](Subscriptions-recursion-prevention.md).  
This risk also applies to OTLP endpoints. If a third-party pipeline that receives your logs writes logs back to CloudWatch Logs, exclude those log groups as well.

 You can set an account-level subscription policy that includes a subset of log groups in the account. The account subscription policy can work with Amazon Kinesis Data Streams, AWS Lambda, Amazon Data Firehose, or an HTTPS endpoint that accepts OpenTelemetry Protocol (OTLP) data. Logs sent to a service through an account-level subscription policy are compressed with the gzip format. AWS Lambda receives the data base64 encoded in the `awslogs.data` field. Amazon Kinesis Data Streams records contain the gzip bytes; the AWS CLI and AWS Lambda event sources display them base64 encoded. This section provides examples you can follow to create an account-level subscription for Amazon Kinesis Data Streams, Lambda, Firehose, and an OTLP endpoint. 

**Note**  
To view a list of all subscription filter policies in your account, use the `describe-account-policies` command with a value of `SUBSCRIPTION_FILTER_POLICY` for the `--policy-type` parameter. For more information, see [ describe-account-policies¶](https://docs.aws.amazon.com/cli/latest/reference/logs/describe-account-policies.html).

**Topics**
+ [Example 1: Subscription filters with Amazon Kinesis Data Streams](#DestinationKinesisExample-AccountLevel)
+ [Example 2: Subscription filters with AWS Lambda](#LambdaFunctionExample-AccountLevel)
+ [Example 3: Subscription filters with Amazon Data Firehose](#FirehoseExample-AccountLevel)
+ [Example 4: Subscription filters with an OTLP endpoint](#OTLPDestinationExample-AccountLevel)

## Example 1: Subscription filters with Amazon Kinesis Data Streams
<a name="DestinationKinesisExample-AccountLevel"></a>

Before you create a Amazon Kinesis Data Streams data stream to use with an account-level subscription policy, calculate the volume of log data that will be generated. Be sure to create a stream with enough shards to handle this volume. If a stream doesn't have enough shards, it is throttled. For more information about stream volume limits, see [ Quotas and Limits](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html) in the Amazon Kinesis Data Streams documentation.

**Warning**  
Because the log events of multiple log groups are forwarded to the destination, there is a risk of throttling. Throttled deliverables are retried for up to 24 hours. After 24 hours, the failed deliverables are dropped.   
To mitigate the risk of throttling, you can take the following steps:  
Monitor your Amazon Kinesis Data Streams stream with CloudWatch metrics. This helps you identify throttling and adjust your configuration accordingly. For example, the `DeliveryThrottling` metric tracks the number of log events for which CloudWatch Logs was throttled when forwarding data to the subscription destination. For more information, see [Monitoring with CloudWatch metrics](CloudWatch-Logs-Monitoring-CloudWatch-Metrics.md).
Use the on-demand capacity mode for your stream in Amazon Kinesis Data Streams. On-demand mode instantly accommodates your workloads as they ramp up or down. For more information, see [ On-demand mode](https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html#ondemandmode).
Restrict your CloudWatch Logs subscription filter pattern to match the capacity of your stream in Amazon Kinesis Data Streams. If you are sending too much data to the stream, you might need to reduce the filter size or adjust the filter criteria.

The following example uses an account-level subscription policy to forward all log events to a stream in Amazon Kinesis Data Streams. The filter pattern matches any log events with the text `Test` and forwards them to the stream in Amazon Kinesis Data Streams.

**To create an account-level subscription policy for Amazon Kinesis Data Streams**

1. Create a destination stream using the following command: 

   ```
   $ C:\>  aws kinesis create-stream —stream-name "TestStream" —shard-count 1
   ```

1. Wait a few minutes for the stream to become active. You can verify whether the stream is active by using the [describe-stream](https://docs.aws.amazon.com/cli/latest/reference/kinesis/describe-stream.html) command to check the **StreamDescription.StreamStatus** property. 

   ```
   aws kinesis describe-stream --stream-name "TestStream"
   ```

   The following is example output:

   ```json
   {
       "StreamDescription": {
           "StreamStatus": "ACTIVE",
           "StreamName": "TestStream",
           "StreamARN": "arn:aws:kinesis:{{region}}:123456789012:stream/TestStream",
           "Shards": [
               {
                   "ShardId": "shardId-000000000000",
                   "HashKeyRange": {
                       "EndingHashKey": "EXAMPLE8463463374607431768211455",
                       "StartingHashKey": "0"
                   },
                   "SequenceNumberRange": {
                       "StartingSequenceNumber":
                       "EXAMPLE688818456679503831981458784591352702181572610"
                   }
               }
           ]
       }
   }
   ```

1. Create the IAM role that will grant CloudWatch Logs permission to put data into your stream. First, you'll need to create a trust policy in a file (for example, `~/TrustPolicyForCWL-Kinesis.json`). Use a text editor to create this policy.

   This policy includes a `aws:SourceArn` global condition context key to help prevent the confused deputy security problem. For more information, see [Confused deputy prevention](Subscriptions-confused-deputy.md).

   ```
   {
     "Statement": {
       "Effect": "Allow",
       "Principal": { "Service": "logs.amazonaws.com" },
       "Action": "sts:AssumeRole",
       "Condition": { 
           "ArnLike": { "aws:SourceArn": "arn:aws:logs:{{region}}:123456789012:*" } 
        }
      }
   }
   ```

1. Use the **create-role** command to create the IAM role, specifying the trust policy file. Note the returned **Role.Arn** value, as you will also need it for a later step:

   ```
   aws iam create-role --role-name {{CWLtoKinesisRole}} --assume-role-policy-document file://~/{{TrustPolicyForCWL-Kinesis.json}}
   ```

   The following is an example of the output.

   ```
   {
       "Role": {
           "AssumeRolePolicyDocument": {
               "Statement": {
                   "Action": "sts:AssumeRole",
                   "Effect": "Allow",
                   "Principal": {
                       "Service": "logs.amazonaws.com"
                   },
                   "Condition": { 
                       "StringLike": { 
                           "aws:SourceArn": { "arn:aws:logs:{{region}}:{{123456789012}}:*" }
                       } 
                   }
               }
           },
           "RoleId": "EXAMPLE450GAB4HC5F431",
           "CreateDate": "2023-05-29T13:46:29.431Z",
           "RoleName": "CWLtoKinesisRole",
           "Path": "/",
           "Arn": "arn:aws:iam::{{123456789012}}:role/CWLtoKinesisRole"
       }
   }
   ```

1. Create a permissions policy to define what actions CloudWatch Logs can do on your account. First, you'll create a permissions policy in a file (for example, `~/PermissionsForCWL-Kinesis.json`). Use a text editor to create this policy. Don't use the IAM console to create it.

   ```
   {
     "Statement": [
       {
         "Effect": "Allow",
         "Action": "kinesis:PutRecord",
         "Resource": "arn:aws:kinesis:{{region}}:{{123456789012}}:stream/TestStream"
       }
     ]
   }
   ```

1. Associate the permissions policy with the role using the following [put-role-policy](https://docs.aws.amazon.com/cli/latest/reference/iam/put-role-policy.html) command:

   ```
   aws iam put-role-policy  --role-name {{CWLtoKinesisRole}}  --policy-name Permissions-Policy-For-CWL  --policy-document file://~/{{PermissionsForCWL-Kinesis.json}}
   ```

1. After the stream is in the **Active** state and you have created the IAM role, you can create the CloudWatch Logs subscription filter policy. The policy immediately starts the flow of real-time log data to your stream. In this example, all log events that contain the string `ERROR` are streamed, except those in the log groups named `LogGroupToExclude1` and `LogGroupToExclude2`.

   ```
   aws logs put-account-policy \
       --policy-name "ExamplePolicy" \
       --policy-type "SUBSCRIPTION_FILTER_POLICY" \
       --policy-document '{"RoleArn":"arn:aws:iam::{{123456789012}}:role/CWLtoKinesisRole", "DestinationArn":"arn:aws:kinesis:{{region}}:{{123456789012}}:stream/TestStream", "FilterPattern": "Test", "Distribution": "Random"}' \
       --selection-criteria 'LogGroupName NOT IN ["LogGroupToExclude1", "LogGroupToExclude2"]' \
       --scope "ALL"
   ```

1. After you set up the subscription filter, CloudWatch Logs forwards all the incoming log events that match the filter pattern and selection criteria to your stream. 

   The `selection-criteria` field is optional, but is important for excluding log groups that can cause an infinite log recursion from a subscription filter. For more information about this issue and determining which log groups to exclude, see [Log recursion prevention](Subscriptions-recursion-prevention.md). Currently, NOT IN is the only supported operator for `selection-criteria`. Selection criteria has a size limit of 25 KB (25,600 bytes).

   You can verify that the flow of log events by by using a Amazon Kinesis Data Streams shard iterator and using the Amazon Kinesis Data Streams `get-records` command to fetch some Amazon Kinesis Data Streams records::

   ```
   aws kinesis get-shard-iterator --stream-name TestStream --shard-id shardId-000000000000 --shard-iterator-type TRIM_HORIZON
   ```

   ```
   {
       "ShardIterator":
       "AAAAAAAAAAFGU/kLvNggvndHq2UIFOw5PZc6F01s3e3afsSscRM70JSbjIefg2ub07nk1y6CDxYR1UoGHJNP4m4NFUetzfL+wev+e2P4djJg4L9wmXKvQYoE+rMUiFq+p4Cn3IgvqOb5dRA0yybNdRcdzvnC35KQANoHzzahKdRGb9v4scv+3vaq+f+OIK8zM5My8ID+g6rMo7UKWeI4+IWiK2OSh0uP"
   }
   ```

   ```
   aws kinesis get-records --limit 10 --shard-iterator "AAAAAAAAAAFGU/kLvNggvndHq2UIFOw5PZc6F01s3e3afsSscRM70JSbjIefg2ub07nk1y6CDxYR1UoGHJNP4m4NFUetzfL+wev+e2P4djJg4L9wmXKvQYoE+rMUiFq+p4Cn3IgvqOb5dRA0yybNdRcdzvnC35KQANoHzzahKdRGb9v4scv+3vaq+f+OIK8zM5My8ID+g6rMo7UKWeI4+IWiK2OSh0uP"
   ```

   You might need to use this command a few times before Amazon Kinesis Data Streams starts to return data.

   You should expect to see a response with an array of records. The **Data** attribute in a Amazon Kinesis Data Streams record is base64 encoded and compressed with the gzip format. You can examine the raw data from the command line using the following Unix commands:

   ```
   echo -n "<Content of Data>" | base64 -d | zcat
   ```

   The base64 decoded and decompressed data is formatted as JSON with the following structure:

   ```
   { 
       "messageType": "DATA_MESSAGE",
       "owner": "123456789012",
       "logGroup": "Example1",
       "logStream": "logStream1",
       "subscriptionFilters": [ 
           "ExamplePolicy" 
       ],
       "logEvents": [ 
           { 
               "id": "31953106606966983378809025079804211143289615424298221568",
               "timestamp": 1432826855000,
               "message": "{\"eventVersion\":\"1.03\",\"userIdentity\":{\"type\":\"Root\"}"
           },
           { 
               "id": "31953106606966983378809025079804211143289615424298221569",
               "timestamp": 1432826855000,
               "message": "{\"eventVersion\":\"1.03\",\"userIdentity\":{\"type\":\"Root\"}" 
           }, 
           { 
               "id": "31953106606966983378809025079804211143289615424298221570",
               "timestamp": 1432826855000,
               "message": "{\"eventVersion\":\"1.03\",\"userIdentity\":{\"type\":\"Root\"}" 
           } 
       ],
       "policyLevel": "ACCOUNT_LEVEL_POLICY"
   }
   ```

   The key elements in the data structure are the following:  
**messageType**  
Data messages will use the "DATA\_MESSAGE" type. Sometimes CloudWatch Logs might emit Amazon Kinesis Data Streams records with a "CONTROL\_MESSAGE" type, mainly for checking if the destination is reachable.  
**owner**  
The AWS Account ID of the originating log data.  
**logGroup**  
The log group name of the originating log data.  
**logStream**  
The log stream name of the originating log data.  
**subscriptionFilters**  
The list of subscription filter names that matched with the originating log data.  
**logEvents**  
The actual log data, represented as an array of log event records. The "id" property is a unique identifier for every log event.  
**policyLevel**  
The level at which the policy was enforced. "ACCOUNT\_LEVEL\_POLICY" is the `policyLevel` for an account-level subscription filter policy.

## Example 2: Subscription filters with AWS Lambda
<a name="LambdaFunctionExample-AccountLevel"></a>

In this example, you'll create a CloudWatch Logs account-level subscription filter policy that sends log data to your AWS Lambda function.

**Warning**  
Before you create the Lambda function, calculate the volume of log data that will be generated. Be sure to create a function that can handle this volume. If the function can't handle the volume, the log stream will be throttled. Because the log events of either all log groups or a subset of the account's log groups are forwarded to the destination, there is a risk of throttling. For more information about Lambda limits, see [AWS Lambda Limits](https://docs.aws.amazon.com/lambda/latest/dg/limits.html). 

**To create an account-level subscription filter policy for Lambda**

1. Create the AWS Lambda function.

   Ensure that you have set up the Lambda execution role. For more information, see [Defining Lambda function permissions with an execution role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) in the *AWS Lambda Developer Guide*.

1. Open a text editor and create a file named `helloWorld.js` with the following contents:

   ```javascript
   var zlib = require('zlib');
   exports.handler = function(input, context) {
       var payload = Buffer.from(input.awslogs.data, 'base64');
       zlib.gunzip(payload, function(e, result) {
           if (e) { 
               context.fail(e);
           } else {
               result = JSON.parse(result.toString());
               console.log("Event Data:", JSON.stringify(result, null, 2));
               context.succeed();
           }
       });
   };
   ```

1. Zip the file helloWorld.js and save it with the name `helloWorld.zip`.

1. Use the following command, where the role is the Lambda execution role you set up in the first step:

   ```
   aws lambda create-function \
       --function-name helloworld \
       --zip-file fileb://file-path/helloWorld.zip \
       --role lambda-execution-role-arn \
       --handler helloWorld.handler \
       --runtime nodejs22.x
   ```

1. Grant CloudWatch Logs the permission to execute your function. Use the following command, replacing the placeholder account with your own account.

   ```
   aws lambda add-permission \
       --function-name "helloworld" \
       --statement-id "helloworld" \
       --principal "logs.amazonaws.com" \
       --action "lambda:InvokeFunction" \
       --source-arn "arn:aws:logs:{{region}}:{{123456789012}}:log-group:*" \
       --source-account "123456789012"
   ```

1. Create an account-level subscription filter policy using the following command, replacing the placeholder account with your own account. In this example, all log events that contain the string `ERROR` are streamed, except those in the log groups named `LogGroupToExclude1` and `LogGroupToExclude2`.

   ```
   aws logs put-account-policy \
       --policy-name "ExamplePolicyLambda" \
       --policy-type "SUBSCRIPTION_FILTER_POLICY" \
       --policy-document '{"DestinationArn":"arn:aws:lambda:{{region}}:{{123456789012}}:function:helloWorld", "FilterPattern": "Test", "Distribution": "Random"}' \
       --selection-criteria 'LogGroupName NOT IN ["LogGroupToExclude1", "LogGroupToExclude2"]' \
       --scope "ALL"
   ```

   After you set up the subscription filter, CloudWatch Logs forwards all the incoming log events that match the filter pattern and selection criteria to your stream. 

   The `selection-criteria` field is optional, but is important for excluding log groups that can cause an infinite log recursion from a subscription filter. For more information about this issue and determining which log groups to exclude, see [Log recursion prevention](Subscriptions-recursion-prevention.md). Currently, NOT IN is the only supported operator for `selection-criteria`. Selection criteria has a size limit of 25 KB (25,600 bytes).

1. (Optional) Test using a sample log event. At a command prompt, run the following command, which will put a simple log message into the subscribed stream.

   To see the output of your Lambda function, navigate to the Lambda function where you will see the output in /aws/lambda/helloworld:

   ```
   aws logs put-log-events --log-group-name Example1 --log-stream-name logStream1 --log-events "[{\"timestamp\":{{CURRENT TIMESTAMP MILLIS}} , \"message\": \"Simple Lambda Test\"}]"
   ```

   You should expect to see a response with an array of Lambda. The **Data** attribute in the Lambda record is base64 encoded and compressed with the gzip format. The actual payload that Lambda receives is in the following format `{ "awslogs": {"data": "BASE64ENCODED_GZIP_COMPRESSED_DATA"} }` You can examine the raw data from the command line using the following Unix commands:

   ```
   echo -n "<BASE64ENCODED_GZIP_COMPRESSED_DATA>" | base64 -d | zcat
   ```

   The base64 decoded and decompressed data is formatted as JSON with the following structure:

   ```json
   { 
       "messageType": "DATA_MESSAGE",
       "owner": "123456789012",
       "logGroup": "Example1",
       "logStream": "logStream1",
       "subscriptionFilters": [ 
           "ExamplePolicyLambda" 
       ],
       "logEvents": [ 
           { 
               "id": "31953106606966983378809025079804211143289615424298221568",
               "timestamp": 1432826855000,
               "message": "{\"eventVersion\":\"1.03\",\"userIdentity\":{\"type\":\"Root\"}"
           },
           { 
               "id": "31953106606966983378809025079804211143289615424298221569",
               "timestamp": 1432826855000,
               "message": "{\"eventVersion\":\"1.03\",\"userIdentity\":{\"type\":\"Root\"}" 
           }, 
           { 
               "id": "31953106606966983378809025079804211143289615424298221570",
               "timestamp": 1432826855000,
               "message": "{\"eventVersion\":\"1.03\",\"userIdentity\":{\"type\":\"Root\"}" 
           } 
       ],
       "policyLevel": "ACCOUNT_LEVEL_POLICY"
   }
   ```
**Note**  
The account-level subscription filter will not be applied to the destination Lambda function’s log group. This is to prevent an infinite log recursion that can lead to an increase in ingestion billing. For more information about this problem, see [Log recursion prevention](Subscriptions-recursion-prevention.md) .

   The key elements in the data structure are the following:  
**messageType**  
Data messages will use the "DATA\_MESSAGE" type. Sometimes CloudWatch Logs might emit Amazon Kinesis Data Streams records with a "CONTROL\_MESSAGE" type, mainly for checking if the destination is reachable.  
**owner**  
The AWS Account ID of the originating log data.  
**logGroup**  
The log group name of the originating log data.  
**logStream**  
The log stream name of the originating log data.  
**subscriptionFilters**  
The list of subscription filter names that matched with the originating log data.  
**logEvents**  
The actual log data, represented as an array of log event records. The "id" property is a unique identifier for every log event.  
**policyLevel**  
The level at which the policy was enforced. "ACCOUNT\_LEVEL\_POLICY" is the `policyLevel` for an account-level subscription filter policy.

## Example 3: Subscription filters with Amazon Data Firehose
<a name="FirehoseExample-AccountLevel"></a>

In this example, you'll create a CloudWatch Logs account-level subscription filter policy that sends incoming log events that match your defined filters to your Amazon Data Firehose delivery stream. Data sent from CloudWatch Logs to Amazon Data Firehose is already compressed with gzip level 6 compression, so you do not need to use compression within your Firehose delivery stream. You can then use the decompression feature in Firehose to automatically decompress the logs. For more information, see [ Writing to Kinesis Data Firehose Using CloudWatch Logs](https://docs.aws.amazon.com/firehose/latest/dev/writing-with-cloudwatch-logs.html).

**Warning**  
Before you create the Firehose stream, calculate the volume of log data that will be generated. Be sure to create a Firehose stream that can handle this volume. If the stream cannot handle the volume, the log stream will be throttled. For more information about Firehose stream volume limits, see [Amazon Data Firehose Data Limits](https://docs.aws.amazon.com/firehose/latest/dev/limits.html). 

**To create a subscription filter for Firehose**

1. Create an Amazon Simple Storage Service (Amazon S3) bucket. We recommend that you use a bucket that was created specifically for CloudWatch Logs. However, if you want to use an existing bucket, skip to step 2.

   Run the following command, replacing the placeholder Region with the Region you want to use:

   ```
   aws s3api create-bucket --bucket {{amzn-s3-demo-bucket2}} --create-bucket-configuration LocationConstraint={{region}}
   ```

   The following is example output:

   ```
   {
       "Location": "/{{amzn-s3-demo-bucket2}}"
   }
   ```

1. Create the IAM role that grants Amazon Data Firehose permission to put data into your Amazon S3 bucket.

   For more information, see [Controlling Access with Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/controlling-access.html) in the *Amazon Data Firehose Developer Guide*.

   First, use a text editor to create a trust policy in a file `~/TrustPolicyForFirehose.json` as follows:

   ```
   {
     "Statement": {
       "Effect": "Allow",
       "Principal": { "Service": "firehose.amazonaws.com" },
       "Action": "sts:AssumeRole"
       } 
   }
   ```

1. Use the **create-role** command to create the IAM role, specifying the trust policy file. Keep a note of the returned **Role.Arn** value, as you will need it in a later step:

   ```
   aws iam create-role \
    --role-name FirehosetoS3Role \
    --assume-role-policy-document file://~/TrustPolicyForFirehose.json
   
   {
       "Role": {
           "AssumeRolePolicyDocument": {
               "Statement": {
                   "Action": "sts:AssumeRole",
                   "Effect": "Allow",
                   "Principal": {
                       "Service": "firehose.amazonaws.com"
                   }
               }
           },
           "RoleId": "EXAMPLE50GAB4HC5F431",
           "CreateDate": "2023-05-29T13:46:29.431Z",
           "RoleName": "{{FirehosetoS3Role}}",
           "Path": "/",
           "Arn": "arn:aws:iam::{{123456789012}}:role/{{FirehosetoS3Role}}"
       }
   }
   ```

1. Create a permissions policy to define what actions Firehose can do on your account. First, use a text editor to create a permissions policy in a file `~/PermissionsForFirehose.json`:

   ```json
   {
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [ 
             "s3:AbortMultipartUpload", 
             "s3:GetBucketLocation", 
             "s3:GetObject", 
             "s3:ListBucket", 
             "s3:ListBucketMultipartUploads", 
             "s3:PutObject" ],
         "Resource": [ 
             "arn:aws:s3:::{{amzn-s3-demo-bucket2}}", 
             "arn:aws:s3:::{{amzn-s3-demo-bucket2}}/*" ]
       }
     ]
   }
   ```

1. Associate the permissions policy with the role using the following put-role-policy command:

   ```
   aws iam put-role-policy --role-name {{FirehosetoS3Role}} --policy-name {{Permissions-Policy-For-Firehose}} --policy-document {{file://~/PermissionsForFirehose}}.json
   ```

1. Create a destination Firehose delivery stream as follows, replacing the placeholder values for **RoleARN** and **BucketARN** with the role and bucket ARNs that you created:

   ```
   aws firehose create-delivery-stream \
      --delivery-stream-name 'my-delivery-stream' \
      --s3-destination-configuration \
     '{"RoleARN": "arn:aws:iam::{{123456789012}}:role/FirehosetoS3Role", "BucketARN": "{{arn:aws:s3:::amzn-s3-demo-bucket2}}"}'
   ```

   NFirehose automatically uses a prefix in YYYY/MM/DD/HH UTC time format for delivered Amazon S3 objects. You can specify an extra prefix to be added in front of the time format prefix. If the prefix ends with a forward slash (/), it appears as a folder in the Amazon S3 bucket.

1. Wait a few minutes for the stream becomes active. You can use the Firehose **describe-delivery-stream** command to check the **DeliveryStreamDescription.DeliveryStreamStatus** property. In addition, note the **DeliveryStreamDescription.DeliveryStreamARN** value, as you will need it in a later step:

   ```
   aws firehose describe-delivery-stream --delivery-stream-name "{{my-delivery-stream}}"
   {
       "DeliveryStreamDescription": {
           "HasMoreDestinations": false,
           "VersionId": "1",
           "CreateTimestamp": 1446075815.822,
           "DeliveryStreamARN": "arn:aws:firehose:{{us-east-1}}:{{123456789012}}:deliverystream/my-delivery-stream",
           "DeliveryStreamStatus": "ACTIVE",
           "DeliveryStreamName": "{{my-delivery-stream}}",
           "Destinations": [
               {
                   "DestinationId": "destinationId-000000000001",
                   "S3DestinationDescription": {
                       "CompressionFormat": "UNCOMPRESSED",
                       "EncryptionConfiguration": {
                           "NoEncryptionConfig": "NoEncryption"
                       },
                       "RoleARN": "delivery-stream-role",
                       "BucketARN": "arn:aws:s3:::{{amzn-s3-demo-bucket2}}",
                       "BufferingHints": {
                           "IntervalInSeconds": 300,
                           "SizeInMBs": 5
                       }
                   }
               }
           ]
       }
   }
   ```

1. Create the IAM role that grants CloudWatch Logs permission to put data into your Firehose delivery stream. First, use a text editor to create a trust policy in a file `~/TrustPolicyForCWL.json`:

   This policy includes a `aws:SourceArn` global condition context key to help prevent the confused deputy security problem. For more information, see [Confused deputy prevention](Subscriptions-confused-deputy.md).

   ```json
   {
     "Statement": {
       "Effect": "Allow",
       "Principal": { "Service": "logs.amazonaws.com" },
       "Action": "sts:AssumeRole",
       "Condition": { 
            "ArnLike": { 
                "aws:SourceArn": "arn:aws:logs:{{region}}:{{123456789012}}:*"
            } 
        }
     }
   }
   ```

1. Use the **create-role** command to create the IAM role, specifying the trust policy file. Make a note of the returned **Role.Arn** value, as you will need it in a later step:

   ```
   aws iam create-role \
   --role-name {{CWLtoKinesisFirehoseRole}} \
   --assume-role-policy-document {{file://~/TrustPolicyForCWL.json}}
   
   {
       "Role": {
           "AssumeRolePolicyDocument": {
               "Statement": {
                   "Action": "sts:AssumeRole",
                   "Effect": "Allow",
                   "Principal": {
                       "Service": "logs.amazonaws.com"
                   },
                   "Condition": { 
                        "StringLike": { 
                            "aws:SourceArn": "arn:aws:logs:{{region}}:{{123456789012}}:*"
                        } 
                    }
               }
           },
           "RoleId": "{{AAOIIAH450GAB4HC5F431}}",
           "CreateDate": "2015-05-29T13:46:29.431Z",
           "RoleName": "{{CWLtoKinesisFirehoseRole}}",
           "Path": "/",
           "Arn": "{{arn:aws:iam::123456789012:role/CWLtoKinesisFirehoseRole}}"
       }
   }
   ```

1. Create a permissions policy to define what actions CloudWatch Logs can do on your account. First, use a text editor to create a permissions policy file (for example, `~/PermissionsForCWL.json`):

   ```
   {
       "Statement":[
         {
           "Effect":"Allow",
           "Action":["firehose:PutRecord"],
           "Resource":[
               "arn:aws:firehose:{{region}}:{{account-id}}:deliverystream/{{delivery-stream-name}}"]
         }
       ]
   }
   ```

1. Associate the permissions policy with the role using the put-role-policy command:

   ```
   aws iam put-role-policy --role-name {{CWLtoKinesisFirehoseRole}} --policy-name {{Permissions-Policy-For-CWL}} --policy-document {{file://~/PermissionsForCWL.json}}
   ```

1. After the Amazon Data Firehose delivery stream is in the active state and you have created the IAM role, you can create the CloudWatch Logs account-level subscription filter policy. The policy immediately starts the flow of real-time log data from the chosen log group to your Amazon Data Firehose delivery stream:

   ```
   aws logs put-account-policy \
       --policy-name "ExamplePolicyFirehose" \
       --policy-type "SUBSCRIPTION_FILTER_POLICY" \
       --policy-document '{"RoleArn":"arn:aws:iam::{{123456789012}}:role/CWLtoKinesisFirehoseRole", "DestinationArn":"arn:aws:firehose:{{us-east-1}}:{{123456789012}}:deliverystream/delivery-stream-name", "FilterPattern": "Test", "Distribution": "Random"}' \
       --selection-criteria 'LogGroupName NOT IN ["LogGroupToExclude1", "LogGroupToExclude2"]' \
       --scope "ALL"
   ```

1. After you set up the subscription filter, CloudWatch Logs forwards the incoming log events that match the filter pattern to your Amazon Data Firehose delivery stream.

   The `selection-criteria` field is optional, but is important for excluding log groups that can cause an infinite log recursion from a subscription filter. For more information about this issue and determining which log groups to exclude, see [Log recursion prevention](Subscriptions-recursion-prevention.md). Currently, NOT IN is the only supported operator for `selection-criteria`. Selection criteria has a size limit of 25 KB (25,600 bytes).

   Your data will start appearing in your Amazon S3 based on the time buffer interval set on your Amazon Data Firehose delivery stream. Once enough time has passed, you can verify your data by checking your Amazon S3 Bucket.

   ```
   aws s3api list-objects --bucket '{{amzn-s3-demo-bucket2}}' --prefix '{{firehose/}}'
   {
       "Contents": [
           {
               "LastModified": "2023-10-29T00:01:25.000Z",
               "ETag": "\"a14589f8897f4089d3264d9e2d1f1610\"",
               "StorageClass": "STANDARD",
               "Key": "firehose/2015/10/29/00/my-delivery-stream-2015-10-29-00-01-21-a188030a-62d2-49e6-b7c2-b11f1a7ba250",
               "Owner": {
                   "DisplayName": "cloudwatch-logs",
                   "ID": "1ec9cf700ef6be062b19584e0b7d84ecc19237f87b5"
               },
               "Size": 593
           },
           {
               "LastModified": "2015-10-29T00:35:41.000Z",
               "ETag": "\"a7035b65872bb2161388ffb63dd1aec5\"",
               "StorageClass": "STANDARD",
               "Key": "firehose/2023/10/29/00/my-delivery-stream-2023-10-29-00-35-40-EXAMPLE-7e66-49bc-9fd4-fc9819cc8ed3",
               "Owner": {
                   "DisplayName": "cloudwatch-logs",
                   "ID": "EXAMPLE6be062b19584e0b7d84ecc19237f87b6"
               },
               "Size": 5752
           }
       ]
   }
   ```

   ```
   aws s3api get-object --bucket '{{amzn-s3-demo-bucket2}}' --key 'firehose/2023/10/29/00/my-delivery-stream-2023-10-29-00-01-21-a188030a-62d2-49e6-b7c2-b11f1a7ba250' testfile.gz
   
   {
       "AcceptRanges": "bytes",
       "ContentType": "application/octet-stream",
       "LastModified": "Thu, 29 Oct 2023 00:07:06 GMT",
       "ContentLength": 593,
       "Metadata": {}
   }
   ```

   The data in the Amazon S3 object is compressed with the gzip format. You can examine the raw data from the command line using the following Unix command:

   ```
   zcat testfile.gz
   ```

## Example 4: Subscription filters with an OTLP endpoint
<a name="OTLPDestinationExample-AccountLevel"></a>

In this example, you'll create an account-level subscription filter policy that sends log events from the log groups in your account directly to an HTTPS endpoint that accepts OpenTelemetry Protocol (OTLP) data. The examples use `https://otlp.example.com` as the endpoint. Replace it with the OTLP endpoint of your observability platform.

**Note**  
CloudWatch subscription filters send OpenTelemetry spans (log events with the `@data_format` value `AWS-OTEL-TRACE-V1`) to the specified Traces OTLP URL. To get OpenTelemetry spans into CloudWatch, send them to the Traces endpoint with the appropriate headers. For more information, see [Trace endpoint](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLPEndpoint.html#CloudWatch-TracesEndpoint) in the OTLP Endpoints page, under Collect and send telemetry. To send logs to the CloudWatch OTLP endpoint, see [Sending logs using the OTLP endpoint (OpenTelemetry Logs)](CWL_HTTP_Endpoints_OTLP.md). For the attributes that CloudWatch adds to exported records, see [OpenTelemetry attributes added to exported logs](Subscriptions-otlp-attributes.md).

**Important**  
An account-level policy can send data from many log groups to one endpoint. Make sure that your endpoint provider's rate limits and quotas can handle the combined volume.

**To create an account-level subscription filter for an OTLP endpoint**

1. Make sure that you have the following:
   + Log groups in the Standard log class.
   + A public HTTPS endpoint that accepts OTLP over HTTP, and the credential (for example, an API key) that the endpoint requires.
   + A customer managed key in AWS Key Management Service. You can't use the AWS managed key `aws/secretsmanager`, because its key policy can't grant access to CloudWatch Logs.

1. Store the credential in AWS Secrets Manager, encrypted with your customer managed key. The secret value is the credential exactly as the endpoint expects it, for example the raw API key. Note the `ARN` value in the output, as you will need it in a later step.

   ```
   aws secretsmanager create-secret \
       --name {{otlp-endpoint-api-key}} \
       --kms-key-id {{arn:aws:kms:region:123456789012:key/key-id}} \
       --secret-string '{{api-key-value}}'
   ```

1. Attach a resource policy to the secret that lets CloudWatch Logs read it. Create a file (for example, `~/SecretPolicyForCWL-OTLP.json`) with the following policy. The `aws:SourceAccount` and `aws:SourceArn` conditions help prevent the confused deputy problem. For more information, see [Confused deputy prevention](Subscriptions-confused-deputy.md).

   ```
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "Service": "logs.amazonaws.com" },
         "Action": "secretsmanager:GetSecretValue",
         "Resource": "*",
         "Condition": {
           "StringEquals": { "aws:SourceAccount": "{{123456789012}}" },
           "ArnLike": { "aws:SourceArn": "arn:aws:logs:{{region}}:{{123456789012}}:log-group:*" }
         }
       }
     ]
   }
   ```

   Then attach the policy to the secret:

   ```
   aws secretsmanager put-resource-policy \
       --secret-id {{otlp-endpoint-api-key}} \
       --resource-policy file://~/{{SecretPolicyForCWL-OTLP.json}}
   ```

1. Add the following statement to the key policy of your customer managed key, so that CloudWatch Logs can decrypt the secret through AWS Secrets Manager. For more information, see [Change a key policy](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying.html) in the *AWS Key Management Service Developer Guide*.

   ```
   {
     "Sid": "AllowCloudWatchLogsToDecryptOtlpSecret",
     "Effect": "Allow",
     "Principal": { "Service": "logs.amazonaws.com" },
     "Action": "kms:Decrypt",
     "Resource": "*",
     "Condition": {
       "StringEquals": {
         "kms:ViaService": "secretsmanager.{{region}}.amazonaws.com",
         "aws:SourceAccount": "{{123456789012}}"
       }
     }
   }
   ```

1. Make sure that the IAM principal that creates the subscription filter has the following permissions. CloudWatch Logs checks that the caller can read the secret, so that a user who can create subscription filters can't send a secret that they can't read to an endpoint.
   + Both `logs:PutAccountPolicy` and `logs:PutSubscriptionFilter`
   + `secretsmanager:GetSecretValue` on the secret
   + `kms:Decrypt` on the customer managed key

1. Create the account-level subscription filter policy. In the policy document, use `OtlpDestination` instead of `DestinationArn`, with the same fields as for a log group-level filter in PascalCase. Don't include `RoleArn`.

   ```
   aws logs put-account-policy \
       --policy-name "{{ExistingAccountPolicy}}" \
       --policy-type "SUBSCRIPTION_FILTER_POLICY" \
       --policy-document '{
           "OtlpDestination": {
               "Endpoint": "https://otlp.example.com",
               "Authentication": {
                   "ApiKey": {
                       "HeaderName": "{{x-api-key}}",
                       "SecretArn": "arn:aws:secretsmanager:{{region}}:{{123456789012}}:secret:{{otlp-endpoint-api-key-AbCdEf}}"
                   }
               }
           },
           "FilterPattern": ""
       }' \
       --selection-criteria 'LogGroupName NOT IN ["LogGroupToExclude1", "LogGroupToExclude2"]' \
       --scope "ALL"
   ```

   To send logs and traces to separate URLs, use `LogsEndpoint` and `TracesEndpoint` instead of `Endpoint`.

   Before it creates the policy, CloudWatch Logs validates the configuration, checks that both you and CloudWatch Logs can read the secret, and sends a test request to each endpoint. The policy is created only if all checks succeed.

   To route by signal, put the field selection criteria inside the policy document as a `FieldSelectionCriteria` field. The `--selection-criteria` option supports only `LogGroupName NOT IN`, so you can't use it to express signal criteria. For example, to send only traces, add `FieldSelectionCriteria` to the policy document:

   ```
   aws logs put-account-policy \
       --policy-name "{{ExistingAccountPolicy}}" \
       --policy-type "SUBSCRIPTION_FILTER_POLICY" \
       --policy-document '{
           "OtlpDestination": {
               "TracesEndpoint": "https://otlp.example.com/v1/traces",
               "Authentication": {
                   "ApiKey": {
                       "HeaderName": "{{x-api-key}}",
                       "SecretArn": "arn:aws:secretsmanager:{{region}}:{{123456789012}}:secret:{{otlp-endpoint-api-key-AbCdEf}}"
                   }
               }
           },
           "FieldSelectionCriteria": "@data_format = '\''AWS-OTEL-TRACE-V1'\''",
           "FilterPattern": ""
       }' \
       --scope "ALL"
   ```

1. After you set up the policy, CloudWatch Logs forwards the incoming log events that match the filter pattern to your OTLP endpoint.

   The `selection-criteria` field is optional, but is important for excluding log groups that can cause an infinite log recursion from a subscription filter. For more information about this issue and determining which log groups to exclude, see [Log recursion prevention](Subscriptions-recursion-prevention.md).

   To verify the policy, use `describe-account-policies` with `--policy-type SUBSCRIPTION_FILTER_POLICY`. The policy document is returned as stored, with secret ARNs only.

To rotate the credential, update the secret value in AWS Secrets Manager. CloudWatch Logs picks up the new value without any change to the policy. To change the endpoint, headers, or secret, run `put-account-policy` again with the same policy name.

Before it creates the policy, CloudWatch Logs validates the endpoint URL, verifies that both you and CloudWatch Logs can read the secret, and sends a test request to each endpoint. If a check fails, the request is rejected with one of the following errors.


**OTLP account-level policy validation errors**  

| Condition | Exception | Message | 
| --- | --- | --- | 
| The destination references no secret. | `InvalidParameterException` | `The HTTP endpoint destination must reference a Secrets Manager secret` | 
| The `secretArn` is in another account or Region, or isn't a secret. | `InvalidParameterException` | `secretArn must be a Secrets Manager secret in the caller's account and Region` | 
| The secret doesn't exist. | `InvalidParameterException` | `Secret does not exist` | 
| The secret can't be used (for example, it's scheduled for deletion). | `InvalidParameterException` | `Secret cannot be used` | 
| The caller doesn't have `secretsmanager:GetSecretValue` on the secret. | `AccessDeniedException` | `User: {{principal}} is not authorized to perform: secretsmanager:GetSecretValue on resource: {{secret-arn}}` | 
| The caller doesn't have `kms:Decrypt` on the key. | `AccessDeniedException` | `User: {{principal}} is not authorized to perform: kms:Decrypt for secret: {{secret-arn}}` | 
| AWS Secrets Manager throttled the request. | `ThrottlingException` | `Rate exceeded while verifying access to secret` | 
| The endpoint host doesn't resolve, or the URL isn't a valid public HTTPS URL. | `InvalidParameterException` | `otlpDestination.endpoint is not a valid public HTTPS URL` | 
| The test request fails: the endpoint rejects the credential, returns a non-2xx response, or is unreachable; or the secret's resource policy doesn't allow `logs.amazonaws.com`. | `InvalidParameterException` | `Could not deliver test message to HTTP endpoint` | 
| Any other verification failure. | `ServiceUnavailableException` | `Unable to verify access to secret. Please retry.` | 

In addition, if the field selection criteria admit a signal that has no endpoint, CloudWatch Logs returns `InvalidParameterException`. Add the missing endpoint or change the criteria.