

# Source authentication for online migration to ElastiCache Serverless

If your source cache requires authentication, ElastiCache needs credentials to connect to it. You store the credentials in AWS Secrets Manager and give ElastiCache the secret's ARN when you prepare the migration. ElastiCache does not accept credentials directly.

Your target cache must also accept the credentials that your application uses on your source. For more information about setting up target users, see [Setting up your application's users on your target](#migration-to-serverless-auth-target-users).

If your source cache accepts unauthenticated connections, you can skip the authentication configuration.

## Storing source credentials
<a name="migration-to-serverless-store-credentials"></a>

Store your source cache credentials in a Secrets Manager secret. You can use a secret you already manage, or create one for the migration. If you create the secret from the ElastiCache console as part of setting up the migration, ElastiCache configures its access for you.

In the console, you choose one of three authentication methods:
+ **Use an existing secret** – Choose an existing secret from Secrets Manager.
+ **Create and use a new secret** – ElastiCache creates a secret to store your specified credentials.
+ **None** – Source doesn't require authentication.

When you create and use a new secret, you also choose the AWS KMS key that encrypts it: "Choose an existing customer managed KMS key for the new secret. The KMS key you choose must be configured to grant ElastiCache decrypt access."

The secret's contents depend on how your source authenticates.

If your source authenticates users by name, store a user name and a password in the following JSON format:

```json
{"username":"migration_user","password":"your-password"}
```

Where:
+ `migration_user` is the name of the user that ElastiCache connects as on your source. It must be 1-120 characters, with no spaces or other whitespace.
+ `your-password` is that user's password. It must be 16-128 characters and cannot contain the characters `, " / @`.

If your source uses a single password with no user names, store the password on its own:

```json
{"password":"your-password"}
```

Where:
+ `your-password` is the password for your source cache. It must be 16-128 characters and can contain only letters, digits, and the characters `! & # $ ^ < > -`.

The prepare step validates the secret's format, whether you created the secret or ElastiCache created it for you. An empty secret, a secret that is not valid JSON, a secret with no `password` field, or a user name or password that does not meet the preceding requirements each fail with a specific message. If your source password does not meet them, change it on your source before you prepare the migration.

### Granting ElastiCache access to the secret
<a name="migration-to-serverless-grant-secret-access"></a>

ElastiCache reads the secret with its own service credentials, so the secret needs a resource policy. Grant `secretsmanager:GetSecretValue` to the `elasticache.amazonaws.com` service principal.

The following permissions are required.


| Who | Permission | Where you grant it | 
| --- | --- | --- | 
| The elasticache.amazonaws.com service principal | secretsmanager:GetSecretValue | The secret's resource policy | 
| The elasticache.amazonaws.com service principal | kms:Decrypt | The key policy | 
| Your IAM identity | secretsmanager:GetSecretValue, kms:Decrypt, ec2:DescribeSubnets | Your IAM identity's permissions policy | 

The following resource policy grants ElastiCache read access to the secret:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "elasticache.amazonaws.com" },
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "*"
    }
  ]
}
```

If the secret is encrypted with a customer managed AWS KMS key, grant that service principal permission to use the key in the key policy.

Add the following statement to the key policy of the customer managed key that encrypts the secret:

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "elasticache.amazonaws.com" },
  "Action": "kms:Decrypt",
  "Resource": "*"
}
```

**Your secret cannot use the default AWS managed key for Secrets Manager.** That key cannot be granted to the ElastiCache service principal, so encrypt the secret with a customer managed key.

If the resource policy or the key policy leaves out the service principal, ElastiCache cannot retrieve the credentials, and the prepare step fails with an access denied message.

Do not add an `aws:SourceAccount` or `aws:SourceArn` condition to these statements. A condition on either key denies the read, and the prepare step fails with an access denied message.

The IAM identity that calls `PrepareMigration` also needs `secretsmanager:GetSecretValue` on the secret, and `kms:Decrypt` on the key that encrypts it. When it calls `PrepareMigration` and `StartMigration`, it also needs `ec2:DescribeSubnets`, because ElastiCache checks the subnets of your target cache with your credentials. ElastiCache first reads the secret with your credentials to confirm that you have access, and then with its own service credentials. If either read is denied, the prepare step fails with the same access denied message, so check both your own permissions and the secret's resource and key policies.

## Permissions for the migration user
<a name="migration-to-serverless-auth-permissions"></a>

The credentials you store decide which user ElastiCache connects as. What that user is allowed to do on your source determines whether the migration can finish.

If your source uses a single password and no user names, or if you do not provide credentials, ElastiCache connects as the `default` user. The `default` user has every permission in the following list unless you restricted it. If you restricted it, run `ACL SETUSER default` on every node, followed only by the `+` permissions from the following command. `ACL SETUSER` adds them to the access that the `default` user already has. The full command also removes every other command and adds a password. Those changes would block an application that connects as the `default` user.

If your source authenticates users by name and controls what each one can do, create a user for the migration and grant it the following permissions. Run this valkey-cli command against every node in your source, or use whatever mechanism your source has for applying access control across the cluster:

```bash
valkey-cli ACL SETUSER migration_user on '>your-password' -@all \
  +ping +info +hello \
  +cluster|nodes +cluster|shards +cluster|slots +cluster|info \
  +acl|list +acl|dryrun \
  +psync +sync +replconf \
  +multi +exec +client|pause +client|kill +client|unpause
```

This block applies as written to every source version that supports access control lists (ACLs): Redis OSS 6.0 and later, and all supported Valkey versions.

