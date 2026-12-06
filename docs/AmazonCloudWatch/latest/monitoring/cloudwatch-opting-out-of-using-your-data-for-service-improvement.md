

# Opting out of using your data for service improvement

Amazon CloudWatch offers several features powered by artificial intelligence or machine learning, including natural language query generation for CloudWatch Metrics Insights and CloudWatch Logs Insights, CloudWatch investigations, CloudWatch observations and CloudWatch Omni. AWS may use and store your content processed by those features (defined as "Amazon CloudWatch ML Content" in the AWS Service Terms) to develop and improve those features and their underlying technologies.

To opt out of use of your content for service improvement, create an AI services opt-out policy in AWS Organizations.

```json
{
    "services": {
        "cloudwatch": {
            "opt_out_policy": {
                "@@assign": "optOut"
            }
        }
    }
}
```

**Note**  
You can set an AI services opt-out policy in AWS Organizations, not in CloudWatch. To use the opt-out policy, your AWS accounts must be centrally managed by AWS Organizations. Your organization must have all features enabled, and you must enable the AI services opt-out policy type before you can attach a policy. The policy applies to every account in the organization or organizational unit that you attach it to. If you haven't already created an organization for your AWS accounts, see [Managing an organization](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_org.html) in the *AWS Organizations User Guide*.

Your trust, privacy, and the security of your content are our highest priority. For more information about AWS data privacy practices, see [Data Privacy FAQ](https://aws.amazon.com/compliance/data-privacy-faq/) on the AWS website.