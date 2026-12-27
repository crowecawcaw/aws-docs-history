

# Prerequisites

To deploy this solution, you need the following:
+ An AWS account with permissions to create VPC, EC2, ElastiCache, Amazon S3, CloudFront, Amazon ECS, and IAM resources
+ Node.js 18\+ and npm
+ AWS CDK CLI v2 (`npm install -g aws-cdk`)
+ AWS CLI configured with valid credentials
+ `cdk bootstrap` run once per account and Region

**Note**  
Estimated time: 90 minutes (60 minutes deployment, 30 minutes verification exercises).
Estimated cost: the primary cost drivers are the ElastiCache Serverless cluster, the ALB, and the NAT gateway.

**Note**  
This solution is a sample. The Amazon S3 bucket is created with `RemovalPolicy.DESTROY` and `autoDeleteObjects`, so `cdk destroy` empties and deletes it. Do not use these settings for a bucket that holds data you need to keep.