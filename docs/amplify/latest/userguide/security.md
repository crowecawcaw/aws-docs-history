

# Security in Amplify

**Welcome to the new AWS Amplify**  
Amplify now puts hosting, a Postgres database, and sign-in in one AWS account. Deploy from your terminal or from Git, check every change in a preview first, and roll back in one step if something breaks.  
Looking for Amplify Hosting? See the [Amplify Hosting User Guide](https://docs.aws.amazon.com/amplify/hosting/userguide/welcome.html).

Security is the first priority at AWS, and AWS Amplify brings it to every app that you deploy. Your frontend, your backend, and your database run on one platform. The same protections cover all three from the first deployment. You don’t assemble a firewall, a certificate service, and a database vendor, and you don’t wait for a paid plan to be protected.

This chapter covers how Amplify protects your app and your AWS account. To sign in your app’s own users, see [Auth](backend-auth.md).

This chapter also covers the firewall, identity and access management, data protection, compliance, resilience, and infrastructure security for Amplify.

**Topics**
+ [Protected from the first deployment](#security-default)
+ [Built on AWS security that you already trust](#security-aws)
+ [You stay in control, in your AWS account](#security-control)
+ [Stronger protection as your app grows](#security-grow)
+ [Shared responsibility for security](#security-yours)
+ [Shared responsibility for backends](#security-yours-backends)
+ [Firewall](WAF-integration.md)
+ [Access control](access-control.md)
+ [Identity and access management](security-iam.md)
+ [AWS managed policies](security-iam-awsmanpol.md)
+ [Data protection](data-protection.md)
+ [Compliance validation](Amplify-compliance.md)
+ [Infrastructure security](infrastructure-security.md)
+ [Resilience](disaster-recovery-resiliency.md)
+ [Cross-service confused deputy prevention](cross-service-confused-deputy-prevention.md)

## Protected from the first deployment
<a name="security-default"></a>

Every app, on every plan, is served over HTTPS and protected against distributed denial of service (DDoS) attacks. The Amplify managed firewall inspects every request before it reaches your code. It blocks known exploits, malicious IP addresses, and common web attacks on your frontend and your backend alike. There is nothing to configure and no additional cost. For more information, see [Firewall](WAF-integration.md).

Your backend data is private until you choose to share it. A new table stays closed until you grant access to it. With row-level security, your app’s users see only the rows that your policies allow. Amplify encrypts your backend data at rest. For more information about row-level security and data protection, see [Secure your data](backend-rls.md) and [Data protection in AWS Amplify](data-protection.md).

Sign-in requests from a browser work only from your app’s own URLs and the origins that you add. For more information about the origins that your backend trusts, see [Trusted origins](backend-auth-config.md#backend-auth-config-origins).

## Built on AWS security that you already trust
<a name="security-aws"></a>

Amplify protects your app with AWS services that many organizations already use to secure their own workloads. If your organization already approves these services, you have no new security vendor to review.
+  **AWS Web Application Firewall (AWS WAF)** runs the Amplify managed firewall and your custom firewall.
+  **AWS Certificate Manager (ACM)** provisions and renews the certificates for your custom domains.
+  **AWS Identity and Access Management (IAM)** controls who can manage your app and its data.
+  **AWS CloudTrail (CloudTrail)** records the actions taken on your app and each database sign-in.

## You stay in control, in your AWS account
<a name="security-control"></a>

Security controls live where your team already works. IAM policies decide who on your team can deploy, change settings, or read data. Database sign-in uses a token from your AWS identity that lasts up to an hour, instead of a stored password. CloudTrail records each sign-in. For more information about IAM policies and database sign-in, see [Identity and access management for AWS Amplify](security-iam.md) and [Database](backend-database.md).

Firewall logs go to your own Amazon CloudWatch Logs log group, and you choose how long to keep them. For more information about firewall logs, see [Firewall logs](customize-your-app-firewall-monitor.md).

## Stronger protection as your app grows
<a name="security-grow"></a>

When your app needs more than the defaults, you can add the following controls without moving to another platform. Your Amplify plan sets which of these controls you can use. For more information about plans, see [Pricing and spend limits](pricing.md).
+ A **custom firewall** lets you bring your own protection pack from AWS WAF. You can add rate limits, country blocks, CAPTCHA, and bot management. You can also add rules that protect WordPress, PHP, and SQL databases. For more information, see [Add a custom firewall to your app](customize-your-app-firewall-custom.md).
+  **Access control** keeps an environment private to people who sign in with AWS IAM Identity Center or your own OpenID Connect (OIDC) provider.
+  **Secrets** keep API keys and passwords out of your code. For more information, see [Manage secrets](environment-secrets.md).

## Shared responsibility for security
<a name="security-yours"></a>

Amplify secures the platform that runs your app. You secure your app, including your code, your [row-level security](backend-rls.md) policies, your keys, and who has access to your AWS account.

Validate the input that your app receives. Keep server-only access out of browser code. Start new apps from the latest version of your framework, and keep your dependencies up to date.

Security is a shared responsibility between AWS and you. For more information, see the [shared responsibility model on the AWS website](http://aws.amazon.com/compliance/shared-responsibility-model/). For more information about the compliance programs that cover AWS services, see [Compliance validation for AWS Amplify](Amplify-compliance.md).

## Shared responsibility for backends
<a name="security-yours-backends"></a>

An Amplify backend has three parts behind one endpoint. Database is managed PostgreSQL. Auth gives your app authentication, authorization, and user management, built into your backend, and runs on managed Better Auth. Data API is a PostgREST-compatible HTTPS API that reads and writes your tables. AWS runs all three parts for you, and you decide who can reach your data and what each caller can do with it.

AWS is responsible for the following:
+ Running Database, Auth, and the Data API for each branch of your backend, and patching their runtime, its operating system, and the database engine. You have nothing to patch.
+ Isolating each branch from other customers. Each branch runs in its own virtual machine and has its own Amazon Aurora cluster. For more information, see [Infrastructure security in AWS Amplify](infrastructure-security.md).
+ Encrypting your data at rest and in transit. You can’t turn encryption off. For more information, see [Data protection in AWS Amplify](data-protection.md).
+ Keeping automated backups of each branch’s database in the backend’s AWS Region.
+ Checking the credentials of every request to your backend.

You are responsible for the following:
+ The grants and row level security (RLS) policies in your migrations. Your publishable key is public, so these policies decide what an anonymous caller can read and change. For more information, see [Secure your data](backend-rls.md).
+ Which IAM principals hold `amplifygen3:Connect`. A request that one of them signs runs as `service_role`, which bypasses RLS. For more information, see [Permissions for your app](add-IAM-roles.md).
+ Replacing and revoking your publishable keys. For more information, see [API keys and roles](backend-keys.md).
+ Your Auth settings, such as the origins that your backend trusts, email verification, and the server that sends your auth email. For more information, see [Auth configuration](backend-auth-config.md).
+ How long backups are kept, and any copy of your data outside its Region. For more information, see [Backups and restore](backend-backups.md).
+ The data that you store in your backend, and your app’s code and dependencies.
+ Your local backend, which gives full access to any process that can reach its ports. Keep its ports on `127.0.0.1`.

Before you launch, work through the [Backend production checklist](security_iam_backend.md#security_iam_backend_best_practices_checklist).