

# Rules that Elemental Inference checks when you attach a function

Elemental Inference rejects an attachment that it can't run, at the time you save the feed rather than at the time the function would first fire. The following table lists the rules.


| Rule | Why | 
| --- | --- | 
| The function must exist in the same account as the feed, and functionArn must be its ARN, exactly as get-function returns it. | A feed can't reference a function in another account. A function ARN with a different Region in it, or a function ID in place of the ARN, is rejected. | 
| A function with a model target requires the feed to have an access role. | Elemental Inference assumes that role to invoke the model. A passthrough function needs none. | 
| A function that reads media.transcript must use fixedInterval, and must name a smart subtitles output on this feed. If the function output is enabled, that output must be enabled too. | The transcript comes from that output. The transcript isn't available on the boundary triggers. | 
| A function that reads media.contextual must use perScene or perShot. A perScene trigger, and a function that reads media.contextual on perShot, must name a contextual metadata output on this feed. If the function output is enabled, that output must be enabled too. | The scene boundaries and the contextual classification come from that output, and the classification is available only on those triggers. | 
| A function that reads media.clip must use perClip or fixedInterval. A perClip trigger, and a function that reads media.clip on fixedInterval, must name an event clipping output on this feed. If the function output is enabled, that output must be enabled too. | The clips come from that output. | 
| A function whose eventBridgeDelivery is ENABLED can't use a fixedInterval trigger shorter than 4 seconds. | For more information about eventBridgeDelivery, see [Creating a function](functions-create.md). | 
| The frames that the attachment would send must fit one model request. | Reduce the frame count. | 
| The number of enabled function outputs must be within the per-feed quota. | For more information, see [AWS Elemental Inference function quotas](functions-quotas.md). | 
| A feed with an enabled function output must also have an enabled smart crop, event clipping, smart subtitles, or contextual metadata output. | A function runs alongside the features of a feed, not on its own. Disable the function output, or enable one of those outputs. | 

For information about the errors these rules produce and what to do about them, see [`ValidationException`, `ConflictException`, and `ServiceQuotaExceededException` errors](functions-troubleshooting-validation.md).