

# Encrypt QUIC connection IDs for your Network Load Balancer target groups

Every QUIC connection ID that your targets generate contains a server ID that identifies the target that the connection is routed to. By default, your targets send the server ID in plaintext. With QUIC connection ID encryption, your targets encrypt the server ID and the nonce with a key that Elastic Load Balancing manages, and the load balancer decrypts the connection ID before it routes the packet. Encrypting the server ID helps ensure that only your load balancer can determine which target a connection belongs to.

Elastic Load Balancing stores the encryption keys in a secret that it manages for you in AWS Secrets Manager. The secret is created in your own AWS account, and your targets read their keys from it. For more information about secrets that AWS services manage, see [AWS Secrets Manager secrets managed by other AWS services](https://docs.aws.amazon.com/secretsmanager/latest/userguide/service-linked-secrets.html) in the *AWS Secrets Manager User Guide*. When Elastic Load Balancing stores the secret in Secrets Manager, your AWS account incurs charges, including charges for the `GetSecretValue` calls your targets make. For information about pricing, see [AWS Secrets Manager pricing](https://aws.amazon.com/secrets-manager/pricing/) on the AWS website.

## Requirements and considerations
<a name="quic-cid-encryption-limitations"></a>
+ The target group protocol must be QUIC or TCP\_QUIC, and the target group IP address type must be IPv4.
+ You can enable QUIC connection ID encryption only when you create a target group. To stop using QUIC connection ID encryption, delete the target group.
+ Elastic Load Balancing creates a separate secret in your own AWS account for each target group that uses QUIC connection ID encryption, and supplying your own secret is not supported.
+ Elastic Load Balancing encrypts the secret with the AWS managed AWS KMS key `aws/secretsmanager`, and you can't specify a different AWS KMS key when the secret is created. For more information, see [Secret restrictions](#quic-cid-encryption-secret).
+ Don't register a target in more than one target group that uses QUIC connection ID encryption.
+ QUIC connection ID encryption is available in all AWS commercial Regions, the AWS GovCloud (US) Regions, and the China Regions.

## Configure QUIC connection ID encryption
<a name="quic-cid-encryption-configure"></a>

To use QUIC connection ID encryption, perform the following:

1. Create a QUIC or TCP\_QUIC target group with QUIC connection ID encryption enabled. Elastic Load Balancing creates the secret and returns its ARN. For more information, see [Enable QUIC connection ID encryption](#quic-cid-encryption-enable).

1. Grant your targets permission to read the secret. For more information, see [Permissions](#quic-cid-encryption-permissions).

1. Update your targets to read the encryption key from the secret, and to encrypt the connection IDs that they generate. For more information, see [Connection ID format](#quic-cid-encryption-format) and [Retrieve encryption keys](#quic-cid-encryption-target-keys).

1. Register your targets with the target group, and create a listener that routes traffic to the target group.

1. Handle key rotation. Elastic Load Balancing rotates the key every 7 days, and we recommend that your targets start using each new key when it becomes current. For more information, see [Key rotation](#quic-cid-encryption-rotation).

## Connection ID format
<a name="quic-cid-encryption-format"></a>

The following table describes the fields of the connection ID that your targets encode.


| Field | Length (in bytes) | Description | 
| --- | --- | --- | 
| First octet | 1 | The first 3 bits contain the key slot number, which your targets set to the `slotIndex` value from the secret. | 
| Server ID | 8 | The server ID that you registered for the target. | 
| Nonce | 8 | A value that your targets vary so that every connection ID they generate is unique. | 

The following diagram shows the same fields laid out by bit position, where the key slot number (CR) occupies the first 3 bits of the first octet.

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| CR  |         |                                               |
+-+-+-+-+-+-+-+-+                                               +
|                           Server ID                           |
+               +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|               |                                               |
+-+-+-+-+-+-+-+-+                                               +
|                             Nonce                             |
+               +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|               |
+-+-+-+-+-+-+-+-+
```

Your targets must encrypt bytes 1 through 16 with AES-128-ECB, using the 16-byte key from the secret, and must leave byte 0 unencrypted. The load balancer decrypts a connection ID that specifies a key slot from 1 through 6, treats a connection ID with a key slot of 0 as plaintext, and routes a connection ID with a key slot of 7 by flow hash without reading the server ID.

For the connection ID length and server ID requirements that apply to every QUIC target group, see [Register targets](target-group-register-targets.md#register-targets).

## Enable QUIC connection ID encryption
<a name="quic-cid-encryption-enable"></a>

You enable QUIC connection ID encryption when you create a target group, using the procedure in [Create a target group for your Network Load Balancer](create-target-group.md).

When you create the target group, Elastic Load Balancing creates a secret in your AWS account that holds the encryption key, and enables automatic rotation on the secret every 7 days. Rotation begins whether or not the target group is behind a listener. You can change the rotation schedule in AWS Secrets Manager. For more information, see [Key rotation](#quic-cid-encryption-rotation).

`CreateTargetGroup` returns the ARN of the secret, and `DescribeTargetGroups` returns it as well, so you can configure your targets before you create a listener. Your targets must be able to read the secret before you route traffic to the target group. For more information, see [Permissions](#quic-cid-encryption-permissions).

------
#### [ Console ]

**To create a target group with QUIC connection ID encryption (console)**

1. Open the Amazon EC2 console at [https://console.aws.amazon.com/ec2/](https://console.aws.amazon.com/ec2/).

1. In the navigation pane, choose **Target Groups**.

1. Choose **Create target group**.

1. For **Choose a target type**, select **IP addresses**.

1. For **Protocol**, choose **QUIC** or **TCP\_QUIC**.

1. For the **QUIC connection ID encryption** pane, which appears only after you choose a QUIC protocol, choose **On**.

1. Complete the rest of the target group creation steps, and then choose **Create target group**.

After the target group exists, its details page shows **QUIC connection ID encryption**, **QUIC connection ID encryption secret ARN**, and **QUIC connection ID encryption secret status**. The secret ARN links to the secret in the Secrets Manager console.

------
#### [ AWS CLI ]

**To create a target group with QUIC connection ID encryption (AWS CLI)**  
Use the [create-target-group](https://docs.aws.amazon.com/cli/latest/reference/elbv2/create-target-group.html) command with the `--quic-cid-encryption-enabled` option. The following AWS CLI command creates a target group with the QUIC protocol and QUIC connection ID encryption enabled.

```
aws elbv2 create-target-group \
    --name {{my-quic-target-group}} \
    --protocol QUIC \
    --port 443 \
    --target-type ip \
    --vpc-id {{vpc-1234567890abcdef0}} \
    --quic-cid-encryption-enabled
```

In the preceding command, replace the following values with your own.
+ {{my-quic-target-group}} — the name of your target group.
+ {{vpc-1234567890abcdef0}} — the ID of your VPC.

The response includes the ARN of the secret that holds the encryption keys. Grant your targets permission to read that secret, and configure them to encrypt the server ID and the nonce, before you route traffic to the target group. For more information, see [Retrieve encryption keys](#quic-cid-encryption-target-keys).

------
#### [ API ]

**To create a target group with QUIC connection ID encryption (API)**  
Use the [CreateTargetGroup](https://docs.aws.amazon.com/elasticloadbalancing/2012-06-01/APIReference/API_CreateTargetGroup.html) operation and set the `QuicCidEncryptionEnabled` parameter to `true`. This parameter specifies whether QUIC connection ID encryption is enabled for the target group.

`QuicCidEncryptionEnabled` is available only on [CreateTargetGroup](https://docs.aws.amazon.com/elasticloadbalancing/2012-06-01/APIReference/API_CreateTargetGroup.html), because the setting is fixed once the target group exists.

------
#### [ CloudFormation ]

**To create a target group with QUIC connection ID encryption (CloudFormation)**  
Set the `QuicCidEncryptionEnabled` property on the [AWS::ElasticLoadBalancingV2::TargetGroup](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elasticloadbalancingv2-targetgroup.html) resource to `true`. The following template creates a QUIC target group with encryption enabled and registers two targets, each with its own server ID.

```yaml
Resources:
  myTargetGroup:
    Type: 'AWS::ElasticLoadBalancingV2::TargetGroup'
    Properties:
      Name: my-target-group
      Protocol: QUIC
      Port: 443
      TargetType: ip
      VpcId: !Ref myVPC
      QuicCidEncryptionEnabled: true
      Tags:
        - Key: 'department'
          Value: '123'
      Targets:
        - Id: !GetAtt Instance1.PrivateIp
          Port: 80
          QuicServerId: '0xa1b2c3d4e5f65890'
        - Id: !GetAtt Instance2.PrivateIp
          Port: 80
          QuicServerId: '0xa1b2c3d4e5f65899'
```

------

## Permissions
<a name="quic-cid-encryption-permissions"></a>

The following AWS Secrets Manager permissions are required for QUIC connection ID encryption:

**secretsmanager:CreateSecret**  
Required by the user who creates the target group, because `CreateTargetGroup` fails without it.

**secretsmanager:GetSecretValue**  
Required by your targets, on the secret. You can grant this permission in an identity policy on the role that your targets use, or in a resource policy on the secret. A resource policy on the secret can grant access only to principals in the same AWS account as the secret.

## Retrieve encryption keys
<a name="quic-cid-encryption-target-keys"></a>

Your targets read the encryption key by calling `GetSecretValue` on the secret ARN, using any of the retrieval methods that AWS Secrets Manager supports. For more information, see [Get secrets from AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets.html) in the *AWS Secrets Manager User Guide*. We recommend that your targets read the `AWSCURRENT` version for new connections.

The secret value is a JSON object with the following fields.

```json
{
  "slotIndex": 3,
  "keyMaterial": "{{base64 of 16 bytes}}",
  "versionId": "{{version-id}}"
}
```

`slotIndex`  
The key slot number, which your targets write into the first 3 bits of byte 0 of the connection ID.

`keyMaterial`  
The base64 encoding of the 16 AES-128-ECB key bytes.

`versionId`  
The version ID of this secret version.

**Note**  
If you have a large fleet of targets, we recommend that you cache the key material so that your targets don't exceed the Secrets Manager request rate quotas. The AWS Secrets Manager Agent and the Secrets Manager client-side caching libraries both cache for you. For more information, see [AWS Secrets Manager quotas](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_limits.html) in the *AWS Secrets Manager User Guide*.

## Key rotation
<a name="quic-cid-encryption-rotation"></a>

Elastic Load Balancing rotates the encryption key automatically every 7 days, and you can change the rotation schedule in AWS Secrets Manager. To rotate the key immediately, use the [rotate-secret](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/rotate-secret.html) command.

Your targets can use six keys at the same time, and the load balancer retires a key after six rotations, which is about six weeks on the default schedule. After a key is retired, the load balancer no longer decrypts connection IDs that specify that key's slot, and it drops connections that still use the key.

When a new key becomes current, we recommend that your targets generate new connection IDs with the new key. Connection IDs that use an older key keep working until that key is retired, and your targets can move existing connections to the new key at any time before then by issuing replacement connection IDs. For information about issuing and retiring connection IDs, see [Connection ID in RFC 9000](https://datatracker.ietf.org/doc/html/rfc9000#section-5.1) on the IETF website.

Secrets Manager publishes a `Secret Label Updated` event to the default EventBridge event bus whenever a staging label moves on the secret, which is how you learn that a new key became current. Filter on `labelUpdated: AWSCURRENT` so that your rule matches only the key change. For more information, see [Secret event notifications](https://docs.aws.amazon.com/secretsmanager/latest/userguide/secret-event-notifications.html) in the *AWS Secrets Manager User Guide*.

Secrets Manager also logs rotation events to CloudTrail, and `RotationFailed` is the earliest indication of a rotation failure, because `SecretStatus` changes only after a rotation fails.

### Secret versions
<a name="quic-cid-encryption-rotation-versions"></a>

A staging label is an Secrets Manager label that marks one version of a secret. Elastic Load Balancing attaches a staging label to every version that holds a usable key, so the secret has six labeled versions once six rotations have completed.

## Check encryption status
<a name="quic-cid-encryption-status"></a>

To check whether your encryption keys are readable and can be rotated, use the [DescribeTargetGroups](https://docs.aws.amazon.com/elasticloadbalancing/2012-06-01/APIReference/API_DescribeTargetGroups.html) operation. It returns a `QuicCidEncryption` structure that contains the secret ARN, the secret status, and, when the status is `impaired`, the reason.

**To check the status of QUIC connection ID encryption (AWS CLI)**  
Use the [describe-target-groups](https://docs.aws.amazon.com/cli/latest/reference/elbv2/describe-target-groups.html) command.

```
aws elbv2 describe-target-groups \
    --names {{my-quic-target-group}}
```

The following is an example response, trimmed to the relevant fields.

```json
{
  "TargetGroups": [
    {
      "TargetGroupName": "my-quic-target-group",
      "Protocol": "QUIC",
      "Port": 443,
      "VpcId": "vpc-1234567890abcdef0",
      "TargetType": "ip",
      "QuicCidEncryption": {
        "SecretArn": "arn:aws:secretsmanager:us-east-2:111122223333:secret:elasticloadbalancing-nlb!q1a2b3c4d5e6f7890-AbCdEf",
        "SecretStatus": "active"
      }
    }
  ]
}
```

The following table describes the possible values of `SecretStatus`.


**QUIC connection ID encryption secret status**  

| Value | Description | 
| --- | --- | 
| `active` | The secret is available for normal use and rotation.<br />Related reason codes: None | 
| `impaired` | The load balancer can't rotate the secret.<br />Related reason codes: `Secret.AccessDenied` \| `Secret.Deleted` | 

If the secret status is `impaired`, `DescribeTargetGroups` returns a reason code and a description of the issue.


**QUIC connection ID encryption secret status reason codes**  

| Reason code | Description | Recommended action | 
| --- | --- | --- | 
| `Secret.AccessDenied` | Your keys are still readable and your connections are unaffected, but the load balancer can't rotate the secret. | Restore access to the secret for Elastic Load Balancing. | 
| `Secret.Deleted` | The secret no longer exists, so your targets can't read keys. | If the secret is still in its recovery window, restore it and then set a rotation schedule in Secrets Manager. Otherwise, create a new target group. | 

**Note**  
After you correct the condition that caused the status, the status stays `impaired` until the next rotation. To return it to `active` sooner, use the [rotate-secret](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/rotate-secret.html) command after you correct the condition.

### Find managed secrets
<a name="quic-cid-encryption-find-secrets"></a>

To list every secret that Elastic Load Balancing manages for your account, use the [list-secrets](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/list-secrets.html) command with the `owning-service` filter.

```
aws secretsmanager list-secrets \
    --filters Key=owning-service,Values=elasticloadbalancing-nlb
```

To confirm which service manages a particular secret, use the [describe-secret](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/describe-secret.html) command and check the `OwningService` field in the response.

## Secret restrictions
<a name="quic-cid-encryption-secret"></a>

Elastic Load Balancing restricts some operations on the secret, regardless of the permissions that your IAM policies grant. Writing the secret value is not supported. Immediate deletion of the secret is not supported, although you can always schedule a deletion in Secrets Manager. For more information, see [AWS Secrets Manager secrets managed by other AWS services](https://docs.aws.amazon.com/secretsmanager/latest/userguide/service-linked-secrets.html) in the *AWS Secrets Manager User Guide*.

**Deletion**
+ If the secret has no replicas, deleting the target group deletes the secret immediately, with no recovery window.
+ If you replicated the secret to other Regions, remove the replicas before you delete the target group. Secrets Manager doesn't delete a primary secret that still has replicas, so your key material remains in the replica Regions until you remove them. Use the [remove-regions-from-replication](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/remove-regions-from-replication.html) command. Removing a replica deletes it immediately, and the deletion of the target group then completes.
+ If you delete the secret directly, you can only schedule the deletion, and the secret remains in the recovery window. For more information, see [Delete an AWS Secrets Manager secret](https://docs.aws.amazon.com/secretsmanager/latest/userguide/manage_delete-restore-secret.html) in the *AWS Secrets Manager User Guide*.
+ You can't delete the Elastic Load Balancing service-linked role for your account while a target group that uses QUIC connection ID encryption exists.