

# Cleaning up

To avoid ongoing charges, destroy the stack when you finish:

```bash
cdk destroy
```

Confirm the deletion when prompted. This removes the CloudFront distribution, the Amazon S3 bucket (emptied automatically because `autoDeleteObjects` is set), the ALB, the Amazon ECS service, the ElastiCache Serverless cache, and the NAT gateway.

AWS Secrets Manager enforces a minimum 7-day recovery window on the origin-verify secret. Running `cdk destroy` deletes the stack-created secret, but the recovery window keeps it recoverable for seven days. In a non-production account, you can remove it immediately with the following AWS CLI command:

**Warning**  
This action is irreversible. Use it only in a non-production account.

```bash
aws secretsmanager delete-secret \
  --secret-id marketplace/origin-verify \
  --force-delete-without-recovery
```