

# Control the discovery and use of AMIs in Amazon EC2 with Allowed AMIs

To control the discovery and use of Amazon Machine Images (AMIs) by users in your AWS account, you can use the *Allowed AMIs* feature. You specify criteria that AMIs must meet to be visible and available within your account. When the criteria are enabled, users launching instances will only see and have access to AMIs that comply with the specified criteria. For example, you can specify a list of trusted AMI providers as the criteria, and only AMIs from these providers will be visible and available for use.

Before enabling the Allowed AMIs settings, you can enable *audit mode* to preview which AMIs will or won't be visible and available for use. This lets you refine the criteria as needed to ensure that only the intended AMIs are visible and available to users in your account. Additionally, use the [describe-instance-image-metadata](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instance-image-metadata.html) command to find instances that were launched with AMIs that don't meet the specified criteria. This information can guide your decision to either update your launch configurations to use compliant AMIs (for example, specifying a different AMI in a launch template) or adjust your criteria to allow these AMIs.

You specify the Allowed AMIs settings at the account level, either directly in the account or by using a declarative policy. These settings must be configured in each AWS Region where you want to control AMI usage. Using a declarative policy allows you to apply the settings across multiple Regions simultaneously, as well as across multiple accounts simultaneously. When a declarative policy is in use, you can't modify the settings directly within an account. This topic describes how to configure the settings directly within an account. For information about using declarative policies, see [Declarative policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_declarative.html) in the *AWS Organizations User Guide*.

**Note**  
The Allowed AMIs feature only controls the discovery and use of public AMIs or AMIs shared with your account. It does not restrict the AMIs owned by your account. Regardless of the criteria you set, the AMIs created by your account are always discoverable and usable by users in your account.

**Key benefits of Allowed AMIs**
+ **Compliance and security**: Users can only discover and use AMIs that meet the specified criteria, reducing the risk of non-compliant AMI usage.
+ **Efficient management**: By reducing the number of allowed AMIs, managing the remaining ones becomes easier and more efficient.
+ **Centralized account-level implementation**: Configure the Allowed AMIs settings at the account level, either directly within the account or through a declarative policy. This provides a centralized and efficient way to control AMI usage across the entire account.

