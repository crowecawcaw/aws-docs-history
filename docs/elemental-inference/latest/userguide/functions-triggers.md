

# Triggers

The trigger on the function output decides how often the function runs, and therefore how much you spend on model invocations. You set it on each attachment, not on the function, so the same function can run on a fixed cadence on one feed and once per scene on another. The following table describes the triggers.


| Trigger | Runs | Requirements | 
| --- | --- | --- | 
| fixedInterval | At the interval specified by intervalSeconds: 1 through 60 seconds of content, or 4 through 60 seconds when eventBridgeDelivery is ENABLED. With media.clip, the function accumulates complete clipping windows, so a run can cover more content than the configured interval. Clip events don't trigger a separate run or restart the interval. To run once per clipping window that reports an event, use perClip. | Can't be used with media.contextual. With media.clip, requires a named event clipping output. | 
| perShot | Once for each shot that Elemental Inference detects. | Can't be used with media.transcript or media.clip. With media.contextual, requires a named contextual metadata output. | 
| perScene | Once for each scene boundary that a contextual metadata output reports. | Requires a named contextual metadata output. Can't be used with media.transcript or media.clip. | 
| perClip | Once for each window in which an event clipping output reports at least one event. All the window's events are in media.clip.events. | Requires a named event clipping output. Can't be used with media.transcript or media.contextual. | 

The boundary triggers — `perShot`, `perScene`, and `perClip` — align the analysis and its cost with the editorial structure of the content instead of a clock. A one-hour program might contain a few hundred shots but 3,600 one-second intervals.

**Tip**  
Start with the longest interval that still answers your question, then shorten it. A function on a one-second interval against a large model is a continuous, high-rate workload against your own Amazon Bedrock quotas.