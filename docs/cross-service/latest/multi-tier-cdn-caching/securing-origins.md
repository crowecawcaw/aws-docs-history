

# Securing origins with OAC and custom headers

Two security mechanisms prevent direct access to your origins, bypassing CloudFront: Origin Access Control for the Amazon S3 bucket, and a custom origin header for the ALB.

## Restricting Amazon S3 access with Origin Access Control
<a name="securing-origins-oac"></a>

Amazon S3 Origin Access Control (OAC) replaces the legacy Origin Access Identity (OAI). When you use S3BucketOrigin.withOriginAccessControl(), the AWS CDK automatically creates an OAC and attaches a bucket policy that grants read access only to your specific CloudFront distribution. The bucket itself blocks all public access.

```typescript
const assetsBucket = new s3.Bucket(this, 'AssetsBucket', {
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
  encryption: s3.BucketEncryption.S3_MANAGED,
  removalPolicy: cdk.RemovalPolicy.DESTROY,
  autoDeleteObjects: true,
});
```

## Protecting the ALB with a custom origin header
<a name="securing-origins-alb"></a>

Custom origin headers protect the ALB. CloudFront sends a secret header (X-Origin-Verify) with every request to the load balancer. You configure the ALB or application to reject requests that don't carry this header. This prevents clients from bypassing CloudFront by calling the ALB DNS name directly.

Do not hardcode that secret in your AWS CDK source. A hardcoded value lands in the synthesized CloudFormation template and your Git history in plaintext. Instead, generate it in AWS Secrets Manager at deployment time and reference it from both the CloudFront origin configuration (shown in the previous section) and the ALB listener rule:

```typescript
import * as secretsmanager from 'aws-cdk-lib/aws-secretsmanager';

// Generate the origin-verification secret at deploy time.
const originVerifySecret = new secretsmanager.Secret(this, 'OriginVerifySecret', {
  secretName: 'marketplace/origin-verify',
  generateSecretString: {
    secretStringTemplate: JSON.stringify({}),
    generateStringKey: 'headerValue',
    excludePunctuation: true,
    passwordLength: 32,
  },
});
```

Then lock down the listener so only CloudFront can reach your application. The ApplicationLoadBalancedFargateService pattern created a listener whose default action forwards all traffic to the target group. You need to add a rule that forwards only verified requests, then replace the default action with a 403 rejection.

First, add a priority-1 rule that forwards requests carrying the correct header:

```typescript
new elbv2.ApplicationListenerRule(this, 'OriginVerifyRule', {
  listener: appService.listener,
  priority: 1,
  conditions: [
    elbv2.ListenerCondition.httpHeader('X-Origin-Verify', [originVerifyHeaderValue]),
  ],
  action: elbv2.ListenerAction.forward([appService.targetGroup]),
});
```

Then override the pattern's default forward action with a fixed 403 response using the L1 escape hatch. The addAction method on ApplicationListener creates additional rules rather than replacing the default action. To replace the default action, you use addPropertyOverride on the underlying CloudFormation resource:

```typescript
const cfnListener = appService.listener.node.defaultChild as elbv2.CfnListener;
cfnListener.addPropertyOverride('DefaultActions', [
  {
    Type: 'fixed-response',
    FixedResponseConfig: {
      StatusCode: '403',
      ContentType: 'text/plain',
      MessageBody: 'Forbidden — access this application through CloudFront.',
    },
  },
]);
```

Now every request to the Application Load Balancer that doesn't carry the matching X-Origin-Verify header gets a 403. Because the secret value lives in Secrets Manager, you can rotate it on a schedule: update the CloudFront origin header and the load balancer rule together when the secret rotates. For this guide, a single generated value is enough; add a rotation schedule before production.