

# Deploying the application tier

The marketplace application runs on Amazon ECS (Fargate) behind the ALB. The ApplicationLoadBalancedFargateService construct provisions the ALB, target group, ECS cluster, task definition, and service in a single declaration:

```typescript
const appService = new ecsPatterns.ApplicationLoadBalancedFargateService(
  this, 'AppService', {
    vpc,
    taskSubnets: { subnetType: ec2.SubnetType.PRIVATE_WITH_EGRESS },
    memoryLimitMiB: 512,
    cpu: 256,
    desiredCount: 2,
    minHealthyPercent: 100, // keep both tasks serving during deployments
    circuitBreaker: { rollback: true }, // fail fast and roll back if tasks can't start
    taskImageOptions: {
      image: ecs.ContainerImage.fromRegistry('amazon/amazon-ecs-sample'),  // Replace with your own application image
      containerPort: 80,
      environment: {
        CACHE_ENDPOINT: cacheCluster.attrEndpointAddress,
        CACHE_PORT: cacheCluster.attrEndpointPort,
      },
    },
    publicLoadBalancer: true,
  });
```

The circuit breaker rolls the deployment back automatically if tasks fail to start, instead of waiting for CloudFormation to time out.

Tasks run in private subnets with egress through a NAT gateway. They pull container images and access AWS APIs but accept no inbound traffic from the internet. The ALB in public subnets is the only entry point, and CloudFront is the only intended client of the ALB (enforced by the custom header).

Two tasks across two Availability Zones provide baseline high availability. The ALB health check detects and drains unhealthy tasks automatically.