**Topics**
+ [How Allowed AMIs works](#how-allowed-amis-works)
+ [Best practices for implementing Allowed AMIs](#best-practice-for-implementing-allowed-amis)
+ [Required IAM permissions](#iam-permissions-for-allowed-amis)
+ [Manage the settings for Allowed AMIs](manage-settings-allowed-amis.md)

## How Allowed AMIs works
<a name="how-allowed-amis-works"></a>

To control which AMIs can be discovered and used in your account, you define a set of criteria against which to evaluate the AMIs. The criteria are made up of one or more `ImageCriterion` as shown in the following diagram. An explanation follows the diagram.

![The Allowed AMIs ImageCriteria configuration hierarchy.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/images/ami_allowed-amis-imagecriteria.png)


The configuration has three levels:
+ **1** – Parameter values
  + Multi-value parameters:
    + `ImageProviders`
    + `ImageNames`
    + `MarketplaceProductCodes`

      An AMI can match *any* values within a parameter to be allowed.

      Example: `ImageProviders` = `amazon` **OR** account `111122223333` **OR** account `444455556666` (The evaluation logic for parameter values is not shown in the diagram.)
    + `ImageWatermarks`
  + Single-value parameters:
    + `CreationDateCondition`
    + `DeprecationTimeCondition`
    + `ScanResultCondition`

      An AMI must meet *all* fields that you specify in `ScanResultCondition` (**AND** logic).
+ **2** – `ImageCriterion`
  + Groups multiple parameters with **AND** logic.
  + An AMI must match *all* parameters within an `ImageCriterion` to be allowed.
  + Example: `ImageProviders` = `amazon` **AND** `CreationDateCondition` = 300 days or less
+ **3** – `ImageCriteria`
  + Groups multiple `ImageCriterion` with **OR** logic.
  + An AMI can match *any* `ImageCriterion` to be allowed.
  + Forms the complete configuration against which AMIs are evaluated. 

**Topics**
+ [Allowed AMIs parameters](#allowed-amis-criteria)
+ [Allowed AMIs configuration](#allowed-amis-json-configuration)
+ [How criteria are evaluated](#how-allowed-amis-criteria-are-evaluated)
+ [Limits](#allowed-amis-json-configuration-limits)
+ [Allowed AMIs operations](#allowed-amis-operations)

### Allowed AMIs parameters
<a name="allowed-amis-criteria"></a>

The following parameters can be configured to create `ImageCriterion`:

`ImageProviders`  
The AMI providers whose AMIs are allowed.  
Valid values are aliases that are defined by AWS, and AWS account IDs, as follows:  
+ `amazon` – An alias that identifies AMIs created by Amazon or verified providers
+ `aws-marketplace` – An alias that identifies AMIs created by verified providers in the AWS Marketplace
+ `aws-backup-vault` – An alias that identifies backup AMIs that reside in logically air-gapped AWS Backup vault accounts. If you use the AWS Backup logically air-gapped vault feature, ensure this alias is included as an AMI provider.
+ AWS account IDs – One or more 12-digit AWS account IDs
+ Organization paths – An organization path, in [aws:PrincipalOrgPaths](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-principalorgpaths) format, that identifies AMIs created by that organization or organizational unit (OU). For example, `o-123/*` allows AMIs from an entire organization, and `o-123/r-xxx/ou-def/` allows AMIs from a specific OU. Amazon EC2 records the organization path on an AMI only when the organization has image organization path stamping turned on at the time the AMI is created. For more information, see [Organization path on AMIs](ami-organization-path.md).
+ `none` – Indicates that only AMIs created by your account can be discovered and used. Public or shared AMIs can't be discovered and used. When specified, no other criteria can be specified.

`ImageNames`  
The names of allowed AMIs, using exact matches or wildcards (`?` or `*`).

`MarketplaceProductCodes`  
The AWS Marketplace product codes for allowed AMIs.

`CreationDateCondition`  
The maximum age for allowed AMIs.

`DeprecationTimeCondition`  
The maximum period since deprecation for allowed AMIs.

`ImageWatermarks`  
A list of watermark filters. The filter allows an AMI if any watermark on the AMI matches any filter entry (OR logic). Each filter can include the following fields:  
+ `WatermarkKey` – The watermark key to match (`account-id:watermark-name`)
+ `SourceImageRegion` – The Region of the AMI to which you originally attached the watermark
+ `MaximumDaysSinceSourceImageCreated` – The maximum age of the source AMI when you applied the watermark
+ `MaximumDaysSinceWatermarkCreated` – The maximum number of days since you applied the watermark

`ScanResultCondition`  
The vulnerability scan results that an AMI must meet to be allowed. If you specify more than one field, the AMI must meet all of them. When you specify this condition, Allowed AMIs blocks AMIs that Amazon Inspector hasn't scanned. For more information about AMI scan results, see [Scan an Amazon EC2 AMI for software vulnerabilities with Amazon Inspector](ami-scanning.md). The condition can include the following fields:  
+ `MaximumSeverityLabel` – The maximum severity that a finding on an allowed AMI can have. The severity values are `informational`, `low`, `medium`, `high`, and `critical`. For example, `medium` allows an AMI whose findings are `informational`, `low`, or `medium`. This limit applies to every finding on the AMI, whether or not a fix is available. A scanned AMI with no findings meets this limit.
+ `MaxDaysSinceLastFindingScan` – The maximum number of days since Amazon Inspector last scanned the AMI. AMIs that Amazon Inspector has not scanned aren't allowed.
+ `MaxDaysSinceInformationalFixAvailable` – The maximum number of days since Amazon Inspector reported a fix as available for an `informational` finding on the AMI.
+ `MaxDaysSinceLowFixAvailable` – The maximum number of days since Amazon Inspector reported a fix as available for a `low` finding on the AMI.
+ `MaxDaysSinceMediumFixAvailable` – The maximum number of days since Amazon Inspector reported a fix as available for a `medium` finding on the AMI.
+ `MaxDaysSinceHighFixAvailable` – The maximum number of days since Amazon Inspector reported a fix as available for a `high` finding on the AMI.
+ `MaxDaysSinceCriticalFixAvailable` – The maximum number of days since Amazon Inspector reported a fix as available for a `critical` finding on the AMI.
The `MaxDaysSince*FixAvailable` fields consider only findings that have a fix available. For example, if you set `MaxDaysSinceHighFixAvailable` to `30`, an AMI isn't allowed if a fix has been available for one of its `high` findings for more than 30 days. An AMI with no `high` findings that have a fix available meets this limit.

For the valid values and constraints for each criterion, see [ImageCriterionRequest](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_ImageCriterionRequest.html) in the *Amazon EC2 API Reference*.

### Allowed AMIs configuration
<a name="allowed-amis-json-configuration"></a>

The core configuration for Allowed AMIs is the `ImageCriteria` configuration that defines the criteria for allowed AMIs. The following JSON structure shows the parameters that can be specified:

```json
{
    "State": "enabled" | "disabled" | "audit-mode",  
    "ImageCriteria" : [
        {
            "ImageProviders": ["string",...],
            "MarketplaceProductCodes": ["string",...],           
            "ImageNames":["string",...],
            "CreationDateCondition" : {
                "MaximumDaysSinceCreated": integer
            },
            "DeprecationTimeCondition" : {
                "MaximumDaysSinceDeprecated": integer
            },
            "ImageWatermarks": [
                {
                    "WatermarkKey": "string",
                    "SourceImageRegion": "string",
                    "MaximumDaysSinceSourceImageCreated": integer,
                    "MaximumDaysSinceWatermarkCreated": integer
                },...
            ],
            "ScanResultCondition": {
                "MaximumSeverityLabel": "string",
                "MaxDaysSinceLastFindingScan": integer,
                "MaxDaysSinceInformationalFixAvailable": integer,
                "MaxDaysSinceLowFixAvailable": integer,
                "MaxDaysSinceMediumFixAvailable": integer,
                "MaxDaysSinceHighFixAvailable": integer,
                "MaxDaysSinceCriticalFixAvailable": integer
            }
         },
         ...
}
```

#### ImageCriteria example
<a name="allowed-amis-json-configuration-example"></a>

The following `ImageCriteria` example configures six `ImageCriterion`. An AMI is allowed if it matches any one of these `ImageCriterion`. For information about how the criteria are evaluated, see [How criteria are evaluated](#how-allowed-amis-criteria-are-evaluated).

```json
{
    "ImageCriteria": [
        // ImageCriterion 1: Allow AWS Marketplace AMIs with product code "abcdefg1234567890"
        {
            "MarketplaceProductCodes": [
                "{{abcdefg1234567890}}"
            ]
        },
        // ImageCriterion 2: Allow AMIs from providers whose accounts are
        // "123456789012" OR "123456789013" AND AMI age is less than 300 days
        {
            "ImageProviders": [
                "{{123456789012}}",
                "{{123456789013}}"
            ],
            "CreationDateCondition": {
                "MaximumDaysSinceCreated": {{300}}
            }
        },
        // ImageCriterion 3: Allow AMIs from provider whose account is "123456789014" 
        // AND with names following the pattern "golden-ami-*"
        {
            "ImageProviders": [
                "{{123456789014}}"
            ],
            "ImageNames": [
                "{{golden-ami-*}}"
            ]
        },
        // ImageCriterion 4: Allow AMIs from Amazon or verified providers 
        // AND which aren't deprecated
        {
            "ImageProviders": [
                "amazon"
            ],
            "DeprecationTimeCondition": {
                "MaximumDaysSinceDeprecated": {{0}}
            }
        },
        // ImageCriterion 5: Allow AMIs that carry an approved watermark
        // from account "111122223333" AND the watermark was applied less than 90 days ago
        {
            "ImageWatermarks": [
                {
                    "WatermarkKey": "{{111122223333:prod-baseline}}",
                    "MaximumDaysSinceWatermarkCreated": {{90}}
                }
            ]
        },
        // ImageCriterion 6: Allow AMIs that Amazon Inspector scanned within the last 30 days
        // AND whose highest finding severity is medium or lower
        {
            "ScanResultCondition": {
                "MaximumSeverityLabel": "{{medium}}",
                "MaxDaysSinceLastFindingScan": {{30}}
            }
        }
    ]
}
```

### How criteria are evaluated
<a name="how-allowed-amis-criteria-are-evaluated"></a>

The following table explains the evaluation rules that determine if an AMI is allowed, showing how the `AND` or `OR` operator is applied at each level:


| Evaluation level | Operator | Requirement to be an Allowed AMI | 
| --- | --- | --- | 
| Parameter values for ImageProviders, ImageNames, MarketplaceProductCodes, and ImageWatermarks | OR | AMI must match at least one value in each parameter list | 
| Fields in ScanResultCondition | AND | AMI must meet all fields that you specify in the condition | 
| ImageCriterion | AND | AMI must match all parameters in each ImageCriterion | 
| ImageCriteria | OR | AMI must match any one of the ImageCriterion | 

Using the preceding evaluation rules, let's see how to apply them to the [ImageCriteria example](#allowed-amis-json-configuration-example):
+ `ImageCriterion` 1: Allows AMIs that have the AWS Marketplace product code `abcdefg1234567890`

  `OR`
+ `ImageCriterion` 2: Allows AMIs that meet both of these criteria:
  + Owned by either account `123456789012` `OR` `123456789013`
    + `AND`
  + Created within the last 300 days

  `OR`
+ `ImageCriterion` 3: Allows AMIs that meet both of these criteria:
  + Owned by account `123456789014`
    + `AND`
  + Named with the pattern `golden-ami-*`

  `OR`
+ `ImageCriterion` 4: Allows AMIs that meet both of these criteria:
  + Published by Amazon or verified providers (specified by the `amazon` alias)
    + `AND`
  + Not deprecated (maximum days since deprecation is `0`)

  `OR`
+ `ImageCriterion` 5: Allows AMIs that carry a watermark matching:
  + Watermark key `111122223333:prod-baseline`
    + `AND`
  + You applied the watermark less than 90 days ago

  `OR`
+ `ImageCriterion` 6: Allows AMIs that meet both of these criteria:
  + Scanned by Amazon Inspector within the last 30 days
    + `AND`
  + Highest finding severity is `medium` or lower, whether or not a fix is available

### Limits
<a name="allowed-amis-json-configuration-limits"></a>

The `ImageCriteria` can include up to:
+ 10 `ImageCriterion`

Each `ImageCriterion` can include up to:
+ 200 values for `ImageProviders`
+ 50 values for `ImageNames` 
+ 50 values for `MarketplaceProductCodes` 
+ 50 values for `ImageWatermarks`

**Example of limits**

Using the preceding [ImageCriteria example](#allowed-amis-json-configuration-example):
+ There are 6 `ImageCriterion`. You can add up to 4 more to the request to reach the limit of 10.
+ In the first `ImageCriterion`, there is 1 value for `MarketplaceProductCodes`. Up to 49 more can be added to this `ImageCriterion` to reach the limit of 50.
+ In the second `ImageCriterion`, there are 2 values for `ImageProviders`. Up to 198 more can be added to this `ImageCriterion` to reach the limit of 200.
+ In the third `ImageCriterion`, there is 1 value for `ImageNames`. Up to 49 more can be added to this `ImageCriterion` to reach the limit of 50.

### Allowed AMIs operations
<a name="allowed-amis-operations"></a>

The Allowed AMIs feature has three operational states for managing the image criteria: **enabled**, **disabled**, and **audit mode**. These allow you to enable or disable the image criteria, or review them as needed.

**Enabled**

When Allowed AMIs is enabled: 
+ The `ImageCriteria` are applied.
+ Only allowed AMIs are discoverable in the EC2 console and by APIs that use images (for example, that describe, copy, store, or perform other actions that use images).
+ Instances can only be launched using allowed AMIs.

**Disabled**

When Allowed AMIs is disabled: 
+ The `ImageCriteria` are not applied.
+ No restrictions are placed on AMI discoverability or usage. 

**Audit mode**

 In audit mode:
+ The `ImageCriteria` are applied, but no restrictions are placed on AMI discoverability or usage.
+ In the EC2 console, for each AMI, the **Allowed image** field displays either **Yes** or **No** to indicate whether the AMI will be discoverable and available to users in the account when Allowed AMIs is enabled.
+ In the command line, the response for the `describe-image` operation includes `"ImageAllowed": true` or `"ImageAllowed": false` to indicate whether the AMI will be discoverable and available to users in the account when Allowed AMIs is enabled.
+ In the EC2 console, the AMI Catalog displays **Not allowed** next to AMIs that won't be discoverable or available to users in the account when Allowed AMIs is enabled.

## Best practices for implementing Allowed AMIs
<a name="best-practice-for-implementing-allowed-amis"></a>

When implementing Allowed AMIs, consider these best practices to ensure a smooth transition and minimize potential disruptions to your AWS environment.

1. **Enable audit mode**

   Begin by enabling Allowed AMIs in audit mode. This state allows you to see which AMIs would be affected by your criteria without actually restricting access, providing a risk-free evaluation period.

1. **Set Allowed AMIs criteria**

   Carefully establish which AMI providers align with your organization's security policies, compliance requirements, and operational needs.
**Note**  
When using AWS managed services, such as Amazon ECS, Amazon EKS, or AWS Lambda Managed Instances, we recommend specifying the `amazon` alias to allow AMIs created by AWS. These services depend on Amazon-published AMIs to launch instances.   
Be cautious when setting `CreationDateCondition` restrictions for any AMIs. Setting overly restrictive date conditions (for example, AMIs must be less than 5 days old) can cause instance launch failures if the AMIs, whether from AWS or other providers, are not updated within your specified time frame.  
Similarly, be cautious when setting the `MaxDaysSince*FixAvailable` conditions in a `ScanResultCondition`. A fix can become available for a finding on an AMI at any time, so an AMI that meets your criteria today might not meet them after a few days. Choose a number of days that gives you enough time to replace the AMI with an updated one.  
We recommend pairing `ImageNames` with `ImageProviders` for better control and specificity. Using `ImageNames` alone might not uniquely identify an AMI.

1. **Check for impact on expected business processes**

   You can use the console or the CLI to identify any instances that were launched with AMIs that don't meet the specified criteria. This information can guide your decision to either update your launch configurations to use compliant AMIs (for example, specifying a different AMI in a launch template) or adjust your criteria to allow these AMIs.

   Console: Use the [ec2-instance-launched-with-allowed-ami](https://docs.aws.amazon.com/config/latest/developerguide/ec2-instance-launched-with-allowed-ami.html) AWS Config rule to check if running or stopped instances were launched with AMIs that meet your Allowed AMIs criteria. The rule is **NON\_COMPLIANT** if an AMI doesn't meet the Allowed AMIs criteria, and **COMPLIANT** if it does. The rule only operates when the Allowed AMIs setting is set to **enabled** or **audit mode**.

   CLI: Run the [describe-instance-image-metadata](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instance-image-metadata.html) command and filter the response to identify any instances that were launched with AMIs that don't meet the specified criteria.

   For the console and CLI instructions, see [Find instances launched from AMIs that aren't allowed](manage-settings-allowed-amis.md#identify-instances-with-allowed-AMIs).

1. **Enable Allowed AMIs**

   After you've confirmed that the criteria will not adversely affect expected business processes, enable Allowed AMIs.

1. **Monitor instance launches**

   Continue to monitor instance launches from AMIs across your applications and the AWS managed services you use, such as Amazon EMR, Amazon ECR, Amazon EKS, and AWS Elastic Beanstalk. Check for any unexpected issues and make necessary adjustments to the Allowed AMIs criteria.

1. **Pilot new AMIs**

   To test third-party AMIs that do not comply with your current Allowed AMIs settings, AWS recommends the following approaches:
   + Use a separate AWS account: Create an account with no access to your business-critical resources. Ensure that the Allowed AMIs setting is not enabled in this account, or that the AMIs you want to test are explicitly allowed, so that you can test them. 
   + Test in another AWS Region: Use a Region where the third-party AMIs are available, but where you have not yet enabled the Allowed AMIs settings. 

   These approaches help ensure your business-critical resources remain secure while you test new AMIs.

## Required IAM permissions
<a name="iam-permissions-for-allowed-amis"></a>

To use the Allowed AMIs feature, you need the following IAM permissions:
+ `GetAllowedImagesSettings`
+ `EnableAllowedImagesSettings`
+ `DisableAllowedImagesSettings`
+ `ReplaceImageCriteriaInAllowedImagesSettings`