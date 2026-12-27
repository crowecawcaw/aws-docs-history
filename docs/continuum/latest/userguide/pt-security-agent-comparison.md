

# Comparing Continuum for penetration testing and AWS Security Agent

Continuum for penetration testing and penetration testing in AWS Security Agent are the same AWS service. You can use it through AWS Continuum or AWS Security Agent. Both share one free trial. For more information, see [Pricing and billing for penetration testing](pt-pricing.md).

AWS Continuum and AWS Security Agent keep separate data, so manage a given application's penetration tests and findings in one of them.

Some features are currently available in only one console. Use the following tables to choose the console that fits your needs. If a feature that you need isn't yet available in the AWS Continuum console, you can use it in the AWS Security Agent console. For more information about AWS Security Agent, see the [AWS Security Agent User Guide](https://docs.aws.amazon.com/securityagent/latest/userguide/what-is.html).

## Access and setup
<a name="pt-security-agent-comparison-access-section"></a>

The following table compares access and setup in Continuum for penetration testing and AWS Security Agent.


| Feature | Continuum for penetration testing | AWS Security Agent | 
| --- | --- | --- | 
| AWS Regions | US East (N. Virginia) and US West (Oregon) | 15 Regions. For the list, see [Resilience in AWS Security Agent](https://docs.aws.amazon.com/securityagent/latest/userguide/resilience.html). | 
| Console and sign-in | AWS Continuum console, signed in with AWS Identity and Access Management (IAM) | AWS Security Agent console, signed in with IAM, and a web application, signed in with AWS IAM Identity Center or IAM | 
| Grouping resource | Environment | Agent space | 

## Integrations
<a name="pt-security-agent-comparison-integrations-section"></a>

The following table compares integrations in Continuum for penetration testing and AWS Security Agent.


| Feature | Continuum for penetration testing | AWS Security Agent | 
| --- | --- | --- | 
| Integrations | GitHub, GitLab (GitLab.com and self-managed), Azure DevOps, and Bitbucket (Bitbucket Cloud and Bitbucket Data Center) | GitHub, GitHub Enterprise, GitLab, GitLab Self-Managed, Bitbucket Cloud, Bitbucket Data Center, Azure DevOps, Confluence, and Jira | 
| GitLab integration scope | One group or project for each integration. You can use a personal, group, or project access token. | All projects that a personal account can access, or one group | 
| Private connections to self-hosted source providers | Not available | Available | 

## Running penetration tests
<a name="pt-security-agent-comparison-testing-section"></a>

The following table compares how you run penetration tests in Continuum for penetration testing and AWS Security Agent.


| Feature | Continuum for penetration testing | AWS Security Agent | 
| --- | --- | --- | 
| Target domains | Available | Available | 
| White-box and black-box penetration tests | Available | Available | 
| Private applications in a VPC | Available | Available | 
| Test credentials | Available | Available | 

## Findings and remediation
<a name="pt-security-agent-comparison-results-section"></a>

The following table compares findings and remediation in Continuum for penetration testing and AWS Security Agent.


| Feature | Continuum for penetration testing | AWS Security Agent | 
| --- | --- | --- | 
| Revalidating findings | Available | Available | 
| Penetration test reports | Available | Available | 
| Code remediation | Available | Available | 

## Other capabilities
<a name="pt-security-agent-comparison-other-section"></a>

The following table compares other capabilities in Continuum for penetration testing and AWS Security Agent.


| Feature | Continuum for penetration testing | AWS Security Agent | 
| --- | --- | --- | 
| Threat modeling | Available | Available | 
| Scheduled penetration testing | Not available | Available | 
| Continuous penetration testing from a CI/CD pipeline | Not available | Available | 
| Code review | Not available. To find vulnerabilities in your code, use code vulnerabilities. For more information, see [Code vulnerabilities](code-vulnerabilities.md). | Available in preview | 
| Pull request code review | Not available | Available in preview | 
| Design review | Not available | Available in preview | 
| Pause and resume a penetration test run | Available. For more information, see [Pausing and resuming a penetration test run](pt-pause-resume.md). | Available | 
| Cost estimation before a run | Available. For more information, see [Estimating task hours (optional)](pt-creating-test.md#pt-creating-test-estimate). | Available | 
| Customer managed keys | Available for integrations | Available | 