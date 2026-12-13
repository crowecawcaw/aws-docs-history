

# alb-waf-enabled

Checks if Web Application Firewall (WAF) is enabled on Application Load Balancers (ALBs). This rule is NON\_COMPLIANT if key: waf.enabled is set to false. 



**Identifier:** ALB\_WAF\_ENABLED

**Resource Types:** AWS::ElasticLoadBalancingV2::LoadBalancer

**Trigger type:** Configuration changes

**AWS Region:** All supported AWS regions except South America (Chile) Region

**Parameters:**

wafWebAclIds (Optional)Type: CSV  
Comma separated list of web ACL ID (for WAF) or web ACL ARN (for WAFV2) checking for ALB association

## AWS CloudFormation template
<a name="w2aac20c16c17b7c29c19"></a>

To create AWS Config managed rules with AWS CloudFormation templates, see [Creating AWS Config Managed Rules With AWS CloudFormation Templates](aws-config-managed-rules-cloudformation-templates.md).