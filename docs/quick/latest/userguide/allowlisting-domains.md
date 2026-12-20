

# Allowlisting domains for AWS Quick

With an allowlist, people in a restricted network can reach AWS Quick. Add the domains that users need to sign in and to open the Quick console. If your users run AWS Quick on desktop, also add the desktop domains.

## Domains for signing in
<a name="allowlisting-sign-in-domains"></a>

The sign-in domains depend on how users sign in: as the AWS root user (not recommended), with AWS Identity and Access Management (IAM), with corporate Active Directory, or with Quick credentials.


| User type | Domain or domains to allowlist | 
| --- | --- | 
| Users who sign in directly through AWS Quick and Active Directory users | `signin.aws` and `awsapps.com` | 
| AWS root user | `signin.aws.amazon.com` and `amazon.com` | 
| IAM users | `signin.aws.amazon.com` | 

**Important**  
We strongly recommend that you don't use the AWS root user for your everyday tasks, even the administrative ones. Instead, adhere to the best practice of using the root user only to create your first IAM user. Then securely lock away the root user credentials and use them to perform only a few account and service management tasks. For more information, see [AWS account root user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html) in the *IAM User Guide*.

## Domains for the Quick console
<a name="allowlisting-console-domains"></a>

Users open the Quick console at `<region>.quicksight.aws.amazon.com`, where `<region>` is the AWS Region code, such as `us-east-1`. Allowlist `*.quicksight.aws.amazon.com`, or the address for each Region that your users work in.

For the address of each Region, see [URLs, endpoints, and IP addresses](regions-and-ip-ranges.md#regions-qs).

## Domains for AWS Quick on desktop
<a name="desktop-network-access"></a>

The application connects to AWS Quick for discovery and data-plane operations, remote configuration, updates, and identity provider sign-in. In restricted networks, add the following domains to your allowlist.


| Category | Domain | Wildcard meaning | Purpose | 
| --- | --- | --- | --- | 
| AWS Quick console | \*.quicksight.aws.amazon.com | \* = AWS Region (for example, us-east-1) | Web console, resource discovery | 
| AWS Quick data plane | \*.dp.appintegrations.\*.prod.plato.ai.aws.dev | First \* = per-account cell ID; second \* = AWS Region | Inference, streaming, search | 
| AWS Quick desktop sign-in | `<tenant-id>.prod.<region>.enterprise.quick.aws.com`<br />`<tenant-id>.*.prod.<region>.enterprise.quick.aws.com` | \* = cell ID, which can change | Desktop sign-in, and token issuance and renewal | 
| AWS Quick enterprise resource server for AWS Quick on desktop | `<tenant-id>.prod.<region>.enterprise.quick.aws.com`<br />`<tenant-id>.*.prod.<region>.enterprise.quick.aws.com` | \* = cell ID, which can change | Desktop API access | 
| AWS Quick desktop sign-in and API access in AWS GovCloud (US) | \*.enterprise.quick.aws-us-gov.com | \* = tenant ID, cell ID, and AWS Region | Desktop sign-in and API access for accounts in AWS GovCloud (US) | 
| Remote configuration and updates | \*.cloudfront.net | \* = Amazon CloudFront distribution ID | Feature flags, application updates, Apps in AWS Quick content | 
| Telemetry | cognito-identity.\*.amazonaws.com | \* = AWS Region | Operational telemetry | 
| Identity provider | Customer-specific (for example, login.microsoftonline.com) | Not applicable | Sign-in through your organization's identity provider | 
+ For strict proxy environments that can't use wildcards, you can determine the account-specific cell hostname after you first sign in. It follows the pattern `<cell-id>.dp.appintegrations.<region>.prod.plato.ai.aws.dev`. In that pattern, `<cell-id>` is a stable identifier for each account, and `<region>` is the account's home Region.
+ If your organization inspects encrypted traffic, add the inspection certificate authority to the operating system trust store, or exclude the Quick domains from inspection. The application doesn't pin certificates, so it trusts any certificate authority in that store.
+ In the desktop sign-in and resource server domains, replace `<tenant-id>` with your tenant ID and `<region>` with your account's home Region. Allow both patterns for each domain. To find your tenant ID, do one of the following:
  + In the AWS Quick console, go to **Inbound connectors**, choose the **Quick Desktop** tab, and open the desktop connector.
  + Use the AWS Quick API. Call `DescribeInboundConnector`, `ListInboundConnectors`, `DescribeAccessControlApplication`, or `ListAccessControlApplications`.