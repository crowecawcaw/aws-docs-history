

# Trusted identity propagation with IAM Identity Center

When users sign in through IAM Identity Center, AWS Glue supports two experiences for trusted identity propagation: the simplified experience, which we recommend, and the legacy experience.

For more information about the simplified experience, see [Simplified experience for trusted identity propagation](security-tip-simplified.md). For more information about the legacy experience, see [Legacy experience for trusted identity propagation](security-tip-legacy.md).

## Choose a trusted identity propagation experience
<a name="security-trusted-identity-propagation-choose-version"></a>

AWS Glue supports two experiences for trusted identity propagation. We recommend the simplified experience for TIP for new and existing workloads. The following comparison can help you choose.
+ **Simplified experience for trusted identity propagation (recommended)** – Does not require a AWS Glue managed IAM Identity Center application, OAuth scopes, or the `sts:SetContext` permission on your execution role. Supports interactive sessions and jobs on AWS Glue 5.0 and later. For more information, see [Simplified experience for trusted identity propagation](security-tip-simplified.md).
+ **Legacy experience for trusted identity propagation** – Uses the existing AWS Glue managed IAM Identity Center application model. Supports interactive sessions only. Retained for existing customers. For more information, see [Legacy experience for trusted identity propagation](security-tip-legacy.md).

AWS Glue jobs work only with the simplified experience for TIP. AWS Glue interactive sessions work with either the simplified experience or the legacy experience, depending on the experience selected in your IAM Identity Center settings.


| Capability | Simplified experience (recommended) | Legacy experience | 
| --- | --- | --- | 
| Setup | No IAM Identity Center application, OAuth scopes, or sts:SetContext | AWS Glue managed IAM Identity Center application, OAuth scopes, and sts:SetContext | 
| Identity source | IAM Identity Center | IAM Identity Center | 
| Workloads | Interactive sessions and jobs | Interactive sessions only | 
| Minimum AWS Glue version | 5.0 | 5.0 | 