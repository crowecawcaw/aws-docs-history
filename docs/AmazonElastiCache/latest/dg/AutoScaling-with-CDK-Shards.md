

# Use the AWS CDK for shard Auto Scaling policies

This TypeScript example uses the `aws-cdk-lib/aws-applicationautoscaling` module. It registers an `elasticache.CfnReplicationGroup` named `replicationGroup` as a scalable target, and then adds a target tracking policy. The `ScalableTarget` and `scaleToTrackMetric` constructs produce the same `AWS::ApplicationAutoScaling::ScalableTarget` and `AWS::ApplicationAutoScaling::ScalingPolicy` resources as the example in [Use CloudFormation for Auto Scaling policies](AutoScaling-with-Cloudformation-Shards.md).

Application Auto Scaling uses the ElastiCache service-linked role for the scalable target. If you omit the `role` property, the AWS CDK also creates an extra IAM role that the scalable target doesn't use. To avoid the extra role, pass the service-linked role ARN, as the following example shows. For more information, see [Service-linked role](AutoScaling.md#AutoScaling-SLR).

```typescript
import * as cdk from 'aws-cdk-lib';
import * as appscaling from 'aws-cdk-lib/aws-applicationautoscaling';
import * as iam from 'aws-cdk-lib/aws-iam';

// replicationGroup is an elasticache.CfnReplicationGroup in the same stack.
const scalableTarget = new appscaling.ScalableTarget(this, 'ScalableTarget', {
  serviceNamespace: appscaling.ServiceNamespace.ELASTICACHE,
  resourceId: `replication-group/${replicationGroup.ref}`,
  scalableDimension: 'elasticache:replication-group:NodeGroups',
  minCapacity: 1,
  maxCapacity: 3,
  role: iam.Role.fromRoleArn(this, 'ScalingRole',
    `arn:${cdk.Aws.PARTITION}:iam::${cdk.Aws.ACCOUNT_ID}:role/aws-service-role/elasticache.application-autoscaling.amazonaws.com/AWSServiceRoleForApplicationAutoScaling_ElastiCacheRG`),
});

scalableTarget.scaleToTrackMetric('CpuTracking', {
  predefinedMetric: appscaling.PredefinedMetric.ELASTICACHE_PRIMARY_ENGINE_CPU_UTILIZATION,
  targetValue: 40,
});
```

For all construct properties, see the [AWS CDK API Reference](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_applicationautoscaling.ScalableTarget.html).