

# Release notes

This page describes changes to the AWS Well-Architected user guide. For notification about updates to this documentation, you can subscribe to the RSS feed.

## Well-Architected optimization now supports 16 AWS Regions and AWS Ops Agent integration (12-2-2026)
<a name="update-2026-12-02"></a>

Key capabilities added with this release:
+ **Regional expansion:** You can now host optimization profiles in 16 AWS Regions, which expands the previous hosting footprint of US East (N. Virginia), US East (Ohio), and US West (Oregon). Profiles continue to scan resources across all AWS Regions. For the list of supported hosting AWS Regions, see [Well-Architected optimization](https://docs.aws.amazon.com/devopsagent/latest/userguide/specialists-well-architected-optimization.html) in the *AWS Ops Agent User Guide*.
+ **AWS Ops Agent integration:** WA optimization now integrates with AWS Ops Agent (formerly AWS DevOps Agent) through a Well-Architected optimization specialist. The specialist uses your WA optimization recommendations to help you plan and apply optimizations from the AWS Ops Agent experience.

WA optimization is available to customers with a Business\+, Enterprise On-Ramp, Enterprise Support, or Unified Operations support plan. Optimization profiles are hosted in 16 AWS Regions, and scan resources across all AWS Regions.

For more information, see [What is Well-Architected optimization (integrated with AWS Ops Agent)?](optimization.md).

## Well-Architected optimization adds new feature functionality (11-16-2026)
<a name="update-2026-11-09"></a>

Key capabilities added with this release:
+ **AWS Organizations integration:** Users can now create organizational profiles, delegate administrators for those profiles, and create organizational reports. The integration supports adding entire OUs or selecting specific accounts in particular OUs, providing control over exactly what you choose to monitor.
+ **Profile and recommendation sharing:** You can use the profile and recommendation sharing features to share the recommendations within a profile specifically or an entire profile's recommendations, application context, and configuration with other AWS accounts. You can also dictate particular access types using JSON rule-based sharing.
+ **Basic profiles:** WA optimization now automatically creates a basic profile for users that enter WA optimization from the **Get started with Well-Architected optimization** links in AWS Well-Architected Tool, AWS Support Console, or AWS Trusted Advisor. The basic profile is a one-time recommendation generation of resource-level recommendations for the specific account that clicks the link.
+  **On-demand refresh:** Users can choose to refresh their recommendations using the on-demand refresh feature, which can be performed once every 7 days. This feature improves flexibility, as you can choose to refresh recommendations outside of the default 2 week window. 

WA optimization is available to customers with a Business\+, Enterprise On-Ramp, Enterprise Support, or Unified Operations support plan. Optimization profiles are hosted in US East (N. Virginia), US East (Ohio), or US West (Oregon), and scan resources across all commercial AWS Regions.

For more information, see [What is Well-Architected optimization (integrated with AWS Ops Agent)?](optimization.md).

## Well-Architected optimization released (10-1-2026)
<a name="update-2026-10-01"></a>

### Well-Architected optimization
<a name="release-notes-waa"></a>

Well-Architected optimization is an AI-powered cloud optimization service that continuously analyzes your AWS environment and delivers personalized, prioritized recommendations across cost, security, performance, and resilience. WA optimization generates recommendations at three levels (resource, application, and architecture) with ready-to-deploy SSM runbooks so you can act immediately.

Key capabilities added with this release:
+ **Automated, ongoing analysis:** Unlike point-in-time architecture reviews, WA optimization analyzes your environment on a weekly cadence and refreshes recommendations automatically.
+ **Ready-to-deploy remediation:** Recommendations include AI-generated SSM runbooks, not only findings.
+ **Goal-aligned prioritization:** Recommendations are ranked against the business goals you define in your optimization profile.
+ **Cross-pillar impact and trade-off analysis:** Every recommendation shows positive impacts on other pillars, as well as trade-offs with risk level and mitigation strategies.
+ **IaC architecture reviews:** On-demand architecture reviews of CloudFormation and Terraform templates, returning findings aligned to AWS Well-Architected best practices.
+ **Multi-account scale:** A single optimization profile can analyze multiple AWS accounts and scan resources across multiple AWS Regions.

WA optimization is available to customers with a Business\+, Enterprise On-Ramp, Enterprise Support, or Unified Operations support plan. Optimization profiles are hosted in US East (N. Virginia), US East (Ohio), or US West (Oregon), and scan resources across all commercial AWS Regions.

For more information, see [What is Well-Architected optimization (integrated with AWS Ops Agent)?](optimization.md).

## Historic AWS Well-Architected releases
<a name="release-notes-historic"></a>

The following table describes earlier updates to this guide.


| Change | Description | Date | 
| --- | --- | --- | 
| Added Well-Architected Framework Review (WAFR) section | Added a new section with guidance on performing a WAFR using the AWS Well-Architected Tool. | October 13, 2025 | 
| New lens | This release added one new lens to the Lens Catalog. | April 17, 2025 | 
| New and updated lenses | This release added one new lens to the Lens Catalog and updated one other lens. | June 27, 2024 | 
| Jira | This release added the AWS Well-Architected Tool Connector for Jira. | April 16, 2024 | 
| New lenses | This release added new lenses to the Lens Catalog. | March 26, 2024 | 
| Updated functionality | This release adds the Lens Catalog feature to AWS WA Tool. | November 26, 2023 | 
| Updated functionality | This release adds the Review Templates feature to AWS WA Tool. | October 3, 2023 | 
| Updated functionality | This release adds the Profiles feature to AWS WA Tool. | June 13, 2023 | 
| Updated functionality | This release enhances the AWS Trusted Advisor and AWS Service Catalog AppRegistry integration, and adds the `AWSWellArchitectedDiscoveryServiceRolePolicy` to AWS managed policies. | May 3, 2023 | 
| Content update | Corrected name of WellArchitectedConsoleReadOnlyAccess policy. | January 19, 2023 | 
| Updated functionality | This release removes the FTR lens from the tool. | December 14, 2022 | 
| Updated functionality | This release adds the AWS Trusted Advisor and AWS Service Catalog AppRegistry integration. | November 7, 2022 | 
| Content update | Corrected a problem in the custom lens JSON example for `choices`. | September 29, 2022 | 
| Content update | The `choices` section of the custom lens JSON specification was updated. | August 2, 2022 | 
| Updated functionality | This release adds the ability to specify additional resources for choices in a custom lens, to preview a custom lens before publishing it, and add tags to custom lenses. | June 21, 2022 | 
| Updated functionality | This release adds the ability to access the AWS Well-Architected community on AWS re:Post. | May 31, 2022 | 
| Updated functionality | This release adds the sustainability pillar and minor updates to Tutorial. | March 31, 2022 | 
| Updated functionality | Individual best practices can now be marked as not applicable. | July 14, 2021 | 
| Updated functionality | This release adds the FTR and SaaS lenses to the tool. | December 3, 2020 | 
| Content update | Clarified that after you upgrade a workload to use a new lens that you cannot go back to the previous version. | July 8, 2020 | 
| Content update | Clarified sharing in AWS Regions introduced after March 20, 2019. | June 24, 2020 | 
| Updated functionality | Access to a workload share is removed immediately when a workload share invitation is rejected. Shared access is granted when the share is accepted. | June 17, 2020 | 
| Updated functionality | This release adds a review owner to the workload. | April 1, 2020 | 
| Updated functionality | This release adds an architectural diagram link to the workload. | March 10, 2020 | 
| Content update | Clarified that workload shares are AWS Region-specific. | January 10, 2020 | 
| Updated functionality | This release adds workload sharing. | January 9, 2020 | 
| Content update | Security section updated with latest guidance. | December 6, 2019 | 
| Updated functionality | This release makes the industry fields optional when defining a workload. | August 19, 2019 | 
| Updated functionality | This release adds improvement plan items to the workload report. | July 29, 2019 | 
| Updated functionality | The release adds the DeleteWorkload action to the policy. | July 18, 2019 | 
| Content update | The content in this guide has been updated with minor fixes. | June 19, 2019 | 
| Content update | The content in this guide has been updated with minor fixes. | May 30, 2019 | 
| Updated functionality | This release supports upgrading the version of the framework used for a workload review. | May 1, 2019 | 
| Updated functionality | This release adds the ability to specify non-AWS Regions when defining a workload. | February 14, 2019 | 
| AWS Well-Architected Tool general availability | This release introduces the AWS Well-Architected Tool. | November 29, 2018 | 