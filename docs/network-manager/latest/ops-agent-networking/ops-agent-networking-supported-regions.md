

# Supported Regions

During preview, you can add the Networking specialist to Agent Spaces in the Regions in the following table. If your Agent Space is in another Region, the **Specialists** section doesn't appear on the **Capabilities** tab. You can choose any of these Regions for analysis, and the Regions that you analyze don't have to include the Region of the Agent Space.


**Regions that support AWS Ops Agent for networking during preview**  

| Region name | Region | 
| --- | --- | 
| US East (N. Virginia) | us-east-1 | 
| US East (Ohio) | us-east-2 | 
| US West (Oregon) | us-west-2 | 
| Europe (Ireland) | eu-west-1 | 
| Europe (Frankfurt) | eu-central-1 | 
| Europe (Stockholm) | eu-north-1 | 
| Asia Pacific (Singapore) | ap-southeast-1 | 
| Asia Pacific (Sydney) | ap-southeast-2 | 
| Asia Pacific (Tokyo) | ap-northeast-1 | 
| Asia Pacific (Mumbai) | ap-south-1 | 

## Considerations
<a name="ops-agent-networking-supported-regions-considerations"></a>
+ Choose the Regions where your workloads run. Each Region that you add increases the amount of analysis work. During the public preview, there is no charge for this analysis.
+ The preview Regions are standard Regions that accounts have on by default, so this consideration applies only to opt-in Regions. If you select an opt-in Region that an account hasn't enabled, that principal is only partly covered, and the scope reports `PRINCIPALS_NOT_FULLY_COVERED`.
+ AWS Ops Agent creates the network scope in the same Region as your Agent Space. The home Region US West (Oregon), `us-west-2`, applies only to the AWS Network Manager and network security analysis AWS Organizations trusted access and enablement steps, not to where the scope is created.

## Related resources
<a name="ops-agent-networking-supported-regions-related"></a>

For the Regions that AWS Ops Agent supports, see the [AWS Ops Agent User Guide](https://docs.aws.amazon.com/devopsagent/latest/userguide/about-aws-devops-agent.html).