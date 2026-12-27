

# Prerequisites

To deploy this solution, you need the following:
+ An AWS account with a signed Business Associate Addendum (BAA) accepted through AWS Artifact
+ Node.js 18\+ and npm
+ AWS CDK v2 installed globally (`npm install -g aws-cdk`)
+ An AWS Certificate Manager (ACM) certificate for the ALB HTTPS listener
+ AWS Identity and Access Management (IAM) permissions for VPC, ECS, RDS, S3, KMS, CloudTrail, and Cognito resource creation
+ `cdk bootstrap` completed in your target account and Region

Estimated time: 45–60 minutes for initial deployment. Estimated cost: approximately USD $150–200 per month for the running environment (RDS Multi-AZ and NAT Gateway are the primary cost drivers). Tear down non-production environments when not in use.

**Note**  
Only deploy electronic protected health information (ePHI) workloads in Regions covered by your BAA. Verify current HIPAA-eligible service availability for your chosen Region before deployment.