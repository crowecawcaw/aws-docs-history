

# Conclusion and next steps

By combining AWS WAF, AWS Secrets Manager rotation, and Amazon API Gateway, wired together with the AWS CDK, you get defense in depth for a payments API without managing servers, certificates, or manual credential rotation. AWS WAF stops attacks before they reach compute, and secrets rotate on a schedule you control.

At moderate traffic the running cost is low. See the current pricing for [AWS WAF](https://aws.amazon.com/waf/pricing/), [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/pricing/), and [Amazon API Gateway](https://aws.amazon.com/api-gateway/pricing/).

**Note**  
This architecture addresses several technical controls (encryption in transit, automated credential rotation, and request-level filtering) but does not, by itself, achieve PCI DSS or SOC 2 compliance. Compliance programs also require organizational controls, such as access policies, logging and evidence retention, vulnerability management, and formal assessments by a Qualified Security Assessor (QSA) or auditor. Use this stack as a strong infrastructure foundation and pair it with the [PCI DSS Scoping and Segmentation on AWS](https://docs.aws.amazon.com/whitepapers/latest/pci-dss-scoping-segmentation/pci-dss-scoping-segmentation.html) whitepaper to understand the remaining requirements.

**Topics**
+ [Next steps](#securing-payments-api-next-steps)

## Next steps
<a name="securing-payments-api-next-steps"></a>
+ Implement the real `setSecret` and `testSecret` steps against Amazon RDS.
+ Add AWS WAF logging to Amazon S3 for audit trails and compliance evidence.
+ Set up CloudWatch alarms on `BlockedRequests` metrics.
+ Add a custom domain with ACM (through CloudFront or an API Gateway Regional custom domain).
+ Extend with AWS Shield Advanced for DDoS cost protection on the API.