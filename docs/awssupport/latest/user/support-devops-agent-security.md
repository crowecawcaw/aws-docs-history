

# Security for AWS Ops Agent activated from AWS Support

AWS Ops Agent provides the following security controls:
+ Agent spaces are the primary security boundary. Each agent space is isolated to a single AWS account.
+ Data is encrypted at rest with AWS-managed keys and encrypted in transit.
+ Agent activity is captured in an immutable agent journal and in AWS CloudTrail (CloudTrail).
+ AWS Ops Agent enforces account-boundary, limited-write, and prompt-injection protections.

For the full security posture, including regional processing, integration security, network connectivity, and the shared responsibility model, see [AWS Ops Agent Security](https://docs.aws.amazon.com/devopsagent/latest/userguide/aws-devops-agent-security.html) in the *AWS Ops Agent User Guide*.