Where:
+ `-@all` removes every command, and the commands added after it are the only ones this user can run. The user cannot write to your source and cannot change your source's access control configuration.
+ `+ping`, `+info`, `+hello`, and the `+cluster` commands let ElastiCache connect to your source and discover its topology.
+ `+acl|list` lets ElastiCache read your source's access control configuration. It does not allow changes to it.
+ `+acl|dryrun` lets ElastiCache verify the rest of these grants during the prepare step without running the commands, on Redis OSS 7.0 and later and on Valkey. Redis OSS 6.0 and 6.2 accept the grant, and ElastiCache does not use it there.
+ `+psync`, `+sync`, and `+replconf` are the replication commands ElastiCache uses to synchronize your data.
+ `+multi`, `+exec`, `+client|pause`, `+client|kill`, and `+client|unpause` are required. ElastiCache uses these commands to run the cutover and validates them when you prepare the migration, except `+client|unpause` on Redis OSS 6.0 and 6.2.

ElastiCache verifies these grants when you prepare the migration and again when you start the data sync, and a missing grant fails that step. The failure event reports that the migration user is missing ACL permissions. It does not name the missing permission or the node, so grant every permission in this list on every node in your source. After you prepare the migration, do not change or remove the migration user or its permissions. Doing so during a migration can cause data loss or make your cache unavailable.

## Setting up your application's users on your target
<a name="migration-to-serverless-auth-target-users"></a>

Before you prepare the migration, set up authentication on your target cache to match your source. Create an ElastiCache user for each user that your application uses on your source, with the same user name, password, and permissions. Add those users to a user group, and then assign the group to your target cache. For more information, see [Role-Based Access Control (RBAC)](Clusters.RBAC.md) and [Assigning User Groups to Serverless Caches Using the AWS CLI](Clusters.RBAC.md#Users-groups-to-SCs-CLI).

If your source uses a single password with no user names, your application authenticates as the default user. The default user in your target's user group must have that same password.

ElastiCache user passwords must be 16 to 128 printable characters and cannot contain a comma, a double quotation mark, a slash, or an at sign. Your target checks your application's credentials during the migration and after cutover, so your application's password must meet these rules. If it does not, change the password on your source and in your application before you prepare the migration.

Your application's own users must exist on both your source and your target. During a migration, the migration endpoint checks your application's credentials on your target first and then on your source. If your source and your target do not have a consistent ACL configuration, your application can encounter authentication errors during the migration. For example, a user that is missing on your target, or that has a different password there, fails with `WRONGPASS` as soon as your application authenticates through the migration endpoint.

If your source accepts connections without authentication, keep the default user on your target enabled with no password. A client that does not authenticate gets a `NOAUTH` error from the migration endpoint when the default user on your target is disabled or has a password.

## Providing the secret when you prepare a migration
<a name="migration-to-serverless-provide-secret"></a>

Pass the secret ARN in the source authentication configuration:

```bash
aws elasticache prepare-migration \
    --serverless-cache-name {{my-cache}} \
    --customer-node-endpoint-list "Address='{{192.0.2.10}}',Port={{6379}}" \
    --source-authentication-configuration \
        SecretManagerConfig={SecretArn={{arn:aws:secretsmanager:region:account:secret:my-secret}}}
```

Where:
+ `my-cache` is the name of the ElastiCache Serverless cache you are migrating into.
+ `192.0.2.10` and `6379` are the private address and port of one node in your source cache. ElastiCache discovers the rest of your topology from this node.
+ `arn:aws:secretsmanager:region:account:secret:my-secret` is the ARN of the secret that holds your source credentials.

ElastiCache validates connectivity and credentials during the prepare step. If it cannot connect, the prepare step fails. ElastiCache reports a failure event on the cache that names the reason. The migration is rolled back, so the `Migration` object is removed and your cache returns to `available`. Correct the address, the network configuration, or the secret access, then try again.

## Encryption in transit
<a name="migration-to-serverless-encryption-in-transit"></a>

If your source cache requires TLS, set `SourceTlsMode` to `verify-ca` in the `SourceTlsConfiguration` parameter when you prepare the migration, and pass your CA certificates in `SourceTlsCertificate`.

Provide the PEM-encoded CA certificates that issued your source's server certificate. Provide them whether a public or private certificate authority issued your source's certificate, or the certificate is self-signed. If you omit them, the migration fails.

To find the cause of that failure, read the events on your target cache. The failure might not identify the certificate authority as the reason.

The prepare step validates the certificate value. It fails if the value is not a valid PEM-encoded X.509 certificate, is longer than 5,000 characters, contains a private key, or holds a certificate that is expired or not yet valid. The 5,000 character limit counts the whole value, including the BEGIN and END lines and the line breaks, so a chain of several certificates can exceed it.

ElastiCache verifies that your source's server certificate chains to a CA certificate you provided. It does not check the host name in the certificate, so your source address can be an IP address or a host name that resolves through public DNS.

```bash
aws elasticache prepare-migration \
    --serverless-cache-name {{my-cache}} \
    --customer-node-endpoint-list "Address='{{192.0.2.10}}',Port={{6379}}" \
    --source-tls-configuration SourceTlsMode=verify-ca,SourceTlsCertificate="$(cat {{ca.pem}})"
```

Where:
+ `ca.pem` is a file that holds your PEM-encoded CA certificates. The file must contain only the PEM certificate blocks, with no other text.

If your source also requires authentication, add the `--source-authentication-configuration` parameter shown earlier on this page.

If your source accepts unencrypted connections, set `SourceTlsMode` to `none`. Provide a certificate only with `verify-ca`. A certificate with `none`, or with no TLS mode set, fails the prepare step.