

# Protect the API with AWS WAF

To protect a payments API with AWS WAF, attach a web ACL to the Amazon API Gateway stage with five layered rules: the AWS Managed Rules Common Rule Set, the SQL injection (SQLi) Rule Set, a rate-based rule, a suspicious-payload byte-match rule, and a geo-restriction rule. The web ACL (called a protection pack in the new AWS WAF console) attaches directly to the API Gateway stage with scope `REGIONAL`, so it deploys in the same Region and the same AWS CDK stack as everything else, with no cross-Region setup.

The following AWS CDK snippet creates the web ACL with its five rules and associates it with the API Gateway stage.

```javascript
const webAcl = new wafv2.CfnWebACL(this, "PaymentsWaf", {
  defaultAction: { allow: {} },
  scope: "REGIONAL",
  visibilityConfig: {
    cloudWatchMetricsEnabled: true,
    metricName: "PaymentsWaf",
    sampledRequestsEnabled: true,
  },
  rules: [
    // 1. AWS Managed Rules - Common Rule Set (XSS, path traversal)
    { name: "AWSManagedRulesCommonRuleSet", priority: 1,
      overrideAction: { none: {} },
      statement: { managedRuleGroupStatement: {
        vendorName: "AWS", name: "AWSManagedRulesCommonRuleSet" } },
      visibilityConfig: { ... } },

    // 2. SQL Injection protection
    { name: "AWSManagedRulesSQLiRuleSet", priority: 2,
      overrideAction: { none: {} },
      statement: { managedRuleGroupStatement: {
        vendorName: "AWS", name: "AWSManagedRulesSQLiRuleSet" } },
      visibilityConfig: { ... } },

    // 3. Rate limiting - 1000 requests per 5 min per IP
    { name: "RateLimitRule", priority: 3,
      action: { block: {} },
      statement: { rateBasedStatement: { limit: 1000, aggregateKeyType: "IP" } },
      visibilityConfig: { ... } },

    // 4. Block suspicious payment payloads
    { name: "BlockSuspiciousPayloads", priority: 4,
      action: { block: {} },
      statement: { byteMatchStatement: {
        searchString: "4111111111111111",
        fieldToMatch: { body: {} },
        textTransformations: [{ priority: 0, type: "NONE" }],
        positionalConstraint: "CONTAINS" } },
      visibilityConfig: { ... } },

    // 5. Geo-restriction - allow only target markets
    { name: "GeoBlockRule", priority: 5,
      action: { block: {} },
      statement: { notStatement: { statement: {
        geoMatchStatement: { countryCodes: ["US","CA","GB","DE","FR","AU"] } } } },
      visibilityConfig: { ... } },
  ],
});

// Attach to API Gateway stage
new wafv2.CfnWebACLAssociation(this, "WafAssociation", {
  resourceArn: api.deploymentStage.stageArn,
  webAclArn: webAcl.attrArn,
});
```

**Note**  
The `BlockSuspiciousPayloads` rule matches a single well-known test primary account number (PAN), `4111111111111111`, to illustrate the technique. In production, replace it with a regular expression rule or a broader byte-match set that covers multiple test PANs, bank identification number (BIN) ranges associated with fraud, and patterns specific to your payment processor. Consider pairing it with AWS WAF Fraud Control (Account Takeover Prevention) or a custom rule group maintained by your fraud operations team that can be updated without redeploying the stack.

**Topics**
+ [Why these five rules matter for payments](#securing-payments-api-waf-why)
+ [What this stack does not do: layered defense and residual risk](#securing-payments-api-residual-risk)

## Why these five rules matter for payments
<a name="securing-payments-api-waf-why"></a>


| Rule | Threat it addresses | Payments context | 
| --- | --- | --- | 
| Common Rule Set | OWASP Top 10 (cross-site scripting, path traversal, bad bots) | Baseline. Blocks the attacks that every API faces. | 
| SQLi Rule Set | SQL injection in queries and bodies | Protects transaction records from extraction. | 
| Rate limiting | Rapid-fire requests from a single IP address | Stops card-testing attacks. | 
| Suspicious payloads | Known test or fraud card patterns | Catches attackers probing with test PANs. | 
| Geo-blocking | Requests from outside the service area | Reduces exposure to high-fraud Regions. | 

All five rules emit Amazon CloudWatch metrics with sampled requests enabled, so you can monitor block rates and tune thresholds without redeploying.

## What this stack does not do: layered defense and residual risk
<a name="securing-payments-api-residual-risk"></a>

These five rules form a strong perimeter, but layered defense means being explicit about the layer boundaries. AWS WAF operates at the HTTP request layer: it inspects and filters requests before they reach your application. It does not understand your business logic, hold your data, or define your compliance scope. Under the shared responsibility model, everything below the request layer (including application authorization, data protection, and PCI scope decisions) remains yours to design. The following table states, rule by rule, the threat each rule addresses and the residual risk it leaves behind.


| \# | Rule | Threat it addresses | Residual risk it does not cover | 
| --- | --- | --- | --- | 
| 1 | AWS Managed Rules - Common Rule Set | Common exploits (injection, cross-site scripting, known bad patterns) | Zero-day and application-specific logic weaknesses; anything not matching a managed signature. Not a substitute for secure coding or SAST/DAST. | 
| 2 | AWS Managed Rules - SQLi Rule Set | SQL injection in queries, headers, and bodies | Injection variants not covered by the managed signature set; stored procedures or ORM queries that bypass input inspection. | 
| 3 | Rate-based rule | Volumetric abuse, brute-force, basic credential stuffing at volume | Low-and-slow attacks under the threshold; distributed attacks spread across many IP addresses; abuse from legitimate-looking traffic. | 
| 4 | Suspicious payloads (byte-match) | Known test or fraud card numbers in request bodies | Novel PANs or BIN ranges not in your match set; obfuscated or encoded card data that bypasses the text transformation. | 
| 5 | Geo-restriction | Traffic from outside your service area | Attacks from within allowed Regions; VPN or proxy-based evasion from blocked countries. | 

**Note**  
For login-protected payment flows, consider adding AWS WAF Fraud Control Account Takeover Prevention (ATP) and Account Creation Fraud Prevention (ACFP) as additional managed rule groups. These are paid add-ons that are not included in this stack.

Even with all five rules in place, the following classes of risk remain outside the AWS WAF boundary and must be handled by other layers:
+ **Business-logic fraud** — abuse of legitimate features by authenticated users, such as price manipulation, refund abuse, and promotion or coupon abuse. AWS WAF sees valid requests and passes them; this risk requires application-layer authorization and fraud analytics.
+ **Data protection and tokenization** — AWS WAF filters requests; it does not encrypt, tokenize, or de-scope sensitive data (for example, a PAN). Tokenization and encryption remain an application and data-store responsibility.
+ **PCI scope boundaries** — deploying AWS WAF does not by itself define or reduce your PCI DSS scope. Scope is determined by where cardholder data flows and is stored. AWS WAF is one control within that scope, not a boundary that removes systems from it.
+ **Identity and session integrity beyond login** — multi-factor authentication, session management, and step-up authentication live in your identity layer, not in AWS WAF.
+ **Detection and response** — AWS WAF blocks at the edge but does not investigate, correlate, or respond to incidents. That belongs to your logging, monitoring, and incident response processes (for example, AWS WAF logs to CloudWatch or Amazon Simple Storage Service (Amazon S3), analyzed downstream).

These five rules reduce the perimeter attack surface substantially, but layered defense depends on the application, identity, and data layers behind them owning the risks that AWS WAF cannot see.