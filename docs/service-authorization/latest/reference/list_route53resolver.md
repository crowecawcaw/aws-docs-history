

# Actions, resources, and condition keys for Amazon Route 53 Resolver

Amazon Route 53 Resolver (service prefix: `route53resolver`) provides the following service-specific operations, resources, actions, and condition keys for use in IAM permission policies.

References:
+ Learn how to [configure this service](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/).
+ View a list of the [API operations available for this service](https://docs.aws.amazon.com/Route53/latest/APIReference/).
+ Learn how to secure this service and its resources by [using IAM](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/auth-and-access-control.html) permission policies.
+ Automated tools and AI agents should use this service's [machine-readable authorization reference (JSON)](https://servicereference.us-east-1.amazonaws.com/v1/route53resolver/route53resolver.json) to retrieve structured authorization metadata.

**Topics**
+ [API operations defined by Amazon Route 53 Resolver](#list_route53resolver-operations)
+ [Actions defined by Amazon Route 53 Resolver](#list_route53resolver-actions-as-permissions)
+ [Permission-only actions for Amazon Route 53 Resolver](#list_route53resolver-permission-only-actions)
+ [Resource types defined by Amazon Route 53 Resolver](#list_route53resolver-resources-for-iam-policies)
+ [Condition keys for Amazon Route 53 Resolver](#list_route53resolver-policy-keys)

## API operations defined by Amazon Route 53 Resolver
<a name="list_route53resolver-operations"></a>

The following table maps API operations to the IAM actions they authorize. Only condition keys that have static values for the given API and action are listed; for the full set of condition keys supported by each action, see the [Actions table](#list_route53resolver-actions-as-permissions).




- **   AssociateFirewallRuleGroup  **
  - **IAM action:**  [route53resolver:AssociateFirewallRuleGroup](#list_route53resolver-action-AssociateFirewallRuleGroup)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [route53resolver:TagResource](#list_route53resolver-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   AssociateResolverEndpointIpAddress  **
  - **IAM action:**  [route53resolver:AssociateResolverEndpointIpAddress](#list_route53resolver-action-AssociateResolverEndpointIpAddress) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   AssociateResolverQueryLogConfig  **
  - **IAM action:**  [route53resolver:AssociateResolverQueryLogConfig](#list_route53resolver-action-AssociateResolverQueryLogConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   AssociateResolverRule  **
  - **IAM action:**  [route53resolver:AssociateResolverRule](#list_route53resolver-action-AssociateResolverRule) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   BatchCreateFirewallRule  **
  - **IAM action:**  [route53resolver:CreateFirewallRule](#list_route53resolver-action-CreateFirewallRule) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   BatchDeleteFirewallRule  **
  - **IAM action:**  [route53resolver:DeleteFirewallRule](#list_route53resolver-action-DeleteFirewallRule) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   BatchUpdateFirewallRule  **
  - **IAM action:**  [route53resolver:UpdateFirewallRule](#list_route53resolver-action-UpdateFirewallRule) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateFirewallDomainList  **
  - **IAM action:**  [route53resolver:CreateFirewallDomainList](#list_route53resolver-action-CreateFirewallDomainList)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [route53resolver:TagResource](#list_route53resolver-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateFirewallRule  **
  - **IAM action:**  [route53resolver:CreateFirewallRule](#list_route53resolver-action-CreateFirewallRule) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   CreateFirewallRuleGroup  **
  - **IAM action:**  [route53resolver:CreateFirewallRuleGroup](#list_route53resolver-action-CreateFirewallRuleGroup)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [route53resolver:TagResource](#list_route53resolver-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateOutpostResolver  **
  - **IAM action:**  [route53resolver:CreateOutpostResolver](#list_route53resolver-action-CreateOutpostResolver)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [route53resolver:TagResource](#list_route53resolver-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateResolverEndpoint  **
  - **IAM action:**  [route53resolver:CreateResolverEndpoint](#list_route53resolver-action-CreateResolverEndpoint)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [route53resolver:TagResource](#list_route53resolver-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateResolverQueryLogConfig  **
  - **IAM action:**  [route53resolver:CreateResolverQueryLogConfig](#list_route53resolver-action-CreateResolverQueryLogConfig)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [route53resolver:TagResource](#list_route53resolver-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   CreateResolverRule  **
  - **IAM action:**  [route53resolver:CreateResolverRule](#list_route53resolver-action-CreateResolverRule)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [route53resolver:TagResource](#list_route53resolver-action-TagResource)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Tagging, Write

- **   DeleteFirewallDomainList  **
  - **IAM action:**  [route53resolver:DeleteFirewallDomainList](#list_route53resolver-action-DeleteFirewallDomainList) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteFirewallRule  **
  - **IAM action:**  [route53resolver:DeleteFirewallRule](#list_route53resolver-action-DeleteFirewallRule) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteFirewallRuleGroup  **
  - **IAM action:**  [route53resolver:DeleteFirewallRuleGroup](#list_route53resolver-action-DeleteFirewallRuleGroup) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteOutpostResolver  **
  - **IAM action:**  [route53resolver:DeleteOutpostResolver](#list_route53resolver-action-DeleteOutpostResolver) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteResolverEndpoint  **
  - **IAM action:**  [route53resolver:DeleteResolverEndpoint](#list_route53resolver-action-DeleteResolverEndpoint) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteResolverQueryLogConfig  **
  - **IAM action:**  [route53resolver:DeleteResolverQueryLogConfig](#list_route53resolver-action-DeleteResolverQueryLogConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DeleteResolverRule  **
  - **IAM action:**  [route53resolver:DeleteResolverRule](#list_route53resolver-action-DeleteResolverRule) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DisassociateFirewallRuleGroup  **
  - **IAM action:**  [route53resolver:DisassociateFirewallRuleGroup](#list_route53resolver-action-DisassociateFirewallRuleGroup) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DisassociateResolverEndpointIpAddress  **
  - **IAM action:**  [route53resolver:DisassociateResolverEndpointIpAddress](#list_route53resolver-action-DisassociateResolverEndpointIpAddress) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DisassociateResolverQueryLogConfig  **
  - **IAM action:**  [route53resolver:DisassociateResolverQueryLogConfig](#list_route53resolver-action-DisassociateResolverQueryLogConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   DisassociateResolverRule  **
  - **IAM action:**  [route53resolver:DisassociateResolverRule](#list_route53resolver-action-DisassociateResolverRule) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   GetFirewallConfig  **
  - **IAM action:**  [route53resolver:GetFirewallConfig](#list_route53resolver-action-GetFirewallConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetFirewallDomainList  **
  - **IAM action:**  [route53resolver:GetFirewallDomainList](#list_route53resolver-action-GetFirewallDomainList) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetFirewallRuleGroup  **
  - **IAM action:**  [route53resolver:AssociateFirewallRuleGroupWithService](#list_route53resolver-action-AssociateFirewallRuleGroupWithService)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Write
  - **IAM action:**  [route53resolver:GetFirewallRuleGroup](#list_route53resolver-action-GetFirewallRuleGroup)  / **Condition key:**  / **Possible value(s):**  / **Access level:** Read

- **   GetFirewallRuleGroupAssociation  **
  - **IAM action:**  [route53resolver:GetFirewallRuleGroupAssociation](#list_route53resolver-action-GetFirewallRuleGroupAssociation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetFirewallRuleGroupPolicy  **
  - **IAM action:**  [route53resolver:GetFirewallRuleGroupPolicy](#list_route53resolver-action-GetFirewallRuleGroupPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetOutpostResolver  **
  - **IAM action:**  [route53resolver:GetOutpostResolver](#list_route53resolver-action-GetOutpostResolver) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResolverConfig  **
  - **IAM action:**  [route53resolver:GetResolverConfig](#list_route53resolver-action-GetResolverConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResolverDnssecConfig  **
  - **IAM action:**  [route53resolver:GetResolverDnssecConfig](#list_route53resolver-action-GetResolverDnssecConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResolverEndpoint  **
  - **IAM action:**  [route53resolver:GetResolverEndpoint](#list_route53resolver-action-GetResolverEndpoint) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResolverQueryLogConfig  **
  - **IAM action:**  [route53resolver:GetResolverQueryLogConfig](#list_route53resolver-action-GetResolverQueryLogConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResolverQueryLogConfigAssociation  **
  - **IAM action:**  [route53resolver:GetResolverQueryLogConfigAssociation](#list_route53resolver-action-GetResolverQueryLogConfigAssociation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResolverQueryLogConfigPolicy  **
  - **IAM action:**  [route53resolver:GetResolverQueryLogConfigPolicy](#list_route53resolver-action-GetResolverQueryLogConfigPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResolverRule  **
  - **IAM action:**  [route53resolver:GetResolverRule](#list_route53resolver-action-GetResolverRule) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResolverRuleAssociation  **
  - **IAM action:**  [route53resolver:GetResolverRuleAssociation](#list_route53resolver-action-GetResolverRuleAssociation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   GetResolverRulePolicy  **
  - **IAM action:**  [route53resolver:GetResolverRulePolicy](#list_route53resolver-action-GetResolverRulePolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   ImportFirewallDomains  **
  - **IAM action:**  [route53resolver:ImportFirewallDomains](#list_route53resolver-action-ImportFirewallDomains) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   ListFirewallConfigs  **
  - **IAM action:**  [route53resolver:ListFirewallConfigs](#list_route53resolver-action-ListFirewallConfigs) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListFirewallDomainLists  **
  - **IAM action:**  [route53resolver:ListFirewallDomainLists](#list_route53resolver-action-ListFirewallDomainLists) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListFirewallDomains  **
  - **IAM action:**  [route53resolver:ListFirewallDomains](#list_route53resolver-action-ListFirewallDomains) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListFirewallRuleDomains  **
  - **IAM action:**  [route53resolver:ListFirewallRuleDomains](#list_route53resolver-action-ListFirewallRuleDomains) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListFirewallRuleGroupAssociations  **
  - **IAM action:**  [route53resolver:ListFirewallRuleGroupAssociations](#list_route53resolver-action-ListFirewallRuleGroupAssociations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListFirewallRuleGroups  **
  - **IAM action:**  [route53resolver:ListFirewallRuleGroups](#list_route53resolver-action-ListFirewallRuleGroups) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListFirewallRuleTypes  **
  - **IAM action:**  [route53resolver:ListFirewallRuleTypes](#list_route53resolver-action-ListFirewallRuleTypes) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListFirewallRules  **
  - **IAM action:**  [route53resolver:ListFirewallRules](#list_route53resolver-action-ListFirewallRules) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListOutpostResolvers  **
  - **IAM action:**  [route53resolver:ListOutpostResolvers](#list_route53resolver-action-ListOutpostResolvers) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResolverConfigs  **
  - **IAM action:**  [route53resolver:ListResolverConfigs](#list_route53resolver-action-ListResolverConfigs) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResolverDnssecConfigs  **
  - **IAM action:**  [route53resolver:ListResolverDnssecConfigs](#list_route53resolver-action-ListResolverDnssecConfigs) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResolverEndpointIpAddresses  **
  - **IAM action:**  [route53resolver:ListResolverEndpointIpAddresses](#list_route53resolver-action-ListResolverEndpointIpAddresses) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResolverEndpoints  **
  - **IAM action:**  [route53resolver:ListResolverEndpoints](#list_route53resolver-action-ListResolverEndpoints) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResolverQueryLogConfigAssociations  **
  - **IAM action:**  [route53resolver:ListResolverQueryLogConfigAssociations](#list_route53resolver-action-ListResolverQueryLogConfigAssociations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResolverQueryLogConfigs  **
  - **IAM action:**  [route53resolver:ListResolverQueryLogConfigs](#list_route53resolver-action-ListResolverQueryLogConfigs) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResolverRuleAssociations  **
  - **IAM action:**  [route53resolver:ListResolverRuleAssociations](#list_route53resolver-action-ListResolverRuleAssociations) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListResolverRules  **
  - **IAM action:**  [route53resolver:ListResolverRules](#list_route53resolver-action-ListResolverRules) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** List

- **   ListTagsForResource  **
  - **IAM action:**  [route53resolver:ListTagsForResource](#list_route53resolver-action-ListTagsForResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Read

- **   PutFirewallRuleGroupPolicy  **
  - **IAM action:**  [route53resolver:PutFirewallRuleGroupPolicy](#list_route53resolver-action-PutFirewallRuleGroupPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   PutResolverQueryLogConfigPolicy  **
  - **IAM action:**  [route53resolver:PutResolverQueryLogConfigPolicy](#list_route53resolver-action-PutResolverQueryLogConfigPolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   PutResolverRulePolicy  **
  - **IAM action:**  [route53resolver:PutResolverRulePolicy](#list_route53resolver-action-PutResolverRulePolicy) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Permissions management, Write

- **   TagResource  **
  - **IAM action:**  [route53resolver:TagResource](#list_route53resolver-action-TagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UntagResource  **
  - **IAM action:**  [route53resolver:UntagResource](#list_route53resolver-action-UntagResource) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Tagging, Write

- **   UpdateFirewallConfig  **
  - **IAM action:**  [route53resolver:UpdateFirewallConfig](#list_route53resolver-action-UpdateFirewallConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateFirewallDomains  **
  - **IAM action:**  [route53resolver:UpdateFirewallDomains](#list_route53resolver-action-UpdateFirewallDomains) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateFirewallRule  **
  - **IAM action:**  [route53resolver:UpdateFirewallRule](#list_route53resolver-action-UpdateFirewallRule) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateFirewallRuleGroupAssociation  **
  - **IAM action:**  [route53resolver:UpdateFirewallRuleGroupAssociation](#list_route53resolver-action-UpdateFirewallRuleGroupAssociation) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateOutpostResolver  **
  - **IAM action:**  [route53resolver:UpdateOutpostResolver](#list_route53resolver-action-UpdateOutpostResolver) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateResolverConfig  **
  - **IAM action:**  [route53resolver:UpdateResolverConfig](#list_route53resolver-action-UpdateResolverConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateResolverDnssecConfig  **
  - **IAM action:**  [route53resolver:UpdateResolverDnssecConfig](#list_route53resolver-action-UpdateResolverDnssecConfig) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateResolverEndpoint  **
  - **IAM action:**  [route53resolver:UpdateResolverEndpoint](#list_route53resolver-action-UpdateResolverEndpoint) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write

- **   UpdateResolverRule  **
  - **IAM action:**  [route53resolver:UpdateResolverRule](#list_route53resolver-action-UpdateResolverRule) 
  - **Condition key:** 
  - **Possible value(s):** 
  - **Access level:** Write



## Actions defined by Amazon Route 53 Resolver
<a name="list_route53resolver-actions-as-permissions"></a>

You can specify the following actions in the `Action` element of an IAM policy statement. For each action, the table lists the resource types and condition keys supported by that action. Use policies to grant permissions to perform an operation in AWS. When you use an action in a policy, you usually allow or deny access to the API operation or CLI command with the same name. However, in some cases, a single action controls access to more than one operation. Alternatively, some operations require several different actions.




- **   [AssociateFirewallRuleGroup](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_AssociateFirewallRuleGroup.html)  **
  - **Description:** Grants permission to associate an Amazon VPC with a specified firewall rule group
  - **Resource types (\*required):** [firewall-rule-group-association\*](#list_route53resolver-resource-firewall-rule-group-association)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Access level:** Write

- **   [AssociateResolverEndpointIpAddress](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_AssociateResolverEndpointIpAddress.html)  **
  - **Description:** Grants permission to associate a specified IP address with a Resolver endpoint. This is an IP address that DNS queries pass through on the way to your network (outbound) or your VPCs (inbound)
  - **Resource types (\*required):** [resolver-endpoint\*](#list_route53resolver-resource-resolver-endpoint)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [AssociateResolverQueryLogConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_AssociateResolverQueryLogConfig.html)  **
  - **Description:** Grants permission to associate an Amazon VPC with a specified query logging configuration
  - **Resource types (\*required):** [resolver-query-log-config\*](#list_route53resolver-resource-resolver-query-log-config)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [AssociateResolverRule](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_AssociateResolverRule.html)  **
  - **Description:** Grants permission to associate a specified Resolver rule with a specified VPC
  - **Resource types (\*required):** [resolver-rule\*](#list_route53resolver-resource-resolver-rule)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateFirewallDomainList](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_CreateFirewallDomainList.html)  **
  - **Description:** Grants permission to create a Firewall domain list
  - **Resource types (\*required):** [firewall-domain-list\*](#list_route53resolver-resource-firewall-domain-list)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Access level:** Write

- **   [CreateFirewallRule](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_CreateFirewallRule.html)  **
  - **Description:** Grants permission to create a Firewall rule within a Firewall rule group
  - **Resource types (\*required):** [firewall-domain-list\*](#list_route53resolver-resource-firewall-domain-list) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [firewall-rule-group\*](#list_route53resolver-resource-firewall-rule-group) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [CreateFirewallRuleGroup](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_CreateFirewallRuleGroup.html)  **
  - **Description:** Grants permission to create a Firewall rule group
  - **Resource types (\*required):** [firewall-rule-group\*](#list_route53resolver-resource-firewall-rule-group)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Access level:** Write

- **   [CreateOutpostResolver](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_CreateOutpostResolver.html)  **
  - **Description:** Grants permission to create a Route 53 Resolver on Outposts
  - **Resource types (\*required):** [outpost-resolver\*](#list_route53resolver-resource-outpost-resolver)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Access level:** Write

- **   [CreateResolverEndpoint](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_CreateResolverEndpoint.html)  **
  - **Description:** Grants permission to create a Resolver endpoint. There are two types of Resolver endpoints, inbound and outbound
  - **Resource types (\*required):** [resolver-endpoint\*](#list_route53resolver-resource-resolver-endpoint)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Access level:** Write

- **   [CreateResolverQueryLogConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_CreateResolverQueryLogConfig.html)  **
  - **Description:** Grants permission to create a Resolver query logging configuration, which defines where you want Resolver to save DNS query logs that originate in your VPCs
  - **Resource types (\*required):** [resolver-query-log-config\*](#list_route53resolver-resource-resolver-query-log-config)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Access level:** Write

- **   [CreateResolverRule](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_CreateResolverRule.html)  **
  - **Description:** Grants permission to define how to route queries originating from your VPC out of the VPC
  - **Resource types (\*required):** [resolver-rule\*](#list_route53resolver-resource-resolver-rule)
  - **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Access level:** Write

- **   [DeleteFirewallDomainList](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_DeleteFirewallDomainList.html)  **
  - **Description:** Grants permission to delete a Firewall domain list
  - **Resource types (\*required):** [firewall-domain-list\*](#list_route53resolver-resource-firewall-domain-list)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteFirewallRule](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_DeleteFirewallRule.html)  **
  - **Description:** Grants permission to delete a Firewall rule within a Firewall rule group
  - **Resource types (\*required):** [firewall-domain-list\*](#list_route53resolver-resource-firewall-domain-list) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [firewall-rule-group\*](#list_route53resolver-resource-firewall-rule-group) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteFirewallRuleGroup](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_DeleteFirewallRuleGroup.html)  **
  - **Description:** Grants permission to delete a Firewall rule group
  - **Resource types (\*required):** [firewall-rule-group\*](#list_route53resolver-resource-firewall-rule-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteOutpostResolver](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_DeleteOutpostResolver.html)  **
  - **Description:** Grants permission to delete a Route 53 Resolver on Outposts
  - **Resource types (\*required):** [outpost-resolver\*](#list_route53resolver-resource-outpost-resolver)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteResolverEndpoint](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_DeleteResolverEndpoint.html)  **
  - **Description:** Grants permission to delete a Resolver endpoint. The effect of deleting a Resolver endpoint depends on whether it's an inbound or an outbound endpoint
  - **Resource types (\*required):** [resolver-endpoint\*](#list_route53resolver-resource-resolver-endpoint)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteResolverQueryLogConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_DeleteResolverQueryLogConfig.html)  **
  - **Description:** Grants permission to delete a Resolver query logging configuration
  - **Resource types (\*required):** [resolver-query-log-config\*](#list_route53resolver-resource-resolver-query-log-config)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DeleteResolverRule](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_DeleteResolverRule.html)  **
  - **Description:** Grants permission to delete a Resolver rule
  - **Resource types (\*required):** [resolver-rule\*](#list_route53resolver-resource-resolver-rule)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DisassociateFirewallRuleGroup](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_DisassociateFirewallRuleGroup.html)  **
  - **Description:** Grants permission to remove the association between a specified Firewall rule group and a specified VPC
  - **Resource types (\*required):** [firewall-rule-group-association\*](#list_route53resolver-resource-firewall-rule-group-association)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DisassociateResolverEndpointIpAddress](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_DisassociateResolverEndpointIpAddress.html)  **
  - **Description:** Grants permission to remove a specified IP address from a Resolver endpoint. This is an IP address that DNS queries pass through on the way to your network (outbound) or your VPCs (inbound)
  - **Resource types (\*required):** [resolver-endpoint\*](#list_route53resolver-resource-resolver-endpoint)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DisassociateResolverQueryLogConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_DisassociateResolverQueryLogConfig.html)  **
  - **Description:** Grants permission to remove the association between a specified Resolver query logging configuration and a specified VPC
  - **Resource types (\*required):** [resolver-query-log-config\*](#list_route53resolver-resource-resolver-query-log-config)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [DisassociateResolverRule](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_DisassociateResolverRule.html)  **
  - **Description:** Grants permission to remove the association between a specified Resolver rule and a specified VPC
  - **Resource types (\*required):** [resolver-rule\*](#list_route53resolver-resource-resolver-rule)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [GetFirewallConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetFirewallConfig.html)  **
  - **Description:** Grants permission to get information about a specified Firewall config
  - **Resource types (\*required):** [firewall-config\*](#list_route53resolver-resource-firewall-config)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetFirewallDomainList](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetFirewallDomainList.html)  **
  - **Description:** Grants permission to get information about a specified Firewall domain list
  - **Resource types (\*required):** [firewall-domain-list\*](#list_route53resolver-resource-firewall-domain-list)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetFirewallRuleGroup](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetFirewallRuleGroup.html)  **
  - **Description:** Grants permission to get information about a specified Firewall rule group
  - **Resource types (\*required):** [firewall-rule-group\*](#list_route53resolver-resource-firewall-rule-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetFirewallRuleGroupAssociation](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetFirewallRuleGroupAssociation.html)  **
  - **Description:** Grants permission to get information about an association between a specified Firewall rule group and a VPC
  - **Resource types (\*required):** [firewall-rule-group-association\*](#list_route53resolver-resource-firewall-rule-group-association)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetFirewallRuleGroupPolicy](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetFirewallRuleGroupPolicy.html)  **
  - **Description:** Grants permission to get information about a specified Firewall rule group policy, which specifies the Firewall rule group operations and resources that you want to allow another AWS account to use
  - **Resource types (\*required):** [firewall-rule-group\*](#list_route53resolver-resource-firewall-rule-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetOutpostResolver](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetOutpostResolver.html)  **
  - **Description:** Grants permission to get information about a specified Route 53 Resolver on Outposts
  - **Resource types (\*required):** [outpost-resolver\*](#list_route53resolver-resource-outpost-resolver)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetResolverConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetResolverConfig.html)  **
  - **Description:** Grants permission to get the Resolver Config status within the specified resource
  - **Resource types (\*required):** [resolver-config\*](#list_route53resolver-resource-resolver-config)
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetResolverDnssecConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetResolverDnssecConfig.html)  **
  - **Description:** Grants permission to get the DNSSEC validation support status for DNS queries within the specified resource
  - **Resource types (\*required):** [resolver-dnssec-config\*](#list_route53resolver-resource-resolver-dnssec-config)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetResolverEndpoint](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetResolverEndpoint.html)  **
  - **Description:** Grants permission to get information about a specified Resolver endpoint, such as whether it's an inbound or an outbound endpoint, and the IP addresses in your VPC that DNS queries are forwarded to on the way into or out of your VPC
  - **Resource types (\*required):** [resolver-endpoint\*](#list_route53resolver-resource-resolver-endpoint)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetResolverQueryLogConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetResolverQueryLogConfig.html)  **
  - **Description:** Grants permission to get information about a specified Resolver query logging configuration, such as the number of VPCs that the configuration is logging queries for and the location that logs are sent to
  - **Resource types (\*required):** [resolver-query-log-config\*](#list_route53resolver-resource-resolver-query-log-config)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetResolverQueryLogConfigAssociation](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetResolverQueryLogConfigAssociation.html)  **
  - **Description:** Grants permission to get information about a specified association between a Resolver query logging configuration and an Amazon VPC. When you associate a VPC with a query logging configuration, Resolver logs DNS queries that originate in that VPC
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** Read

- **   [GetResolverQueryLogConfigPolicy](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetResolverQueryLogConfigPolicy.html)  **
  - **Description:** Grants permission to get information about a specified Resolver query logging policy, which specifies the Resolver query logging operations and resources that you want to allow another AWS account to use
  - **Resource types (\*required):** [resolver-query-log-config\*](#list_route53resolver-resource-resolver-query-log-config)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetResolverRule](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetResolverRule.html)  **
  - **Description:** Grants permission to get information about a specified Resolver rule, such as the domain name that the rule forwards DNS queries for and the IP address that queries are forwarded to
  - **Resource types (\*required):** [autodefined-rule](#list_route53resolver-resource-autodefined-rule) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [resolver-rule](#list_route53resolver-resource-resolver-rule) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetResolverRuleAssociation](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetResolverRuleAssociation.html)  **
  - **Description:** Grants permission to get information about an association between a specified Resolver rule and a VPC
  - **Resource types (\*required):** [autodefined-rule](#list_route53resolver-resource-autodefined-rule) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [resolver-rule](#list_route53resolver-resource-resolver-rule) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [GetResolverRulePolicy](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_GetResolverRulePolicy.html)  **
  - **Description:** Grants permission to get information about a Resolver rule policy, which specifies the Resolver operations and resources that you want to allow another AWS account to use
  - **Resource types (\*required):** [resolver-rule\*](#list_route53resolver-resource-resolver-rule)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [ImportFirewallDomains](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ImportFirewallDomains.html)  **
  - **Description:** Grants permission to add, remove or replace Firewall domains in a Firewall domain list
  - **Resource types (\*required):** [firewall-domain-list\*](#list_route53resolver-resource-firewall-domain-list)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [ListFirewallConfigs](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListFirewallConfigs.html)  **
  - **Description:** Grants permission to list all the Firewall config that current AWS account is able to check
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListFirewallDomainLists](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListFirewallDomainLists.html)  **
  - **Description:** Grants permission to list all the Firewall domain list that current AWS account is able to use
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListFirewallDomains](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListFirewallDomains.html)  **
  - **Description:** Grants permission to list all the Firewall domain under a specified Firewall domain list
  - **Resource types (\*required):** [firewall-domain-list\*](#list_route53resolver-resource-firewall-domain-list)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListFirewallRuleDomains](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListFirewallRuleDomains.html)  **
  - **Description:** Grants permission to list the domains of a specified Firewall rule in a Firewall rule group, including the domains suggested for an AutoAllowlist Firewall rule
  - **Resource types (\*required):** [firewall-rule-group\*](#list_route53resolver-resource-firewall-rule-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListFirewallRuleGroupAssociations](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListFirewallRuleGroupAssociations.html)  **
  - **Description:** Grants permission to list information about associations between Amazon VPCs and Firewall rule group
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListFirewallRuleGroups](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListFirewallRuleGroups.html)  **
  - **Description:** Grants permission to list all the Firewall rule group that current AWS account is able to use
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListFirewallRuleTypes](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListFirewallRuleTypes.html)  **
  - **Description:** Grants permission to list the types of Firewall rules that are available for use, including firewall advanced content category
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListFirewallRules](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListFirewallRules.html)  **
  - **Description:** Grants permission to list all the Firewall rule under a specified Firewall rule group
  - **Resource types (\*required):** [firewall-rule-group\*](#list_route53resolver-resource-firewall-rule-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListOutpostResolvers](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListOutpostResolvers.html)  **
  - **Description:** Grants permission to list all instances of Route 53 Resolver on Outposts that were created using the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListResolverConfigs](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListResolverConfigs.html)  **
  - **Description:** Grants permission to list Resolver Config statuses
  - **Resource types (\*required):** [resolver-config\*](#list_route53resolver-resource-resolver-config)
  - **Condition keys:**  
  - **Access level:** List

- **   [ListResolverDnssecConfigs](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListResolverDnssecConfigs.html)  **
  - **Description:** Grants permission to list the DNSSEC validation support status for DNS queries
  - **Resource types (\*required):** [resolver-dnssec-config\*](#list_route53resolver-resource-resolver-dnssec-config)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListResolverEndpointIpAddresses](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListResolverEndpointIpAddresses.html)  **
  - **Description:** Grants permission to list the IP addresses that DNS queries pass through on the way to your network (outbound) or your VPCs (inbound) for a specified Resolver endpoint
  - **Resource types (\*required):** [resolver-endpoint\*](#list_route53resolver-resource-resolver-endpoint)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** List

- **   [ListResolverEndpoints](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListResolverEndpoints.html)  **
  - **Description:** Grants permission to list all the Resolver endpoints that were created using the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListResolverQueryLogConfigAssociations](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListResolverQueryLogConfigAssociations.html)  **
  - **Description:** Grants permission to list information about associations between Amazon VPCs and query logging configurations
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListResolverQueryLogConfigs](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListResolverQueryLogConfigs.html)  **
  - **Description:** Grants permission to list information about the specified query logging configurations, which define where you want Resolver to save DNS query logs and specify the VPCs that you want to log queries for
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListResolverRuleAssociations](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListResolverRuleAssociations.html)  **
  - **Description:** Grants permission to list the associations that were created between Resolver rules and VPCs using the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListResolverRules](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListResolverRules.html)  **
  - **Description:** Grants permission to list the Resolver rules that were created using the current AWS account
  - **Resource types (\*required):** 
  - **Condition keys:**  
  - **Access level:** List

- **   [ListTagsForResource](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_ListTagsForResource.html)  **
  - **Description:** Grants permission to list the tags that you associated with the specified resource
  - **Resource types (\*required):** [firewall-domain-list](#list_route53resolver-resource-firewall-domain-list) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [firewall-rule-group](#list_route53resolver-resource-firewall-rule-group) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [firewall-rule-group-association](#list_route53resolver-resource-firewall-rule-group-association) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [outpost-resolver](#list_route53resolver-resource-outpost-resolver) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [resolver-endpoint](#list_route53resolver-resource-resolver-endpoint) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [resolver-query-log-config](#list_route53resolver-resource-resolver-query-log-config) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [resolver-rule](#list_route53resolver-resource-resolver-rule) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Read

- **   [PutFirewallRuleGroupPolicy](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_PutFirewallRuleGroupPolicy.html)  **
  - **Description:** Grants permission to specify an AWS account that you want to share a Firewall rule group with, the Firewall rule group that you want to share, and the operations that you want the account to be able to perform on the configuration
  - **Resource types (\*required):** [firewall-rule-group\*](#list_route53resolver-resource-firewall-rule-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [PutResolverQueryLogConfigPolicy](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_PutResolverQueryLogConfigPolicy.html)  **
  - **Description:** Grants permission to specify an AWS account that you want to share a query logging configuration with, the query logging configuration that you want to share, and the operations that you want the account to be able to perform on the configuration
  - **Resource types (\*required):** [resolver-query-log-config\*](#list_route53resolver-resource-resolver-query-log-config)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [PutResolverRulePolicy](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_PutResolverRulePolicy.html)  **
  - **Description:** Grants permission to specify an AWS account that you want to share rules with, the Resolver rules that you want to share, and the operations that you want the account to be able to perform on those rules
  - **Resource types (\*required):** [resolver-rule\*](#list_route53resolver-resource-resolver-rule)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Permissions management, Write

- **   [TagResource](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_TagResource.html)  **
  - **Description:** Grants permission to add one or more tags to a specified resource
  - **Resource types (\*required):** [firewall-config](#list_route53resolver-resource-firewall-config) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [firewall-domain-list](#list_route53resolver-resource-firewall-domain-list) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [firewall-rule-group](#list_route53resolver-resource-firewall-rule-group) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [firewall-rule-group-association](#list_route53resolver-resource-firewall-rule-group-association) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [outpost-resolver](#list_route53resolver-resource-outpost-resolver) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [resolver-dnssec-config](#list_route53resolver-resource-resolver-dnssec-config) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [resolver-endpoint](#list_route53resolver-resource-resolver-endpoint) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [resolver-query-log-config](#list_route53resolver-resource-resolver-query-log-config) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [resolver-rule](#list_route53resolver-resource-resolver-rule) / **Condition keys:** [aws:RequestTag/${TagKey}](#list_route53resolver-aws_RequestTag___TagKey_)<br />[aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UntagResource](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_UntagResource.html)  **
  - **Description:** Grants permission to remove one or more tags from a specified resource
  - **Resource types (\*required):** [firewall-config](#list_route53resolver-resource-firewall-config) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [firewall-domain-list](#list_route53resolver-resource-firewall-domain-list) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [firewall-rule-group](#list_route53resolver-resource-firewall-rule-group) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [firewall-rule-group-association](#list_route53resolver-resource-firewall-rule-group-association) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [outpost-resolver](#list_route53resolver-resource-outpost-resolver) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [resolver-dnssec-config](#list_route53resolver-resource-resolver-dnssec-config) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [resolver-endpoint](#list_route53resolver-resource-resolver-endpoint) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [resolver-query-log-config](#list_route53resolver-resource-resolver-query-log-config) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Resource types (\*required):** [resolver-rule](#list_route53resolver-resource-resolver-rule) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)<br />[aws:TagKeys](#list_route53resolver-aws_TagKeys)
  - **Access level:** Tagging, Write

- **   [UpdateFirewallConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_UpdateFirewallConfig.html)  **
  - **Description:** Grants permission to update selected settings for an Firewall config
  - **Resource types (\*required):** [firewall-config\*](#list_route53resolver-resource-firewall-config)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateFirewallDomains](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_UpdateFirewallDomains.html)  **
  - **Description:** Grants permission to add, remove or replace Firewall domains in a Firewall domain list
  - **Resource types (\*required):** [firewall-domain-list\*](#list_route53resolver-resource-firewall-domain-list)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateFirewallRule](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_UpdateFirewallRule.html)  **
  - **Description:** Grants permission to update selected settings for an Firewall rule in a Firewall rule group
  - **Resource types (\*required):** [firewall-domain-list\*](#list_route53resolver-resource-firewall-domain-list) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Resource types (\*required):** [firewall-rule-group\*](#list_route53resolver-resource-firewall-rule-group) / **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateFirewallRuleGroupAssociation](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_UpdateFirewallRuleGroupAssociation.html)  **
  - **Description:** Grants permission to update selected settings for an Firewall rule group association
  - **Resource types (\*required):** [firewall-rule-group-association\*](#list_route53resolver-resource-firewall-rule-group-association)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateOutpostResolver](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_UpdateOutpostResolver.html)  **
  - **Description:** Grants permission to update seletected settings for a specified Route 53 Resolver on Outposts
  - **Resource types (\*required):** [outpost-resolver\*](#list_route53resolver-resource-outpost-resolver)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateResolverConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_UpdateResolverConfig.html)  **
  - **Description:** Grants permission to update the Resolver Config status within the specified resource
  - **Resource types (\*required):** [resolver-config\*](#list_route53resolver-resource-resolver-config)
  - **Condition keys:**  
  - **Access level:** Write

- **   [UpdateResolverDnssecConfig](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_UpdateResolverDnssecConfig.html)  **
  - **Description:** Grants permission to update the DNSSEC validation support status for DNS queries within the specified resource
  - **Resource types (\*required):** [resolver-dnssec-config\*](#list_route53resolver-resource-resolver-dnssec-config)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateResolverEndpoint](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_UpdateResolverEndpoint.html)  **
  - **Description:** Grants permission to update selected settings for an inbound or an outbound Resolver endpoint
  - **Resource types (\*required):** [resolver-endpoint\*](#list_route53resolver-resource-resolver-endpoint)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write

- **   [UpdateResolverRule](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53resolver_UpdateResolverRule.html)  **
  - **Description:** Grants permission to update settings for a specified Resolver rule
  - **Resource types (\*required):** [resolver-rule\*](#list_route53resolver-resource-resolver-rule)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Permission-only actions for Amazon Route 53 Resolver
<a name="list_route53resolver-permission-only-actions"></a>

The following actions are defined by Amazon Route 53 Resolver but are not directly invocable through any API operation. They can only be used in IAM policy statements to grant or deny permissions.




- **   [AssociateFirewallRuleGroupWithService](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall-resolved-ip-validation.html)  **
  - **Description:** Grants permission to associate a Firewall rule group with other AWS services, such as Network Firewall
  - **Resource types (\*required):** [firewall-rule-group\*](#list_route53resolver-resource-firewall-rule-group)
  - **Condition keys:** [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_)
  - **Access level:** Write



## Resource types defined by Amazon Route 53 Resolver
<a name="list_route53resolver-resources-for-iam-policies"></a>

The following resource types are defined by this service and can be used in the `Resource` element of IAM permission policy statements.



| Resource types | ARN | Condition keys | 
| --- | --- | --- | 
|  [autodefined-rule](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-overview.html#access-control-resources)  | arn:${Partition}:route53resolver:${Region}:${Account}:autodefined-rule/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_) | 
|  [firewall-config](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-overview.html#access-control-resources)  | arn:${Partition}:route53resolver:${Region}:${Account}:firewall-config/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_) | 
|  [firewall-domain-list](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-overview.html#access-control-resources)  | arn:${Partition}:route53resolver:${Region}:${Account}:firewall-domain-list/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_) | 
|  [firewall-rule-group](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-overview.html#access-control-resources)  | arn:${Partition}:route53resolver:${Region}:${Account}:firewall-rule-group/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_) | 
|  [firewall-rule-group-association](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-overview.html#access-control-resources)  | arn:${Partition}:route53resolver:${Region}:${Account}:firewall-rule-group-association/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_) | 
|  [outpost-resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-overview.html#access-control-resources)  | arn:${Partition}:route53resolver:${Region}:${Account}:outpost-resolver/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_) | 
|  [resolver-config](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-overview.html#access-control-resources)  | arn:${Partition}:route53resolver:${Region}:${Account}:resolver-config/${ResourceId} |   | 
|  [resolver-dnssec-config](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-overview.html#access-control-resources)  | arn:${Partition}:route53resolver:${Region}:${Account}:resolver-dnssec-config/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_) | 
|  [resolver-endpoint](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-overview.html#access-control-resources)  | arn:${Partition}:route53resolver:${Region}:${Account}:resolver-endpoint/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_) | 
|  [resolver-query-log-config](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-overview.html#access-control-resources)  | arn:${Partition}:route53resolver:${Region}:${Account}:resolver-query-log-config/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_) | 
|  [resolver-rule](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-overview.html#access-control-resources)  | arn:${Partition}:route53resolver:${Region}:${Account}:resolver-rule/${ResourceId} | [aws:ResourceTag/${TagKey}](#list_route53resolver-aws_ResourceTag___TagKey_) | 

## Condition keys for Amazon Route 53 Resolver
<a name="list_route53resolver-policy-keys"></a>

Amazon Route 53 Resolver defines the following condition keys that can be used in the `Condition` element of an IAM policy.



| Condition keys | Description | Type | 
| --- | --- | --- | 
|   [aws:RequestTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)  | Filters access by the presence of tag key-value pairs in the request | String | 
|   [aws:ResourceTag/${TagKey}](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourcetag)  | Filters access by the presence of tag key-value pairs attached to the resource | String | 
|   [aws:TagKeys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-tagkeys)  | Filters access by the presence of tag keys in the request | ArrayOfString | 