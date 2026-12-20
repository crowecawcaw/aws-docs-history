

# Secure a serverless payments API with AWS WAF and the AWS CDK

*Chethan Kumar R L, Technical Account Manager*

Payment APIs are high-value targets. Card-testing attacks, credential stuffing, and SQL injection are common threats to payment APIs, and they map to risks in the [OWASP Top 10](https://top10.owasp.org/2025/) and the [OWASP API Security Top 10](https://owasp.org/projects/api-security-project). Yet most teams ship their first API with minimal protection and plan to add security later. That "later" often arrives as a late-night incident.

This guide shows how to protect a payments API with layered AWS WAF rules and automatic secrets rotation from day one, using the AWS Cloud Development Kit (AWS CDK). When you finish, you have five AWS WAF rules that block common attack vectors before requests reach your AWS Lambda function, secrets that rotate every 30 days, and the option to add a global edge layer.

Each section includes AWS CDK code snippets for the resources it describes. Add the snippets to your own AWS CDK app to build the stack. The snippets focus on the security configuration. They assume that your app already defines an API Gateway REST API (`api`), the payments Lambda function (`paymentsFunction`), and the rotation Lambda function (`rotationFunction`). If you're new to the AWS CDK, start with [Tutorial: Create your first AWS CDK app](https://docs.aws.amazon.com/cdk/v2/guide/hello-world.html).

**Topics**
+ [Solution overview](#securing-payments-api-overview)
+ [When to use this architecture](#securing-payments-api-when-to-use)
+ [Related content](#securing-payments-api-related-content)

## Solution overview
<a name="securing-payments-api-overview"></a>

The architecture uses four AWS services in a layered defense model. A client sends requests to Amazon API Gateway, which is protected by an AWS WAF web ACL with `REGIONAL` scope. API Gateway invokes the payments AWS Lambda function, which retrieves credentials from AWS Secrets Manager at runtime. A separate rotation Lambda function rotates those credentials automatically every 30 days. The credentials are for an existing database, such as an Amazon RDS instance. The stack doesn't create the database.

![Architecture diagram. A user sends HTTPS requests to Amazon API Gateway in an AWS Region. An AWS WAF regional web ACL attached to API Gateway inspects each request and allows it through. The web ACL applies rate limiting (1,000 requests per 5 minutes), SQL injection protection, the XSS and Common Rule Set, geo-blocking, and suspicious-payload detection. API Gateway invokes the payments AWS Lambda function, which queries an existing Amazon RDS database that the stack doesn't create. The Lambda function gets the secret from AWS Secrets Manager. Secrets Manager triggers a rotation Lambda function through the create, set, test, and finish lifecycle, and the rotation function updates the password on the database. An optional edge layer sends user requests through Amazon CloudFront before they reach API Gateway, with an optional second AWS WAF web ACL that uses CLOUDFRONT scope in us-east-1.](https://docs.aws.amazon.com/cross-service/latest/secure-payments-app/images/payments-architecture.png)


The diagram includes the optional Amazon CloudFront edge layer. In the base architecture, the client calls Amazon API Gateway directly and the AWS WAF web ACL (`REGIONAL` scope) protects the API Gateway stage. Amazon CloudFront is added only when you need a global edge presence, as described in [Optional: Add Amazon CloudFront for global edge presence](securing-payments-api-cloudfront.md).

Each layer addresses a specific threat.


| Layer | Service | What it stops | 
| --- | --- | --- | 
| Firewall | AWS WAF (REGIONAL) | SQL injection, cross-site scripting, rate abuse, geo-blocked Regions, fraud patterns | 
| Transport | Amazon API Gateway | Request throttling, input validation, HTTPS enforcement | 
| Secrets | AWS Secrets Manager | Credential leakage, no secrets in code, 30-day rotation | 
| Compute | AWS Lambda | No persistent server to compromise, least-privilege IAM | 
| Edge (optional) | Amazon CloudFront | DDoS absorption, global latency reduction, custom domains | 

## When to use this architecture
<a name="securing-payments-api-when-to-use"></a>

This pattern fits serverless payment workloads: checkout APIs, subscription billing endpoints, payment webhook receivers, and multi-tenant SaaS platforms where each tenant's credentials must rotate independently.

If you run containers behind an Application Load Balancer, the same AWS WAF rules apply. Attach them to the load balancer instead of API Gateway. If you need mutual TLS or client certificate pinning (common in B2B payment networks), add API Gateway mutual TLS on top of what this guide shows.

## Related content
<a name="securing-payments-api-related-content"></a>

This guide builds on existing AWS content and extends it for payment-specific workloads:
+ [Easily protect your AWS CDK-defined infrastructure with AWS WAFv2](https://aws.amazon.com/blogs/devops/easily-protect-your-aws-cdk-defined-infrastructure-with-aws-wafv2/) covers the AWS CDK and AWS WAF pattern for general workloads. This guide adds a payments threat model, secrets rotation, a residual-risk analysis, and payment-specific AWS WAF rules (suspicious payloads and geo-blocking).
+ [Protect APIs with Amazon API Gateway and perimeter protection services](https://aws.amazon.com/blogs/security/protect-apis-with-amazon-api-gateway-and-perimeter-protection-services/) covers Amazon CloudFront, AWS WAF, AWS Shield, and API Gateway. This guide focuses on AWS CDK-native deployment, secrets rotation, and an analysis of what AWS WAF does not cover.
+ [Guidelines for Implementing AWS WAF](https://docs.aws.amazon.com/pdfs/whitepapers/latest/guidelines-for-implementing-aws-waf/guidelines-for-implementing-aws-waf.pdf) provides comprehensive AWS WAF guidance. This guide narrows the scope to a deployable payments stack with opinionated rule choices.