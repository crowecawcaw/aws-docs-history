

# Log group-level subscription filters

 You can use a subscription filter with Amazon Kinesis Data Streams, AWS Lambda, Amazon Data Firehose, Amazon OpenSearch Service, or an HTTPS endpoint that accepts OpenTelemetry Protocol (OTLP) data. Logs sent to a service through a subscription filter are compressed with the gzip format. AWS Lambda receives the data base64 encoded in the `awslogs.data` field. Amazon Kinesis Data Streams records contain the gzip bytes; the AWS CLI and AWS Lambda event sources display them base64 encoded. If you are using centralized logs with your AWS Organizations, you can choose to emit the `@aws.account`, `@aws.region`, and `@source.log` system fields to identify which data comes from which accounts, Regions, and source log groups in your organization. System fields can't be emitted to OTLP endpoints. This section provides examples you can follow to create a CloudWatch Logs subscription filter that sends log data to Firehose, Lambda, Amazon Kinesis Data Streams, OpenSearch Service, and an OTLP endpoint. 

**Note**  
 If you want to search your log data, see [Filter and pattern syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntax.html). 

**Topics**
+ [Example 1: Subscription filters with Amazon Kinesis Data Streams](#DestinationKinesisExample)
+ [Example 2: Subscription filters with AWS Lambda](#LambdaFunctionExample)
+ [Example 3: Subscription filters with Amazon Data Firehose](#FirehoseExample)
+ [Example 4: Subscription filters with Amazon OpenSearch Service](#OpenSearchExample)
+ [Example 5: Subscription filters with an OTLP endpoint](#OTLPDestinationExample)

## Example 1: Subscription filters with Amazon Kinesis Data Streams
<a name="DestinationKinesisExample"></a>

The following example associates a subscription filter with a log group containing AWS CloudTrail events. The subscription filter delivers every logged activity made by "Root" AWS credentials to a stream in Amazon Kinesis Data Streams called "RootAccess." For more information about how to send AWS CloudTrail events to CloudWatch Logs, see [Sending CloudTrail Events to CloudWatch Logs](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cw_send_ct_events.html) in the *AWS CloudTrail User Guide*.

**Note**  
Before you create the stream, calculate the volume of log data that will be generated. Be sure to create a stream with enough shards to handle this volume. If the stream does not have enough shards, the log stream will be throttled. For more information about stream volume limits, see [Quotas and Limits](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html).   
Throttled deliverables are retried for up to 24 hours. After 24 hours, the failed deliverables are dropped.  
To mitigate the risk of throttling, you can take the following steps:  
Specify `random` for `distribution` when you create the subscription filter with [ PutSubscriptionFilter](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutSubscriptionFilter.html#CWL-PutSubscriptionFilter-request-distribution) or [ put-subscription-filter](https://awscli.amazonaws.com/v2/documentation/api/2.4.18/reference/logs/put-subscription-filter.html). By default, the stream filter distribution is by log stream and this can cause throttling.
Monitor your stream using CloudWatch metrics. This helps you identify any throttling and adjust your configuration accordingly. For example, the `DeliveryThrottling` metric can be used to track the number of log events for which CloudWatch Logs was throttled when forwarding data to the subscription destination. For more information about monitoring, see [Monitoring with CloudWatch metrics](CloudWatch-Logs-Monitoring-CloudWatch-Metrics.md).
Use the on-demand capacity mode for your stream in Amazon Kinesis Data Streams. On-demand mode instantly accommodates your workloads as they ramp up or down. More information about on-demand capacity mode, see [ On-demand mode](https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html#ondemandmode).
Restrict your CloudWatch subscription filter pattern to match the capacity of your stream in Amazon Kinesis Data Streams. If you are sending too much data to the stream, you might need to reduce the filter size or adjust the filter criteria.

**To create a subscription filter for Amazon Kinesis Data Streams**

1. Create a destination stream using the following command: 

   ```
   $ C:\>  aws kinesis create-stream --stream-name "RootAccess" --shard-count 1
   ```

1. Wait until the stream becomes Active (this might take a minute or two). You can use the following Amazon Kinesis Data Streams [describe-stream](https://docs.aws.amazon.com/cli/latest/reference/kinesis/describe-stream.html) command to check the **StreamDescription.StreamStatus** property. In addition, note the **StreamDescription.StreamARN** value, as you will need it in a later step:

   ```
   aws kinesis describe-stream --stream-name "RootAccess"
   ```

   The following is example output:

   ```
   {
       "StreamDescription": {
           "StreamStatus": "ACTIVE",
           "StreamName": "RootAccess",
           "StreamARN": "arn:aws:kinesis:us-east-1:123456789012:stream/RootAccess",
           "Shards": [
               {
                   "ShardId": "shardId-000000000000",
                   "HashKeyRange": {
                       "EndingHashKey": "340282366920938463463374607431768211455",
                       "StartingHashKey": "0"
                   },
                   "SequenceNumberRange": {
                       "StartingSequenceNumber":
                       "49551135218688818456679503831981458784591352702181572610"
                   }
               }
           ]
       }
   }
   ```

1. Create the IAM role that will grant CloudWatch Logs permission to put data into your stream. First, you'll need to create a trust policy in a file (for example, `~/TrustPolicyForCWL-Kinesis.json`). Use a text editor to create this policy. Do not use the IAM console to create it.

   This policy includes a `aws:SourceArn` global condition context key to help prevent the confused deputy security problem. For more information, see [Confused deputy prevention](Subscriptions-confused-deputy.md).

   ```
   {
     "Statement": {
       "Effect": "Allow",
       "Principal": { "Service": "logs.amazonaws.com" },
       "Action": "sts:AssumeRole",
       "Condition": { 
           "ArnLike": { "aws:SourceArn": "arn:aws:logs:{{region}}:{{123456789012}}:*" } 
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
           "RoleId": "AAOIIAH450GAB4HC5F431",
           "CreateDate": "2015-05-29T13:46:29.431Z",
           "RoleName": "CWLtoKinesisRole",
           "Path": "/",
           "Arn": "arn:aws:iam::{{123456789012}}:role/CWLtoKinesisRole"
       }
   }
   ```

1. Create a permissions policy to define what actions CloudWatch Logs can do on your account. First, you'll create a permissions policy in a file (for example, `~/PermissionsForCWL-Kinesis.json`). Use a text editor to create this policy. Do not use the IAM console to create it.

   ```
   {
     "Statement": [
       {
         "Effect": "Allow",
         "Action": "kinesis:PutRecord",
         "Resource": "arn:aws:kinesis:{{region}}:{{123456789012}}:stream/RootAccess"
       }
     ]
   }
   ```

1. Associate the permissions policy with the role using the following [put-role-policy](https://docs.aws.amazon.com/cli/latest/reference/iam/put-role-policy.html) command:

   ```
   aws iam put-role-policy  --role-name {{CWLtoKinesisRole}}  --policy-name Permissions-Policy-For-CWL  --policy-document file://~/{{PermissionsForCWL-Kinesis.json}}
   ```

1. After the stream is in **Active** state and you have created the IAM role, you can create the CloudWatch Logs subscription filter. The subscription filter immediately starts the flow of real-time log data from the chosen log group to your stream:

   ```
   aws logs put-subscription-filter \
       --log-group-name "CloudTrail/logs" \
       --filter-name "RootAccess" \
       --filter-pattern "{$.userIdentity.type = Root}" \
       --destination-arn "arn:aws:kinesis:{{region}}:123456789012:stream/RootAccess" \
       --role-arn "arn:aws:iam::{{123456789012}}:role/{{CWLtoKinesisRole}}"
   ```

1. After you set up the subscription filter, CloudWatch Logs forwards all the incoming log events that match the filter pattern to your stream. You can verify that this is happening by grabbing a Amazon Kinesis Data Streams shard iterator and using the Amazon Kinesis Data Streams get-records command to fetch some Amazon Kinesis Data Streams records:

   ```
   aws kinesis get-shard-iterator --stream-name RootAccess --shard-id shardId-000000000000 --shard-iterator-type TRIM_HORIZON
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

   Note that you might need to make this call a few times before Amazon Kinesis Data Streams starts to return data.

   You should expect to see a response with an array of records. The **Data** attribute in a Amazon Kinesis Data Streams record is base64 encoded and compressed with the gzip format. You can examine the raw data from the command line using the following Unix commands:

   ```
   echo -n "<Content of Data>" | base64 -d | zcat
   ```

   The base64 decoded and decompressed data is formatted as JSON with the following structure:

   ```
   {
       "owner": "111111111111",
       "logGroup": "CloudTrail/logs",
       "logStream": "111111111111_CloudTrail/logs_us-east-1",
       "subscriptionFilters": [
           "Destination"
       ],
       "messageType": "DATA_MESSAGE",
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
       ]
   }
   ```

   The key elements in the above data structure are the following:  
**owner**  
The AWS Account ID of the originating log data.  
**logGroup**  
The log group name of the originating log data.  
**logStream**  
The log stream name of the originating log data.  
**subscriptionFilters**  
The list of subscription filter names that matched with the originating log data.  
**messageType**  
Data messages will use the "DATA\_MESSAGE" type. Sometimes CloudWatch Logs may emit Amazon Kinesis Data Streams records with a "CONTROL\_MESSAGE" type, mainly for checking if the destination is reachable.  
**logEvents**  
The actual log data, represented as an array of log event records. The "id" property is a unique identifier for every log event.

## Example 2: Subscription filters with AWS Lambda
<a name="LambdaFunctionExample"></a>

In this example, you'll create a CloudWatch Logs subscription filter that sends log data to your AWS Lambda function.

**Note**  
Before you create the Lambda function, calculate the volume of log data that will be generated. Be sure to create a function that can handle this volume of log data. If the function can't handle the volume of log data, the log stream will be throttled. For more information about Lambda limits, see [AWS Lambda Limits](https://docs.aws.amazon.com/lambda/latest/dg/limits.html). 

**To create a subscription filter for Lambda**

1. Create the AWS Lambda function.

   Ensure that you have set up the Lambda execution role. For more information, see [Defining Lambda function permissions with an execution role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) in the *AWS Lambda Developer Guide*.

1. Open a text editor and create a file named `helloWorld.js` with the following contents:

   ```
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
       --zip-file fileb://{{file-path}}/helloWorld.zip \
       --role {{lambda-execution-role-arn}} \
       --handler helloWorld.handler \
       --runtime nodejs22.x
   ```

1. Grant CloudWatch Logs the permission to execute your function. Use the following command, replacing the placeholder account with your own account and the placeholder log group with the log group to process:

   ```
   aws lambda add-permission \
       --function-name "{{helloworld}}" \
       --statement-id "{{helloworld}}" \
       --principal "logs.amazonaws.com" \
       --action "lambda:InvokeFunction" \
       --source-arn "arn:aws:logs:{{region}}:{{123456789123}}:log-group:{{TestLambda}}:*" \
       --source-account "{{123456789012}}"
   ```

1. Create a subscription filter using the following command, replacing the placeholder account with your own account and the placeholder log group with the log group to process:

   ```
   aws logs put-subscription-filter \
       --log-group-name {{myLogGroup}} \
       --filter-name demo \
       --filter-pattern "" \
       --destination-arn arn:aws:lambda:{{region}}:{{123456789123}}:function:helloworld
   ```

1. (Optional) Test using a sample log event. At a command prompt, run the following command, which will put a simple log message into the subscribed stream.

   To see the output of your Lambda function, navigate to the Lambda function where you will see the output in /aws/lambda/helloworld:

   ```
   aws logs put-log-events --log-group-name {{myLogGroup}} --log-stream-name {{stream1}} --log-events "[{\"timestamp\":{{<CURRENT TIMESTAMP MILLIS>}} , \"message\": \"{{Simple Lambda Test}}\"}]"
   ```

   You should expect to see a response with an array of Lambda. The **Data** attribute in the Lambda record is base64 encoded and compressed with the gzip format. The actual payload that Lambda receives is in the following format `{ "awslogs": {"data": "BASE64ENCODED_GZIP_COMPRESSED_DATA"} }` You can examine the raw data from the command line using the following Unix commands:

   ```
   echo -n "<BASE64ENCODED_GZIP_COMPRESSED_DATA>" | base64 -d | zcat
   ```

   The base64 decoded and decompressed data is formatted as JSON with the following structure:

   ```
   {
       "owner": "123456789012",
       "logGroup": "CloudTrail",
       "logStream": "123456789012_CloudTrail_us-east-1",
       "subscriptionFilters": [
           "Destination"
       ],
       "messageType": "DATA_MESSAGE",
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
       ]
   }
   ```

   The key elements in the above data structure are the following:  
**owner**  
The AWS Account ID of the originating log data.  
**logGroup**  
The log group name of the originating log data.  
**logStream**  
The log stream name of the originating log data.  
**subscriptionFilters**  
The list of subscription filter names that matched with the originating log data.  
**messageType**  
Data messages will use the "DATA\_MESSAGE" type. Sometimes CloudWatch Logs may emit Lambda records with a "CONTROL\_MESSAGE" type, mainly for checking if the destination is reachable.  
**logEvents**  
The actual log data, represented as an array of log event records. The "id" property is a unique identifier for every log event.

## Example 3: Subscription filters with Amazon Data Firehose
<a name="FirehoseExample"></a>

In this example, you'll create a CloudWatch Logs subscription that sends any incoming log events that match your defined filters to your Amazon Data Firehose delivery stream. Data sent from CloudWatch Logs to Amazon Data Firehose is already compressed with gzip level 6 compression, so you do not need to use compression within your Firehose delivery stream. You can then use the decompression feature in Firehose to automatically decompress the logs. For more information, see [ Send CloudWatch Logs to Firehose](https://docs.aws.amazon.com/firehose/latest/dev/writing-with-cloudwatch-logs.html).

**Note**  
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

1. Use the **create-role** command to create the IAM role, specifying the trust policy file. Note of the returned **Role.Arn** value, as you will need it in a later step:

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
           "RoleId": "AAOIIAH450GAB4HC5F431",
           "CreateDate": "2015-05-29T13:46:29.431Z",
           "RoleName": "{{FirehosetoS3Role}}",
           "Path": "/",
           "Arn": "arn:aws:iam::{{123456789012}}:role/{{FirehosetoS3Role}}"
       }
   }
   ```

1. Create a permissions policy to define what actions Firehose can do on your account. First, use a text editor to create a permissions policy in a file `~/PermissionsForFirehose.json`:

   ```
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

   Note that Firehose automatically uses a prefix in YYYY/MM/DD/HH UTC time format for delivered Amazon S3 objects. You can specify an extra prefix to be added in front of the time format prefix. If the prefix ends with a forward slash (/), it appears as a folder in the Amazon S3 bucket.

1. Wait until the stream becomes active (this might take a few minutes). You can use the Firehose **describe-delivery-stream** command to check the **DeliveryStreamDescription.DeliveryStreamStatus** property. In addition, note the **DeliveryStreamDescription.DeliveryStreamARN** value, as you will need it in a later step:

   ```
   aws firehose describe-delivery-stream --delivery-stream-name "{{my-delivery-stream}}"
   {
       "DeliveryStreamDescription": {
           "HasMoreDestinations": false,
           "VersionId": "1",
           "CreateTimestamp": 1446075815.822,
           "DeliveryStreamARN": "arn:aws:firehose:{{us-east-1:123456789012}}:deliverystream/my-delivery-stream",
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

   ```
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

1. Use the **create-role** command to create the IAM role, specifying the trust policy file. Note of the returned **Role.Arn** value, as you will need it in a later step:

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

1. After the Amazon Data Firehose delivery stream is in active state and you have created the IAM role, you can create the CloudWatch Logs subscription filter. The subscription filter immediately starts the flow of real-time log data from the chosen log group to your Amazon Data Firehose delivery stream:

   ```
   aws logs put-subscription-filter \
       --log-group-name "CloudTrail" \
       --filter-name "Destination" \
       --filter-pattern "{$.userIdentity.type = Root}" \
       --destination-arn "{{arn:aws:firehose:{{region}}:{{123456789012}}:deliverystream/my-delivery-stream}}" \
       --role-arn "{{arn:aws:iam::{{123456789012}}:role/CWLtoKinesisFirehoseRole}}"
   ```

1. After you set up the subscription filter, CloudWatch Logs will forward all the incoming log events that match the filter pattern to your Amazon Data Firehose delivery stream. Your data will start appearing in your Amazon S3 based on the time buffer interval set on your Amazon Data Firehose delivery stream. Once enough time has passed, you can verify your data by checking your Amazon S3 Bucket.

   ```
   aws s3api list-objects --bucket '{{amzn-s3-demo-bucket2}}' --prefix '{{firehose/}}'
   {
       "Contents": [
           {
               "LastModified": "2015-10-29T00:01:25.000Z",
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
               "Key": "firehose/2015/10/29/00/my-delivery-stream-2015-10-29-00-35-40-7cc92023-7e66-49bc-9fd4-fc9819cc8ed3",
               "Owner": {
                   "DisplayName": "cloudwatch-logs",
                   "ID": "1ec9cf700ef6be062b19584e0b7d84ecc19237f87b6"
               },
               "Size": 5752
           }
       ]
   }
   ```

   ```
   aws s3api get-object --bucket '{{amzn-s3-demo-bucket2}}' --key 'firehose/2015/10/29/00/my-delivery-stream-2015-10-29-00-01-21-a188030a-62d2-49e6-b7c2-b11f1a7ba250' testfile.gz
   
   {
       "AcceptRanges": "bytes",
       "ContentType": "application/octet-stream",
       "LastModified": "Thu, 29 Oct 2015 00:07:06 GMT",
       "ContentLength": 593,
       "Metadata": {}
   }
   ```

   The data in the Amazon S3 object is compressed with the gzip format. You can examine the raw data from the command line using the following Unix command:

   ```
   zcat testfile.gz
   ```

## Example 4: Subscription filters with Amazon OpenSearch Service
<a name="OpenSearchExample"></a>

In this example, you'll create a CloudWatch Logs subscription that sends incoming log events that match your defined filters to your OpenSearch Service domain.

**To create a subscription filter for OpenSearch Service**

1. Create an OpenSearch Service domain. For more information, see [ Creating OpenSearch Service domains](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/createupdatedomains.html#createdomains)

1. Open the CloudWatch console at [https://console.aws.amazon.com/cloudwatch/](https://console.aws.amazon.com/cloudwatch/).

1.  In the navigation pane, choose **Log groups**. 

1. Select the name of the log group.

1. Choose **Actions**, **Subscription filters**, **Create Amazon OpenSearch Service subscription filter**.

1. Choose whether you want to stream to a cluster in this account or another account.
   + If you chose **This account**, select the domain that you created in step 1.
   + If you chose **Another account**, enter ARN and endpoint of that domain.

1.  If you chose another account, provide the domain ARN and endpoint.

1. For Amazon OpenSearch Service cluster choose the name of the cluster where the log group data will be delivered

1. Choose a log format.

1. For **Subscription filter pattern**, enter the terms or pattern to find in your log events. This ensures that you send only the data that you're interested in to your OpenSearch Service cluster. For more information, see [Filter pattern syntax for metric filters](FilterAndPatternSyntaxForMetricFilters.md).

1. (Optional) For **Select log data to test**, select a log stream and then choose **Test pattern** to verify that your search filter is returning the results you expect.

1. Choose **Start streaming**.

## Example 5: Subscription filters with an OTLP endpoint
<a name="OTLPDestinationExample"></a>

In this example, you'll create a subscription filter that sends log events from a log group directly to an HTTPS endpoint that accepts OpenTelemetry Protocol (OTLP) data. The examples use `https://otlp.example.com` as the endpoint. Replace it with the OTLP endpoint of your observability platform.

**Note**  
CloudWatch subscription filters send OpenTelemetry spans (log events with the `@data_format` value `AWS-OTEL-TRACE-V1`) to the specified Traces OTLP URL. To get OpenTelemetry spans into CloudWatch, send them to the Traces endpoint with the appropriate headers. For more information, see [Trace endpoint](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLPEndpoint.html#CloudWatch-TracesEndpoint) in the OTLP Endpoints page, under Collect and send telemetry. To send logs to the CloudWatch OTLP endpoint, see [Sending logs using the OTLP endpoint (OpenTelemetry Logs)](CWL_HTTP_Endpoints_OTLP.md). For the attributes that CloudWatch adds to exported records, see [OpenTelemetry attributes added to exported logs](Subscriptions-otlp-attributes.md).

**To create a subscription filter for an OTLP endpoint**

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
   + `logs:PutSubscriptionFilter` (or `logs:PutAccountPolicy` for account-level filters)
   + `secretsmanager:GetSecretValue` on the secret
   + `kms:Decrypt` on the customer managed key

1. Create the subscription filter. The following example sends all signals to a base endpoint. CloudWatch Logs sends logs to `https://otlp.example.com/v1/logs` and traces to `https://otlp.example.com/v1/traces`.

   ```
   aws logs put-subscription-filter \
       --log-group-name "{{my-log-group}}" \
       --filter-name "{{otlp-export}}" \
       --filter-pattern "" \
       --otlp-destination '{
           "endpoint": "https://otlp.example.com",
           "authentication": {
               "apiKey": {
                   "headerName": "{{x-api-key}}",
                   "secretArn": "arn:aws:secretsmanager:{{region}}:{{123456789012}}:secret:{{otlp-endpoint-api-key-AbCdEf}}"
               }
           }
       }'
   ```

   The following example sends logs and traces to separate URLs, which CloudWatch Logs uses exactly as given. You can also send both signals to a single base `endpoint` instead, as shown in the previous example.

   ```
   aws logs put-subscription-filter \
       --log-group-name "{{my-log-group}}" \
       --filter-name "{{otlp-export}}" \
       --filter-pattern "" \
       --otlp-destination '{
           "logsEndpoint": "https://otlp.example.com/otlp/v1/logs",
           "tracesEndpoint": "https://otlp.example.com/otlp/v1/traces",
           "authentication": {
               "bearerToken": {
                   "secretArn": "arn:aws:secretsmanager:{{region}}:{{123456789012}}:secret:{{otlp-endpoint-token-AbCdEf}}"
               }
           }
       }'
   ```

   Before it creates the filter, CloudWatch Logs validates the configuration, checks that both you and CloudWatch Logs can read the secret, and sends a test request to each endpoint. The filter is created only if all checks succeed.

1. (Optional) To send only some signals, add field selection criteria that test `@data_format`. If you specify only a `logsEndpoint` or only a `tracesEndpoint`, field selection criteria are required and must exclude the signal that has no endpoint. Otherwise, the request is rejected.

   The following example sends logs, but not spans, to a logs endpoint:

   ```
   aws logs put-subscription-filter \
       --log-group-name "{{my-log-group}}" \
       --filter-name "{{otlp-logs-only}}" \
       --filter-pattern "" \
       --field-selection-criteria '@data_format != "AWS-OTEL-TRACE-V1"' \
       --otlp-destination '{
           "logsEndpoint": "https://otlp.example.com/v1/logs",
           "authentication": {
               "apiKey": {
                   "headerName": "{{x-api-key}}",
                   "secretArn": "arn:aws:secretsmanager:{{region}}:{{123456789012}}:secret:{{otlp-endpoint-api-key-AbCdEf}}"
               }
           }
       }'
   ```

   To send only spans to a `tracesEndpoint`, use `@data_format = "AWS-OTEL-TRACE-V1"`.

   If you don't add field selection criteria, CloudWatch Logs sends both signals. Each signal that the criteria admit must have an endpoint, or the request is rejected. The `@data_format` field is supported only with an OTLP destination.

1. Verify the subscription filter. The response includes the `otlpDestination` configuration and no `destinationArn`. Secret values are never returned, only the secret ARN.

   ```
   aws logs describe-subscription-filters --log-group-name "{{my-log-group}}"
   ```

   The following is example output:

   ```
   {
       "subscriptionFilters": [
           {
               "filterName": "otlp-export",
               "logGroupName": "my-log-group",
               "filterPattern": "",
               "otlpDestination": {
                   "endpoint": "https://otlp.example.com",
                   "maxPayloadSizeInBytes": 1048576,
                   "authentication": {
                       "apiKey": {
                           "headerName": "x-api-key",
                           "secretArn": "arn:aws:secretsmanager:{{region}}:{{123456789012}}:secret:otlp-endpoint-api-key-AbCdEf"
                       }
                   }
               },
               "creationTime": 1764547200000
           }
       ]
   }
   ```

To rotate the credential, update the secret value in AWS Secrets Manager. CloudWatch Logs picks up the new value without any change to the subscription filter. To change the endpoint, headers, or secret, run `put-subscription-filter` again with the same filter name. The filter is replaced as a whole.

Before it creates the filter, CloudWatch Logs validates the endpoint URL, verifies that both you and CloudWatch Logs can read the secret, and sends a test request to each endpoint. If a check fails, the request is rejected with one of the following errors.


**OTLP subscription filter validation errors**  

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