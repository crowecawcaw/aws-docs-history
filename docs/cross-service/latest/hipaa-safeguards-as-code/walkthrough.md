

# Deploy the safeguards

This chapter describes each of the five stacks, the control domain it covers, and the HIPAA Technical Safeguard it satisfies.

**Note**  
The code snippets in this chapter are simplified for readability. Add them to your own AWS CDK app and adapt them to your environment.

**Topics**
+ [Network segmentation and transmission security](#network-segmentation)
+ [Encryption and audit controls](#encryption-audit)
+ [Authentication and access control](#authentication-access)
+ [Encrypted data tier](#encrypted-data-tier)
+ [Application tier and request flow](#application-tier)

## Network segmentation and transmission security
<a name="network-segmentation"></a>

The NetworkStack establishes the transmission boundary that prevents ePHI from traversing the public internet. Three subnet tiers enforce physical separation: public subnets contain only the load balancer, private subnets host application containers, and isolated subnets (with no internet route) hold the database. VPC endpoints route AWS API traffic through the AWS network rather than through NAT Gateways and the public internet.

This design satisfies [§164.312(e)(1)](https://www.ecfr.gov/current/title-45/section-164.312), transmission security, by ensuring that ePHI never transits an uncontrolled network path. It also anticipates the Notice of Proposed Rulemaking (NPRM) 2025 proposed network segmentation requirement under §164.312(a)(1).

```typescript
this.vpc = new ec2.Vpc(this, 'HipaaVpc', {
  maxAzs: 2,
  natGateways: 1,
  subnetConfiguration: [
    { name: 'public', subnetType: ec2.SubnetType.PUBLIC, cidrMask: 24 },
    { name: 'app', subnetType: ec2.SubnetType.PRIVATE_WITH_EGRESS, cidrMask: 24 },
    { name: 'data', subnetType: ec2.SubnetType.PRIVATE_ISOLATED, cidrMask: 24 },
  ],
  flowLogs: {
    AllTraffic: {
      trafficType: ec2.FlowLogTrafficType.ALL,
      destination: ec2.FlowLogDestination.toCloudWatchLogs(),
    },
  },
});

// Keep KMS and Secrets Manager traffic off the public internet
this.vpc.addInterfaceEndpoint('KmsEndpoint', {
  service: ec2.InterfaceVpcEndpointAwsService.KMS,
});
this.vpc.addInterfaceEndpoint('SecretsEndpoint', {
  service: ec2.InterfaceVpcEndpointAwsService.SECRETS_MANAGER,
});
```

Security groups enforce a strict load balancer to application to data tier chain. The data security group accepts connections only from the application security group, never from the ALB or the internet. VPC Flow Logs capture all traffic for audit controls (§164.312(b)), giving you a network-level record of every connection attempt.

## Encryption and audit controls
<a name="encryption-audit"></a>

The SecurityStack provisions two customer managed KMS keys (one for data encryption, one for log encryption) and configures CloudTrail to write to a tamper-evident S3 bucket. This stack addresses three safeguards simultaneously: encryption and decryption ([§164.312(a)(2)(iv)](https://www.ecfr.gov/current/title-45/section-164.312)), audit controls (§164.312(b)), and mechanism to authenticate electronic PHI integrity (§164.312(c)(2)).

```typescript
this.dataKey = new kms.Key(this, 'DataEncryptionKey', {
  alias: 'hipaa/data',
  enableKeyRotation: true,  // Annual rotation - required by HIPAA
  description: 'Encrypts ePHI at rest in RDS and S3',
});
this.logKey = new kms.Key(this, 'LogEncryptionKey', {
  alias: 'hipaa/logs',
  enableKeyRotation: true,
  description: 'Encrypts CloudTrail logs and VPC Flow Logs',
});

// Tamper-evident audit trail: Object Lock prevents deletion or modification
const auditBucket = new s3.Bucket(this, 'AuditLogBucket', {
  objectLockEnabled: true,
  objectLockDefaultRetention: {
    mode: s3.ObjectLockMode.compliance,
    duration: cdk.Duration.days(2555),  // 7 years
  },
  encryptionKey: this.logKey,
  versioned: true,
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
});
```

The Object Lock configuration deserves attention. HIPAA requires that audit logs remain unaltered for your retention period. S3 Object Lock in compliance mode prevents any principal, including root, from deleting or overwriting log objects. This satisfies §164.312(c)(2) by providing a cryptographic mechanism to confirm that logs have not been tampered with.

The CloudTrail log file validation feature adds a second integrity layer: each log file includes a digital signature that you can verify independently, confirming that no entries were modified after delivery.

## Authentication and access control
<a name="authentication-access"></a>

The AuthStack configures Amazon Cognito with mandatory multi-factor authentication (MFA) and maps authenticated users to least-privilege IAM roles through an identity pool. This addresses [§164.312(a)(1)](https://www.ecfr.gov/current/title-45/section-164.312) (access control) and §164.312(d) (person or entity authentication).

```typescript
this.userPool = new cognito.UserPool(this, 'HipaaUserPool', {
  mfa: cognito.Mfa.REQUIRED,
  mfaSecondFactor: { sms: false, otp: true },  // TOTP only - no SMS
  passwordPolicy: {
    minLength: 12,
    requireUppercase: true,
    requireDigits: true,
    requireSymbols: true,
  },
  accountRecovery: cognito.AccountRecovery.EMAIL_ONLY,
  advancedSecurityMode: cognito.AdvancedSecurityMode.ENFORCED,
});
```

Two design decisions require explanation. First, SMS-based MFA is disabled. SMS is vulnerable to SIM-swapping attacks, and the NPRM 2025 proposed rule signals a preference for phishing-resistant factors. Time-based one-time passwords (TOTP) through authenticator apps provide stronger assurance. Second, advanced security mode enables Cognito adaptive authentication, which detects compromised credentials and anomalous sign-in attempts, adding a risk-based layer beyond static credentials.

**Note**  
Never store ePHI in Cognito user attributes. Cognito is an authentication service, not a data store. User attributes like medical record numbers or patient identifiers belong in the encrypted data tier where they are protected by your KMS keys and audit controls.

## Encrypted data tier
<a name="encrypted-data-tier"></a>

The DataStack provisions an Amazon RDS for PostgreSQL instance and an S3 bucket, both encrypted with the customer managed KMS key from SecurityStack. This stack enforces three safeguards: encryption at rest ([§164.312(a)(2)(iv)](https://www.ecfr.gov/current/title-45/section-164.312)), integrity controls (§164.312(c)(1)), and transmission security for data in transit (§164.312(e)(1)).

```typescript
this.database = new rds.DatabaseInstance(this, 'HipaaDatabase', {
  engine: rds.DatabaseInstanceEngine.postgres({
    version: rds.PostgresEngineVersion.VER_16,
  }),
  vpc: props.vpc,
  vpcSubnets: { subnetType: ec2.SubnetType.PRIVATE_ISOLATED },
  storageEncryptionKey: props.dataKey,
  multiAz: true,
  backupRetention: cdk.Duration.days(35),
  deletionProtection: true,
  credentials: rds.Credentials.fromGeneratedSecret('hipaa_admin', {
    secretName: 'hipaa/db-credentials',
    encryptionKey: props.dataKey,
  }),
  parameters: {
    'rds.force_ssl': '1',  // Reject unencrypted connections
  },
});
```

Forcing SSL at the database parameter level (rds.force\_ssl = 1) guarantees that even misconfigured application code cannot establish an unencrypted connection. This is a defense-in-depth control: even if a developer bypasses the application's connection string, the database itself rejects the connection.

Point-in-time recovery (PITR) with a 35-day retention window satisfies integrity requirements by allowing you to restore the database to any second within the retention period. This capability supports recovery from accidental deletion, corruption, or malicious modification. Multi-AZ deployment adds availability without weakening the encryption boundary, because both the primary and standby instances use the same KMS key.

The S3 data bucket applies a bucket policy that denies any request not using TLS:

```typescript
dataBucket.addToResourcePolicy(new iam.PolicyStatement({
  effect: iam.Effect.DENY,
  principals: [new iam.AnyPrincipal()],
  actions: ['s3:*'],
  resources: [dataBucket.bucketArn, `${dataBucket.bucketArn}/*`],
  conditions: { Bool: { 'aws:SecureTransport': 'false' } },
}));
```

This policy makes unencrypted transmission impossible at the resource level, regardless of the calling application's configuration.

## Application tier and request flow
<a name="application-tier"></a>

The AppStack ties the architecture together. The ALB terminates TLS using your ACM certificate, performs Cognito authentication as a listener rule action, and forwards authenticated requests to Fargate tasks running in private subnets. No application container has a public IP address or direct internet access.

```typescript
import * as actions from 'aws-cdk-lib/aws-elasticloadbalancingv2-actions';

const listener = alb.addListener('HttpsListener', {
  port: 443,
  certificates: [props.certificate],
  sslPolicy: elbv2.SslPolicy.TLS13_RES,
});
listener.addAction('CognitoAuth', {
  action: new actions.AuthenticateCognitoAction({
    userPool: props.userPool,
    userPoolClient: props.userPoolClient,
    userPoolDomain: props.userPoolDomain,
    next: elbv2.ListenerAction.forward([targetGroup]),
  }),
});
```

By enforcing a minimum of TLS 1.2 (with TLS 1.3 support) at the load balancer and performing authentication before any request reaches the application, you prevent two categories of failure: unencrypted ePHI in transit and unauthenticated access to the application tier. The Fargate tasks themselves run with a task execution role that grants only the permissions needed to pull container images and write logs. The role has no direct access to KMS keys or data resources beyond what the application IAM role explicitly grants.