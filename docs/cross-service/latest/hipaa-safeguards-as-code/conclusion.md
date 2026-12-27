

# Conclusion

This architecture maps each HIPAA Technical Safeguard to a specific AWS CDK construct, making compliance auditable through code review rather than console screenshots. With the five-stack design, you can assign ownership by control domain, test each safeguard independently, and evolve your compliance posture as regulations change, including the upcoming NPRM 2025 requirements.

Deploying infrastructure as code does not replace your broader HIPAA program. You still need Administrative Safeguards (policies, training, risk assessments) and Physical Safeguards. By encoding the Technical Safeguards in AWS CDK, you eliminate configuration drift and make compliance a property of your deployment pipeline rather than a periodic audit exercise.

To get started, add the stacks from this guide to your AWS CDK app and run `cdk deploy --all` in a BAA-covered account. Then run cdk-nag against the stacks to verify they pass the HIPAA Security rule pack automatically.

**Topics**
+ [Related resources](#related-resources)

## Related resources
<a name="related-resources"></a>
+ [AWS CDK on the AWS website](https://aws.amazon.com/cdk/). Learn more about the AWS Cloud Development Kit and get started with infrastructure as code.
+ [HIPAA on AWS compliance resources](https://aws.amazon.com/compliance/hipaa-compliance/). Review the shared responsibility model for HIPAA workloads.
+ [Manage application security and compliance with the AWS CDK and cdk-nag on the AWS DevOps Blog](https://aws.amazon.com/blogs/devops/manage-application-security-and-compliance-with-the-aws-cloud-development-kit-and-cdk-nag/). Integrate automated compliance checks directly into your CDK pipeline.
+ [AWS CDK Developer Guide on the AWS Documentation website](https://docs.aws.amazon.com/cdk/v2/guide/home.html). Full reference for CDK constructs and patterns.
+ [AWS CloudFormation console](https://console.aws.amazon.com/cloudformation/home#/stacks). Sign in to deploy and manage your stacks.