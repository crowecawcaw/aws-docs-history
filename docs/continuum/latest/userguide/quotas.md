

# AWS Continuum quotas

Your AWS account has certain default quotas, formerly referred to as *limits*, for each AWS service. These quotas are the maximum number of service resources or operations for your account. This topic lists the quotas that apply to AWS Continuum resources and operations for your account. Unless otherwise noted, each quota applies to your account in each AWS Region.

Some quotas can be increased, while others cannot. To request an increase to a quota for AWS Continuum for code vulnerabilities and penetration testing, contact your AWS account team. You can't increase a quota for AWS Continuum for software supply chain during the preview.


| Resource | Default | Description | 
| --- | --- | --- | 
| Integrations | 20 | The maximum number of integrations, such as GitHub integrations, that you can connect in an account in the current Region. | 
| Environments | 50 | The maximum number of environments that you can create in an account in the current Region. | 
| Repositories per environment | 10 | The maximum number of code repositories that you can add to a single environment across all integrations. | 
| Collectors | 1 | The maximum number of AWS Continuum collectors that you can create in an account in the current Region. | 
| Collectors per environment | 100 | The maximum number of AWS Continuum collectors that you can associate with a single environment. | 
| Penetration tests | 1,000 | The maximum number of penetration tests that you can create in an account in the current Region. | 
| Concurrent penetration test runs | 5 | The maximum number of penetration test runs that can be in progress at the same time in an account in the current Region. | 
| Concurrent threat model runs | 5 | The maximum number of threat model runs that can be in progress at the same time in an account in the current Region. | 
| Software supply chain: Customer managed policies per account per Region | 1 | The maximum number of customer managed policies that you can create in an account in the current Region. If you try to create a second policy, the request returns a ValidationException. | 
| Software supply chain: Rules per policy | 5 | The maximum number of rules that you can add to a single customer managed policy. | 
| Software supply chain: Conditions per rule | 20 | The maximum number of conditions that you can add to a single rule. | 
| Software supply chain: Active exceptions per policy rule | 10 | The maximum number of active policy exceptions for a single rule. If you try to create an 11th active exception for a rule, the request returns a ValidationException. Deleting an exception frees a slot under this quota, and expired exceptions don't count toward it. | 
| Software supply chain: Maximum exception duration | 365 days | The longest duration of a policy exception. The expiration time can be up to 365 days after you first create the exception. | 
| Software supply chain: Package decision retention | 45 days | The length of time that AWS Continuum retains each package decision record. | 
| Software supply chain: Tags per resource | 50 | The maximum number of tags that you can add to a supply chain policy or policy exception. | 

Quotas limit capacity, not spending. A quota increase doesn't change your rate. For more information, see [Pricing and billing for penetration testing](pt-pricing.md).

**Note**  
If an existing environment contains more than 10 repositories, you can view the environment and update settings that do not change its repository selection. To change its repository selection or start a new scan, reduce the selection to your account's current repository quota or fewer.

During the preview, request rate quotas apply to Continuum for software supply chain in each Region. You can't increase these quotas during the preview.

The package decision operations have these quotas for each account:
+ `CreatePackageDecision`: 600 requests per second.
+ `ListPackageDecisions`: 200 requests per second.
+ `GetPackageDecision`, `ListDecisionEvidence`, and `GetVulnerability`: 10 requests per second for each operation.

The policy and policy exception operations have one quota for each account: 10 requests per second, with a burst of 10. Every call to the `continuum` endpoint counts toward it, including calls for policies, policy exceptions, tags, and AWS Continuum for code vulnerabilities.