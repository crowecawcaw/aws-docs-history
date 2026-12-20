

# Update telephony traffic distribution across Connect Customer instances and AWS Regions

You use the [UpdateTrafficDistribution](https://docs.aws.amazon.com/connect/latest/APIReference/API_UpdateTrafficDistribution.html) API to distribute telephony traffic and [shift agents](update-agents-across-regions.md) across Regions.

**Note**  
When you shift telephony traffic, also shift agents or agent sign-ins to make sure they can handle the calls in the other Region. If you don't shift the agents, voice calls will go to the shifted Region but there won't be any agents available to receive the calls.

After you have claimed phone numbers to your traffic distribution group, you can use the [UpdateTrafficDistribution](https://docs.aws.amazon.com/connect/latest/APIReference/API_UpdateTrafficDistribution.html) API to distribute inbound voice contacts across linked instances in a given traffic distribution group in 10% increments.

If the following requirements are not met, your [UpdateTrafficDistribution](https://docs.aws.amazon.com/connect/latest/APIReference/API_UpdateTrafficDistribution.html) API call will fail with an `InvalidRequestException`:
+ You must provide at least `TelephonyConfig` or `ChannelsConfig`. Optionally you can also provide `AgentConfig` or `SignInConfig`.
+ You must specify the traffic distribution for both linked instances and the total distribution must add up to 100%.
+ You must specify traffic distribution in 10% increments.
+ The instance ARNs specified in the telephony configuration must match the ARNs of the linked instances.

When you call `UpdateTrafficDistribution` from the source AWS Region you can use either the traffic distribution group ID or Amazon Resource Name (ARN). When you call `UpdateTrafficDistribution` in the replica Region, you must use the traffic distribution group ARN.

## Shift all Connect Customer channels, including queued callbacks
<a name="update-channels-config"></a>

`ChannelsConfig` shifts telephony traffic, agents, agent sign-in, and queued callbacks to the linked Region in a single `UpdateTrafficDistribution` API call. `ChannelsConfig` is available only on your default traffic distribution group. For each of your other traffic distribution groups, apply `TelephonyConfig` and `AgentConfig` to that group individually.

**Note**  
For the best experience with queued callbacks, make sure the Regions that receive telephony traffic in each of your traffic distribution groups are also enabled in `ChannelsConfig`. For example, if any traffic distribution group splits telephony traffic across both Regions, such as 70/30, set `Enabled` to `true` for both Regions in `ChannelsConfig`.

**Important**  
`ChannelsConfig` changes every channel, not only queued callbacks. To keep a channel at a different distribution, include its `TelephonyConfig`, `AgentConfig`, or `SignInConfig` in the same call.

For each Region in your traffic distribution group, the `Enabled` value specifies whether that Region receives traffic. Connect Customer distributes traffic as follows:
+ **One Region is `true`:** The Region set to `true` handles all telephony traffic, agents, and agent sign-in. It also dials all customer first callbacks that are waiting to be dialed, including new callbacks and callbacks created in the other Region.
+ **Multiple Regions are `true`:** Telephony traffic and agents are distributed evenly across the Regions set to `true`. Both Regions can dial customer first callbacks.

For the AWS CLI commands, see [Shift all Connect Customer channels using the AWS CLI](#update-channels-config-cli).

**Note**  
`ChannelsConfig` is the only configuration that shifts queued callbacks between Regions. For your other traffic distribution groups, continue to apply `TelephonyConfig` and `AgentConfig` to each group individually.

Your call fails with an `InvalidRequestException` in the following cases:
+ `ChannelsConfig` leaves out a Region of your traffic distribution group or lists a Region more than one time. To fix this, list each Region one time.
+ `ChannelsConfig` sets every Region to `false`. To fix this, set at least one Region to `true`.
+ The call includes `ChannelsConfig` or `SignInConfig` for a traffic distribution group that isn't your default group. To fix this, send the call for your default traffic distribution group.

### Shift all Connect Customer channels using the AWS CLI
<a name="update-channels-config-cli"></a>

To shift telephony traffic, agents, agent sign-in, and queued callbacks, call the `UpdateTrafficDistribution` API with `ChannelsConfig` on your default traffic distribution group. Before you run the AWS CLI commands that follow, replace {{traffic-distribution-group-id-or-arn}} with the ID or ARN of your default traffic distribution group, and replace {{us-west-2}} and {{us-east-1}} with the Regions of your traffic distribution group. List each Region one time in each distribution. Set `Enabled` to `true` for each Region that receives traffic and to `false` for each Region that doesn't.

**To shift every channel to one Region**

1. Run the following AWS CLI command:

   ```json
   aws connect update-traffic-distribution \
   --id {{traffic-distribution-group-id-or-arn}} \
   --cli-input-json \
   '{
      "ChannelsConfig":{
         "Distributions":[
            { "Region":"{{us-west-2}}", "Enabled":true },
            { "Region":"{{us-east-1}}", "Enabled":false }
         ]
      }
   }'
   ```

   A successful call returns an HTTP 200 response with an empty body.

   This call sets {{us-west-2}} to `true` and {{us-east-1}} to `false`, so {{us-west-2}} handles all telephony traffic, agents, agent sign-in, and queued callbacks.

1. To confirm the change, call [GetTrafficDistribution](https://docs.aws.amazon.com/connect/latest/APIReference/API_GetTrafficDistribution.html).

**To distribute all channels evenly across Regions**

1. Run the following AWS CLI command:

   ```json
   aws connect update-traffic-distribution \
   --id {{traffic-distribution-group-id-or-arn}} \
   --cli-input-json \
   '{
      "ChannelsConfig":{
         "Distributions":[
            { "Region":"{{us-west-2}}", "Enabled":true },
            { "Region":"{{us-east-1}}", "Enabled":true }
         ]
      }
   }'
   ```

   A successful call returns an HTTP 200 response with an empty body.

   This call sets both Regions to `true`, so telephony traffic and agents are split evenly between the Regions. Either Region can dial customer first callbacks.

1. To confirm the change, call [GetTrafficDistribution](https://docs.aws.amazon.com/connect/latest/APIReference/API_GetTrafficDistribution.html).

**To distribute all channels evenly across Regions, with a different telephony split**

1. Run the following AWS CLI command, which includes `TelephonyConfig` to keep telephony at a 70/30 split. Specify each `Percentage` as a value from 0 to 100, in increments of 10:

   ```json
   aws connect update-traffic-distribution \
   --id {{traffic-distribution-group-id-or-arn}} \
   --cli-input-json \
   '{
      "ChannelsConfig":{
         "Distributions":[
            { "Region":"{{us-west-2}}", "Enabled":true },
            { "Region":"{{us-east-1}}", "Enabled":true }
         ]
      },
      "TelephonyConfig":{
         "Distributions":[
            { "Region":"{{us-west-2}}", "Percentage":70 },
            { "Region":"{{us-east-1}}", "Percentage":30 }
         ]
      }
   }'
   ```

   A successful call returns an HTTP 200 response with an empty body.

   This call sets both Regions to `true`, so agents are split evenly between the Regions, and either Region can dial customer first callbacks. `TelephonyConfig` overrides the even split for telephony traffic. It sends 70% to {{us-west-2}} and 30% to {{us-east-1}}. You can set each `Percentage` to a value from 0 to 100, in increments of 10.

1. To confirm the change, call [GetTrafficDistribution](https://docs.aws.amazon.com/connect/latest/APIReference/API_GetTrafficDistribution.html).

The `GetTrafficDistribution` response includes `ChannelsConfig` with the Regions that receive queued callbacks, and the `TelephonyConfig`, `AgentConfig`, and `SignInConfig` distributions that Connect Customer derived from your call. The response also includes `LastFailoverTime`, which is the time of the most recent `UpdateTrafficDistribution` call that changed the traffic distribution.

For more information, see the following:
+ [UpdateTrafficDistribution](https://docs.aws.amazon.com/connect/latest/APIReference/API_UpdateTrafficDistribution.html) in the *Connect Customer API Reference*
+ [Update agent distribution in your Connect Customer agent workspace across AWS Regions](update-agents-across-regions.md)
+ [Use customer first callback mode in Connect Customer](customer-first-cb.md)