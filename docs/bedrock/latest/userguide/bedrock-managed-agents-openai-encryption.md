

# Encrypt your data with a customer managed key

By default, BMA encrypts the content it stores for you with an AWS owned key. Instead, you can store that content under a customer managed AWS KMS key in your own account. There is one encryption configuration per account per Region, on the default project. This page walks through creating the key, writing its key policy, and setting it. For the `GET` and `PUT` routes it uses, see [Encryption configuration](bedrock-managed-agents-openai-api-reference.md#bedrock-managed-agents-openai-api-reference-encryption-configuration) in the API reference.

You create the key and an IAM role, the key role, that the service assumes for the KMS calls it makes for you. Without a key of your own, your content stays under a key the service manages. [What the key covers](#bedrock-managed-agents-openai-encryption-what-the-key-covers) lists the data your key protects, and the data it doesn't.

You can set the key at any time. Set it before your first session and your content is under your key from the start. If you already have content, the service moves your content's keys onto yours in the background.

The examples use account `111122223333`, Region `us-west-2`, a caller role named `AppRole`, and a key role named `BmaKeyRole`. Replace them with your values. Requests go to `https://bedrock.us-west-2.amazonaws.com/openai/v1`, signed with SigV4 for the `bedrock` service.

## Create the key role
<a name="bedrock-managed-agents-openai-encryption-create-the-key-role"></a>

Create an IAM role in your account with this trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "bedrock.amazonaws.com" },
    "Action": "sts:AssumeRole",
    "Condition": {
      "StringEquals": { "aws:SourceAccount": "111122223333" },
      "ArnLike": { "aws:SourceArn": "arn:aws:bedrock:us-west-2:111122223333:project/default" }
    }
  }]
}
```

Tag it so the service will use it as a key role:

```bash
aws iam tag-role --role-name BmaKeyRole --tags Key=ManagedAgentsKeyRole,Value=enabled
```
+ The service assumes a key role only when it carries this tag.
+ Keep it separate from your session roles: don't tag it `ManagedAgentsExecutionRole`, and don't name it as a session's `role_arn`.

The role needs no permissions policy when the key policy below allows it to use the key. In CloudTrail, its sessions are named `BedrockManagedAgents-key-default`.

## Create the KMS key
<a name="bedrock-managed-agents-openai-encryption-create-the-kms-key"></a>

Create a symmetric encryption key (key spec `SYMMETRIC_DEFAULT`, key usage `ENCRYPT_DECRYPT`) in your Region. Add these statements to its key policy, beside your administrator statement. List every role that calls the API where the examples name `AppRole`, including the role your sessions' exec-servers run as.

```json
[
  {
    "Sid": "CallersDescribeTheKeyThroughBedrock",
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111122223333:role/AppRole" },
    "Action": "kms:DescribeKey",
    "Resource": "*",
    "Condition": { "StringEquals": { "kms:ViaService": "bedrock.us-west-2.amazonaws.com" } }
  },
  {
    "Sid": "CallersUseTheKeyForTheirProjectsThroughBedrock",
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111122223333:role/AppRole" },
    "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
    "Resource": "*",
    "Condition": {
      "StringEquals": { "kms:ViaService": "bedrock.us-west-2.amazonaws.com" },
      "StringLike": {
        "kms:EncryptionContext:aws:bedrock:arn": "arn:aws:bedrock:us-west-2:111122223333:project/default"
      }
    }
  },
  {
    "Sid": "TheKeyRoleDescribesTheKey",
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111122223333:role/BmaKeyRole" },
    "Action": "kms:DescribeKey",
    "Resource": "*"
  },
  {
    "Sid": "TheKeyRoleWrapsItsProjectsKeys",
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111122223333:role/BmaKeyRole" },
    "Action": [
      "kms:Decrypt",
      "kms:Encrypt",
      "kms:GenerateDataKeyWithoutPlaintext",
      "kms:ReEncryptFrom",
      "kms:ReEncryptTo"
    ],
    "Resource": "*",
    "Condition": {
      "StringLike": {
        "kms:EncryptionContext:aws:bedrock:arn": "arn:aws:bedrock:us-west-2:111122223333:project/default"
      }
    }
  }
]
```

The service makes the caller statements' calls on your callers' behalf, with their own credentials, so those calls carry `kms:ViaService`. It decrypts nothing when it makes them: they check only that the caller may use the key. The key role makes its calls with its own credentials, so its statements don't name `kms:ViaService`.

## Let an administrator set the key
<a name="bedrock-managed-agents-openai-encryption-let-an-administrator-set-the-key"></a>

The principal that sets the configuration needs:
+ `bedrock:PutOpenAIEncryptionConfiguration` and `bedrock:GetOpenAIEncryptionConfiguration` on `arn:aws:bedrock:us-west-2:111122223333:project/default/openai-encryption-configuration/default`.
+ `iam:PassRole` on the key role, with `bedrock.amazonaws.com` as `iam:PassedToService` and the encryption configuration's ARN as `iam:AssociatedResourceArn`.
+ The caller statements from [Create the KMS key](#bedrock-managed-agents-openai-encryption-create-the-kms-key), because the service checks that the caller can use the key. When your content is on another customer managed key already, `kms:Decrypt` on that key too.

```json
[
  {
    "Effect": "Allow",
    "Action": [
      "bedrock:PutOpenAIEncryptionConfiguration",
      "bedrock:GetOpenAIEncryptionConfiguration"
    ],
    "Resource": "arn:aws:bedrock:us-west-2:111122223333:project/default/openai-encryption-configuration/default"
  },
  {
    "Effect": "Allow",
    "Action": "iam:PassRole",
    "Resource": "arn:aws:iam::111122223333:role/BmaKeyRole",
    "Condition": {
      "StringEquals": { "iam:PassedToService": "bedrock.amazonaws.com" },
      "ArnLike": {
        "iam:AssociatedResourceArn": "arn:aws:bedrock:us-west-2:111122223333:project/default/openai-encryption-configuration/default"
      }
    }
  }
]
```

## Set the key
<a name="bedrock-managed-agents-openai-encryption-set-the-key"></a>

Name the key by its ARN, not an alias:

```http
PUT /openai/v1/bedrock/encryption_configuration
Content-Type: application/json

