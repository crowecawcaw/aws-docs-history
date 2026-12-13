

# Configuring Aurora DSQL CDC streams using AWS CloudFormation

You can use the CloudFormation resource `AWS::DSQL::Stream` to create and manage change data capture (CDC) streams. For every property of the resource, how updates and replacement work, the stream quota, and multi-Region clusters, see [AWS::DSQL::Stream](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-dsql-stream.html) in the *CloudFormation Template Reference*.

## Example template
<a name="cdc-setup-cfn-template"></a>

The following template creates a Kinesis data stream, an IAM role that Aurora DSQL assumes to write to it, and a CDC stream on an existing cluster. The Kinesis data stream uses the settings recommended in [Getting started with CDC streams](cdc-setup.md). The role's trust policy and Kinesis permissions match the ones in [Configuring IAM](cdc-iam.md).

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Kinesis data stream, IAM role, and Aurora DSQL CDC stream
Parameters:
  ClusterId:
    Type: String
    Description: The ID of an existing Aurora DSQL cluster
Resources:
  ChangeStream:
    Type: AWS::Kinesis::Stream
    Properties:
      StreamModeDetails:
        StreamMode: ON_DEMAND
      MaxRecordSizeInKiB: 10240
  CdcRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"		 	 	 
        Statement:
          - Effect: Allow
            Principal:
              Service: dsql.amazonaws.com
            Action: sts:AssumeRole
            Condition:
              StringEquals:
                aws:SourceAccount: !Ref AWS::AccountId
              ArnLike:
                aws:SourceArn: !Sub arn:${AWS::Partition}:dsql:${AWS::Region}:${AWS::AccountId}:cluster/${ClusterId}/stream/*
      Policies:
        - PolicyName: kinesis-write
          PolicyDocument:
            Version: "2012-10-17"		 	 	 
            Statement:
              - Effect: Allow
                Action:
                  - kinesis:PutRecord
                  - kinesis:PutRecords
                Resource: !GetAtt ChangeStream.Arn
  CdcStream:
    Type: AWS::DSQL::Stream
    Properties:
      ClusterIdentifier: !Ref ClusterId
      TargetDefinition:
        Kinesis:
          StreamArn: !GetAtt ChangeStream.Arn
          RoleArn: !GetAtt CdcRole.Arn
      Ordering: UNORDERED
      Format: JSON
Outputs:
  StreamArn:
    Value: !Ref CdcStream
```

If the Kinesis data stream uses a customer managed AWS KMS key, the role also needs `kms:GenerateDataKey` on that key. For more information about the key permissions, see [Configuring IAM](cdc-iam.md).

## Deploying the template
<a name="cdc-setup-cfn-deploy"></a>

Save the template as `cdc-stream.yaml`, then create the stack. Because the template creates an IAM role, the command includes `CAPABILITY_IAM`. Replace `{{stack-name}}` with a name for the stack, `{{cluster-id}}` with the ID of your cluster, and `{{region}}` with the cluster's AWS Region.

```bash
aws cloudformation create-stack \
  --stack-name {{stack-name}} \
  --template-body file://cdc-stream.yaml \
  --parameters ParameterKey=ClusterId,ParameterValue={{cluster-id}} \
  --capabilities CAPABILITY_IAM \
  --region {{region}}
```

Wait for the stack to finish:

```bash
aws cloudformation wait stack-create-complete \
  --stack-name {{stack-name}} \
  --region {{region}}
```

The stream ARN is in the stack's `StreamArn` output. To confirm that records arrive, see [Step 4: Verify that records are flowing](cdc-setup.md#cdc-step4-verify). For information about the stream's status, including impaired streams, see [Monitoring streams](cdc-monitoring.md).