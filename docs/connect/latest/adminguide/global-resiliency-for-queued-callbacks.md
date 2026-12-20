

# Global Resiliency for queued callbacks

When you initiate a Region switch, Connect Customer Global Resiliency moves queued customer first callbacks to your linked Region. Your linked Region continues dialing these callbacks, and customers keep their place in queue.

**Important**  
This applies to customer first callbacks only. It does not apply to agent first callbacks. For more information about customer first callbacks, see [Use customer first callback mode in Connect Customer](customer-first-cb.md).

## Which callbacks follow the Region switch
<a name="queued-callbacks-which-callbacks"></a>

When you initiate a Region switch, the linked Region handles customer first callbacks that are not yet dialed. This includes callbacks in any of the following stages:
+ Waiting for the initial delay to finish
+ Running the callback creation flow
+ Waiting in queue

Callbacks that Connect Customer is already dialing continue in their current Region. Agent first callbacks remain in the Region where they were created.

## What to expect after the Region switch
<a name="queued-callbacks-after-shift"></a>
+ A callback that was waiting for its initial delay keeps its scheduled time.
+ A callback that was running the callback creation flow starts that flow again in the linked Region after the switch. If your flow sends a message, such as an SMS, the customer can receive it a second time.
+ A callback keeps its original expiry time.

## What happens when you return traffic to both Regions
<a name="queued-callbacks-enable-both"></a>

When you return traffic to both Regions, the linked Region continues dialing the callbacks that moved across Regions during the Region switch. New callbacks are created and dialed in the Region that receives the customer's call.

## Requirements
<a name="queued-callbacks-requirements"></a>
+ Set up your instance with global routing.
+ To shift queued callbacks during a Region switch, include `ChannelsConfig` in your `UpdateTrafficDistribution` call.

**Note**  
During a Region switch, `ChannelsConfig` also shifts telephony traffic and agents, including agent sign-in, to the linked Region. For more details and the AWS CLI commands, see [Shift all Connect Customer channels, including queued callbacks](update-telephony-traffic-distribution.md#update-channels-config).

This feature is available in US East (N. Virginia), US West (Oregon), Europe (Frankfurt), Europe (London), Asia Pacific (Osaka), and Asia Pacific (Tokyo).