

# AWS Elemental MediaConnect metrics to monitor router output health

AWS Elemental MediaConnect sends metrics to CloudWatch. You can review specific metrics to evaluate the health of your router outputs. For details about each metric, see the tables in this section.

For information about flow metrics, see [Metrics to monitor flow health](monitor-with-cloudwatch-metrics-flow-health.md).

**Topics**
+ [Standard output metrics](#monitor-with-cloudwatch-metrics-router-output)
+ [Router output metrics for MediaConnect flow connections](#monitor-with-cloudwatch-metrics-router-output-flow)
+ [Router output metrics for MediaLive connections](#monitor-with-cloudwatch-metrics-router-output-medialive)
+ [Route metrics](#monitor-with-cloudwatch-metrics-router-output-route)
+ [Router output metrics for PID remapping](#monitor-with-cloudwatch-metrics-router-output-pid-remapping)

## Standard output metrics
<a name="monitor-with-cloudwatch-metrics-router-output"></a>

The following table lists router standard output metrics that AWS Elemental MediaConnect sends to CloudWatch.


| Metric | Description | 
| --- | --- | 
| RouterOutputARQRequests | The number of retransmitted packets that were requested through automatic repeat request (ARQ).<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RIST, SRT | 
| RouterOutputAudioFrames | The number of audio frames sent by the output.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RTMP | 
| RouterOutputBitRate | The bitrate of the output stream payload, not including protocol overhead. <br />Units: bits per second (bps)<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: All | 
| RouterOutputConnected | The status of the output. A value of 1 indicates that the output is connected, and a value of 0 (zero) indicates that the output is disconnected.<br />Units: None<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: SRT, RTMP | 
| RouterOutputDisconnections | The number of times that the output status changed from connected to disconnected.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: SRT, RTMP | 
| RouterOutputFECPackets | The number of forward error correction packets sent by the output.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RTP/FEC | 
| RouterOutputLatency | The latency of the output stream.<br />Units: Milliseconds<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: SRT | 
| RouterOutputRejections | The number of times the connection was rejected by the peer.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: SRT, RTMP | 
| RouterOutputResentPackets | The number of packets that were retransmitted to the output destination. <br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RIST, SRT | 
| RouterOutputRoundTripTime | The amount of time it takes for the output to send a signal and receive an acknowledgment.<br />Units: Milliseconds<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RIST, SRT | 
| RouterOutputTotalPackets | The total number of packets sent by the output.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RIST, RTP, RTP/FEC, SRT | 
| RouterOutputVideoFrames | The number of video frames sent by the output.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RTMP | 

When a router output uses MediaConnect endpoints, the metrics in this table are also published with each of the following dimension combinations:
+ RouterOutputName, RouterOutputID, AvailabilityZone, SourceEndpointName, SourceEndpointID
+ RouterOutputARN, SourceEndpointARN, DownstreamDestinationEndpointARN
+ DownstreamDestinationEndpointARN

When no destination endpoint is connected, DownstreamDestinationEndpointARN displays as `<unconnected>`. For more information, see [Working with endpoints](working-with-endpoints.md).

## Router output metrics for MediaConnect flow connections
<a name="monitor-with-cloudwatch-metrics-router-output-flow"></a>

When a router output sends content to a MediaConnect flow, MediaConnect sends the following metrics to CloudWatch.


| Metric | Description | 
| --- | --- | 
| RouterOutputBitRate | The bitrate of the output stream payload, not including protocol overhead.<br />Units: bits per second (bps)<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone, DownstreamFlowSourceName, DownstreamFlowARN <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: All | 

**Note**  
When no AWS Elemental MediaConnect flow is connected to the router output, the DownstreamFlowSourceName and DownstreamFlowARN dimensions display as `<unconnected>`. 

## Router output metrics for MediaLive connections
<a name="monitor-with-cloudwatch-metrics-router-output-medialive"></a>

When a router output sends content to a MediaLive input, MediaConnect sends the following metrics to CloudWatch.


| Metric | Description | 
| --- | --- | 
| RouterOutputBitRate | The bitrate of the output stream payload, not including protocol overhead.<br />Units: bits per second (bps)<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone, DownstreamMediaLiveInputID <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: All | 

**Note**  
When no MediaLive input is connected to the router output, the DownstreamMediaLiveInputID dimension displays as `<unconnected>`. 

## Route metrics
<a name="monitor-with-cloudwatch-metrics-router-output-route"></a>

These metrics track the connection between a router input and a router output. MediaConnect publishes these metrics on the output side of the route.


| Metric | Description | 
| --- | --- | 
| RouteBitRate | The bitrate of the content on the route between the router input and the router output.<br />Units: bits per second (bps)<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, RouterOutputAvailabilityZone, RouterInputName, RouterInputID, RouterInputAvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: All | 
| RouteFabricRecoveryLatency | The recovery latency for the route between the router input and the router output.<br />Units: Milliseconds<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, RouterOutputAvailabilityZone, RouterInputName, RouterInputID, RouterInputAvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: All | 
| RouteNotRecoveredPackets | The number of packets lost between the router input and the router output.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, RouterOutputAvailabilityZone, RouterInputName, RouterInputID, RouterInputAvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: All | 

**Note**  
When the router output is running but not connected to a router input, the RouterInputName, RouterInputID and RouterInputAvailabilityZone dimensions display as `<unrouted>`. 

## Router output metrics for PID remapping
<a name="monitor-with-cloudwatch-metrics-router-output-pid-remapping"></a>

When a router output uses Packet ID (PID) remapping, MediaConnect sends the following metrics to CloudWatch.


| Metric | Description | 
| --- | --- | 
| RouterOutputDefaultActionPids | The current number of PIDs that PID remapping handles with the default action, because no rule matches them. These PIDs are also counted in the mapped, nulled, dropped, or failed PID metrics.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RIST, RTP, RTP/FEC, SRT | 
| RouterOutputDroppedPids | The current number of PIDs that PID remapping drops.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RIST, RTP, RTP/FEC, SRT | 
| RouterOutputMappedPids | The current number of PIDs that PID remapping keeps in the output, on their input PID or on a new PID.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RIST, RTP, RTP/FEC, SRT | 
| RouterOutputNulledPids | The current number of PIDs whose packets PID remapping replaces with null packets.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RIST, RTP, RTP/FEC, SRT | 
| RouterOutputPidMappingActive | Whether MediaConnect is applying PID remapping to the output. A value of 1 means that MediaConnect is applying the mapping. A value of 0 means that PID remapping is configured but MediaConnect isn't applying a mapping. For example, MediaConnect hasn't yet received a complete program from the input, or the input has more than one program.<br />Units: None<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RIST, RTP, RTP/FEC, SRT | 
| RouterOutputPidMappingFailures | The current number of PIDs whose PID remapping action failed, for example because the target PID is already in use or the range is full. MediaConnect drops these streams.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RIST, RTP, RTP/FEC, SRT | 
| RouterOutputUnknownPids | The current number of PIDs in the input that the Program Map Table (PMT) doesn't list.<br />Units: Count<br />Valid dimensions:<br />+  RouterOutputName, RouterOutputID, AvailabilityZone <br />+  RouterOutputARN <br />+  AvailabilityZone <br />Protocols: RIST, RTP, RTP/FEC, SRT | 