{
  "kms_key_arn": "arn:aws:kms:us-west-2:111122223333:key/{{<key-id>}}",
  "role_arn": "arn:aws:iam::111122223333:role/BmaKeyRole"
}
```

Before it stores anything, the service checks your access to the key, `iam:PassRole` on the role, and that the key role can use the key. A refused put names what failed:


| Status | Cause | 
| --- | --- | 
| 400 | The body isn't a valid configuration. Or the key role can't be assumed, lacks the `ManagedAgentsKeyRole` tag, or the key policy refuses it an operation. Or the key is disabled, pending deletion, not found, or not a symmetric encryption key. Or an ARN isn't one you can use: an alias, a key in another Region, or a role in another account. | 
| 403 | IAM refuses the put or `iam:PassRole`, or the key policy refuses you the KMS action the message names. | 
| 409 | Your key is being set up, is already switching to another key, or changed while the request ran. The message says which. | 
| 503 | The service couldn't complete the checks, for example because KMS didn't answer. Retry after the `Retry-After` header's delay. | 

[Checks, in order](bedrock-managed-agents-openai-api-reference.md#bedrock-managed-agents-openai-api-reference-encryption-configuration-checks) in the API reference lists each check with its exact message.

Putting the configuration you already have changes nothing.

If you already have content, the answer carries `key_switch` with `status` `in_progress` while the service moves your content's keys onto yours. Keep the old key usable until a `GET` answers with no `key_switch`. If the switch fails, `key_switch.status` is `failed` and `failure_reason` says why. Fix the cause and put the same key again to resume it.

## Check the setup
<a name="bedrock-managed-agents-openai-encryption-check-the-setup"></a>

1. Send `GET /openai/v1/bedrock/encryption_configuration`. It answers with your `kms_key_arn` and `role_arn`, and no `key_switch`.

1. Create a session and run a turn.

1. In CloudTrail, check that `GenerateDataKeyWithoutPlaintext` and `Decrypt` calls on your key come from the key role, with the session name `BedrockManagedAgents-key-default`. You also see `Decrypt` dry runs made as your callers, which are the service checking their access to the key.

## What the key covers
<a name="bedrock-managed-agents-openai-encryption-what-the-key-covers"></a>

Your key protects the content the service stores for you. It wraps your data keys, which encrypt:
+ Saved agents (`POST /openai/v1/agents`): their name, metadata, instructions, tools, and role.
+ Each session's agent configuration, environment configuration, and session role.
+ Each session's items, including messages, tool calls and their results, and the items of its subagents.
+ Items too large for the service's database. The service encrypts these the same way before it uploads them to Amazon S3.

These are not under your key:
+ What the service needs to find, route, and authorize requests: resource IDs and ARNs, the account and project, status, timestamps, and the identity that created each session.
+ Content you stored before you had your own key. That stays under the service's key, and a switch doesn't re-encrypt it.
+ Resource tags, which AWS stores as it does for other AWS resources.

The service's storage encrypts everything it holds at rest, including what is not under your key.

Files that tools write are not stored by the service. They stay where the exec-server wrote them, such as your runtime's storage or your Amazon S3 buckets, under that storage's own encryption.

## What your key controls
<a name="bedrock-managed-agents-openai-encryption-what-your-key-controls"></a>

Every request checks that the caller may use the key, by asking KMS as the caller with nothing to decrypt. The exceptions are the deletes, the encryption configuration routes, the tag routes, and an environment's connect. A caller the key policy allows gets content back as usual. A caller it refuses gets a 403 that names the key and `kms:Decrypt`. Removing one caller from the key policy stops only that caller. An event stream is checked when it connects, and closed after about 15 minutes, at the end of an event, for the client to reconnect and be checked again.

Disabling the key, scheduling it for deletion, or removing the key role's access refuses your requests. A content request refused because of the key's state answers 400 with error code `kms_key_unusable`, and its message names the key.

To go back to the service's key, put `{"kms_key_arn": null}`. To move to another key, put that key and its role. In a switch between two customer managed keys with a new role, the new role must be able to use the old key as well. Either way, the service needs the old key until the switch finishes.