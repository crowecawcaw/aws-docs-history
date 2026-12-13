

# AWS Elemental MediaConnect metrics to monitor flow source health

AWS Elemental MediaConnect sends metrics to CloudWatch. You can review specific metrics to evaluate the health of the source of your flow. If the flow is unhealthy, these metrics can help you determine whether the issue originates with the source. For details about each metric, see the tables in this section.

For information about flow metrics, see [Metrics to monitor flow health](monitor-with-cloudwatch-metrics-flow-health.md).

**Note**  
Metrics tracked by MediaConnect adhere to the standard as defined by the TR 101 290 spec.

**Topics**
+ [Source metrics for transport stream protocols](#monitor-with-cloudwatch-metrics-source-health-source)
+ [Source metrics for NDI®](#monitor-with-cloudwatch-metrics-source-health-source-ndi)
+ [Source metrics for CDI](#monitor-with-cloudwatch-metrics-source-health-source-cdi)
+ [Source metrics for router connections](#monitor-with-cloudwatch-metrics-source-health-source-router)
+ [TR 101 290 Priority 1 metrics](#monitor-with-cloudwatch-metrics-source-health-p1)
+ [TR 101 290 Priority 2 metrics](#monitor-with-cloudwatch-metrics-source-health-p2)

## Source metrics for transport stream protocols
<a name="monitor-with-cloudwatch-metrics-source-health-source"></a>

The following table lists source metrics that AWS Elemental MediaConnect sends to CloudWatch.


| Metric | Description | 
| --- | --- | 
| SourceARQRecovered | The number of dropped packets that were recovered by automatic repeat request (ARQ). This metric applies to sources that use the RIST, Zixi, or SRT protocol. It doesn't apply to flows that receive content from an entitlement.<br />Units: Count<br />Valid dimensions: <br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceARQRequests | The number of retransmitted packets that were requested through automatic repeat request (ARQ) and received. This metric applies to sources that use the RIST, Zixi, or SRT protocol. It doesn't apply to flows that receive content from an entitlement.<br />Units: Count<br />Valid dimensions: <br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceAudioFrames | The number of audio frames received by the source.<br />This metric applies only to sources that use the RTMP Push protocol.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceBitRate | The bitrate of the incoming (source) video.<br />Units: bits per second (bps)<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows <br /> Both MediaConnect and the Zixi protocol use bandwidth optimization techniques that can affect bitrate measurements:   In flows with Zixi sources, Zixi often optimizes network usage by substituting repetitive content packets with null packets.   For entitlements, MediaConnect performs similar optimization between the content originator's flow and the subscriber's flow.   <br />For example, in a 30 Mbps stream with repetitive content (like a black slate), either optimization might reduce the bitrate to 5 Mbps. These bitrate fluctuations are normal and don't affect content quality, but they might be noticeable in your bitrate monitoring. We recommend that you monitor source health as a combination of `SourceBitRate` and other metrics such as `SourceContinuityCounter` and `SourceNotRecoveredPackets`.  | 
| SourceConnected | The status of the source. A value of 1 indicates that the source is connected and a value of 0 (zero) indicates that the source is disconnected. This metric applies only to sources that use the Zixi, SRT, or RTMP Push protocol.<br />Units: None<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceDisconnections | The number of times that the source status changed from connected to disconnected.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceDroppedPackets | The number of packets that were lost during transit. This value is measured before any error correction takes place.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceFECPackets | The number of packets that were transmitted using forward error correction (FEC) and received. This metric applies only to sources that use the RTP-FEC or Zixi protocols. It doesn't apply to flows that receive content from an entitlement.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceFECRecovered | The number of packets that were transmitted using forward error correction (FEC), lost during transit, and recovered. This metric applies only to sources that use the RTP-FEC or Zixi protocols. It doesn't apply to flows that receive content from an entitlement.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceMergeActive | An indication of the status of the source with respect to other sources. This metric is useful when the flow has multiple sources for failover and you are using the Merge failover mode. A value of 1 indicates that the flow has multiple sources and that this source is actively in use. A value of 0 (zero) indicates that the flow is not using the source to form the stream.<br />Units: None<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceSelected | An indication if a source is being used as the input for flow ingest. This metric applies if your flow uses source failover, and the failover mode is set to *Failover*. A value of 1 indicates that the source is being used as the input. A value of 0 (zero) indicates that the flow is being used as the backup stream.<br />Units: None<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceMergeLatency | The amount of time that this source trails the primary source. If this source is the primary source, the value is 0 (zero).<br />Units: Milliseconds<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceMergeStatusWarnMismatch | A status metric warning that the flow is receiving mismatched sources. This means that any dropped packets will not be recovered and will result in poor network reliability. This metric only applies to sources using merge mode failover. Merge mode failover requires both sources to be binary identical. To be binary identical, the sources must originate from the same encoder. This will ensure the sources can share missing packets, as the packets are identical.Units: None<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceMergeStatusWarnSolo | A status metric warning that the flow is only receiving one source. This means any dropped packets will not be recovered and will result in poor network reliability. This metric only applies to sources using **merge mode** failover.<br />Units: None<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceNotRecoveredPackets | The number of packets that were lost during transit and were not recovered by error correction.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceMissingPackets | A packet was missing from both source streams, this means the packet could not be recovered. This metric only applies to sources using **merge mode** failover.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceOverflowPackets | The number of packets that were lost in transit because the video required more buffer than was available. This metric doesn't apply to flows that receive content from an entitlement or to flows that have multiple sources.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourcePacketLossPercent | The percentage of packets that were lost during transit, even if they were recovered.<br />Units: Percent<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceRecoveredPackets | The number of packets that were lost during transit, but recovered.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceRejections | The number of times the connection was rejected by the peer.<br />This metric applies only to sources that use the RTMP Push protocol.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceRoundTripTime | The amount of time it takes for the source to send a signal and receive an acknowledgment from AWS Elemental MediaConnect. This metric applies to sources that use the RIST, Zixi, or SRT protocol. It doesn't apply to flows that receive content from an entitlement.<br />Units: Milliseconds<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceTotalPackets | The total number of packets that were received.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceTotalBytes | Total amount of bytes transferred to MediaConnect from the source.<br />Units: Bytes<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceConsecutiveDrops | The number of data packets that were dropped in a row during transmission of data to MediaConnect. This metric applies only to sources that use the Zixi protocol.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceConsecutiveNotRecovered | The number of data packets that were not recovered in a row. After a data packet is dropped, error correction attempts to recover that packet. This metric helps to identify extended periods of data packets that were dropped and not recovered. This metric applies only to sources that use the Zixi protocol.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceJitter | The current network jitter, measured in milliseconds. Network jitter is a measurement of changes in latency. An increase in network jitter indicates inconsistency in the latency and can negatively impact quality.<br />Units: milliseconds (ms)<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceLatency | The stream latency of the source. Latency is the time it takes for data packets to travel from your source to MediaConnect.<br />Units: milliseconds (ms)<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceUpTime | The number of seconds that the source has been active. If the source is disconnected or has a connection timeout, this metric resets to zero.<br />Units: Seconds<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceVideoFrames | The number of video frames received by the source.<br />This metric applies only to sources that use the RTMP Push protocol.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 

## Source metrics for NDI®
<a name="monitor-with-cloudwatch-metrics-source-health-source-ndi"></a>

The following table lists NDI source metrics that AWS Elemental MediaConnect sends to CloudWatch.


| Metric | Description | 
| --- | --- | 
|  SourceAudioFrames  | The number of audio frames received by the NDI source.<br />This metric applies to NDI sources only.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
|  SourceConnected  | The status of the source. A value of 1 indicates that the source is connected to an NDI sender and a value of 0 (zero) indicates that the source is disconnected. <br />Units: None<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
|  SourceDiscoveredSources  | The total number of available NDI senders discovered by the NDI source.<br />This metric applies to NDI sources only.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
|  SourceVideoFrames  | The number of video frames received by the NDI source.<br />This metric applies to NDI sources only.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 

## Source metrics for CDI
<a name="monitor-with-cloudwatch-metrics-source-health-source-cdi"></a>

The following table lists CDI source metrics that AWS Elemental MediaConnect sends to CloudWatch.


| Metric | Description | 
| --- | --- | 
|  SourceDroppedPayloads  | Payloads that were lost during transit to MediaConnect from the source. A payload is a frame of video or an audio sample. Payloads can consist of multiple packets. Payload metrics are only applicable when using CDI. <br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
|  SourceLatePayloads  | Packets of a payload that arrive outside of the configured **Max sync buffer** time frame. A payload is a frame of video or an audio sample. Payloads can consist of multiple packets. Payload metrics are only applicable when using CDI. <br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
|  SourceTotalPayloads  | Total amount of payloads delivered to MediaConnect from the source. A payload is a frame of video or an audio sample. Payloads can consist of multiple packets. Payload metrics are only applicable when using CDI. <br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 

## Source metrics for router connections
<a name="monitor-with-cloudwatch-metrics-source-health-source-router"></a>

The following table lists source metrics that AWS Elemental MediaConnect sends to CloudWatch when a flow source receives content from a router output. 


| Metric | Description | 
| --- | --- | 
| SourceBitRate | The bitrate of the incoming (source) video.<br />Units: bits per second (bps)<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceContinuityCounter | The number of continuity counter errors in the transport stream.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceLatency | The stream latency of the source. Latency is the time it takes for data packets to travel from the source to MediaConnect.<br />Units: Milliseconds<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceNotRecoveredPackets | The number of packets that were lost during transit and were not recovered by error correction.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceRecoveredPackets | The number of packets that were recovered through retransmission.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceTotalPackets | The total number of packets that were received.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceUpTime | The number of seconds that the source has been active. If the source is disconnected or has a connection timeout, this metric resets to zero.<br />Units: Seconds<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 

In addition to the preceding metrics, all TR 101 290 Priority 1 and Priority 2 metrics are also published for router-connected sources. For details about those metrics, see [TR 101 290 Priority 1 metrics](#monitor-with-cloudwatch-metrics-source-health-p1) and [TR 101 290 Priority 2 metrics](#monitor-with-cloudwatch-metrics-source-health-p2).

## TR 101 290 Priority 1 metrics
<a name="monitor-with-cloudwatch-metrics-source-health-p1"></a>

The following table lists TR 101 290 Priority 1 metrics that AWS Elemental MediaConnect sends to CloudWatch.

 These metrics apply only to transport stream protocols. 


| Metric | Description | 
| --- | --- | 
| SourceContinuityCounter | The number of times that a continuity error occurred. This error indicates an incorrect packet order or lost packets.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourcePATError | The number of times that a program association table (PAT) error occurred. This error indicates that the PAT is missing. The PAT lists the programs that are available in a transport stream (TS) and points to the program map tables (PMTs). The decoder needs the PAT to do its job.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourcePIDError | The number of times that a packet identifier (PID) error occurred. This error indicates that a PID is missing its associated data stream. The PIDs are identifiers that provide the location of the video, audio, and data streams. This error can occur after the TS has been multiplexed and then remultiplexed.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourcePMTError | The number of times that a program map table (PMT) error occurred. This error happens when the PMT is not received at least every 500 milliseconds (ms). Each PMT contains a list of PIDs, which help decoders reassemble data. The decoder needs the PMTs to do its job.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceTSByteError | The number of times that a TS byte error occurred. This error indicates that the sync byte did not appear after the prescribed number of bytes.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceTSSyncLoss | The number of times that a TS sync loss error occurred. This error happens after two or more consecutive TS byte errors.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 

## TR 101 290 Priority 2 metrics
<a name="monitor-with-cloudwatch-metrics-source-health-p2"></a>

The following table lists TR 101 290 Priority 2 metrics that AWS Elemental MediaConnect sends to CloudWatch.

 These metrics apply only to transport stream protocols. 


| Metric | Description | 
| --- | --- | 
| SourceCATError | The number of times that a conditional access table (CAT) error occurred. This error indicates that the CAT is not present. The CAT tells the integrated receiver decoder (IRD) where to find management messages for the conditional access (CA) systems that are in use.<br />Units: Count<br />Valid dimensions: <br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceCRCError | The number of times that a cyclic redundancy check (CRC) error occurred. This error happens when a CRC determines that data is corrupted.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourcePCRAccuracyError | The number of times that a program clock register (PCR) accuracy error occurred. This error happens when the value of the transmitted PCR differs from what is expected by more than 500 nanoseconds (ns). When a stream is encoded, the encoder assigns periodic PCR values from the encoder's program clock. The decoder relies on these values to ensure that the stream is kept in sync.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourcePCRError | The number of times that a PCR error occurred. This error happens when PCR values are not sent frequently enough. The service relies on consistent, frequent PCRs to reset the local 27 MHz system clock. Although the error occurs when the interval exceeds 100 milliseconds (ms), best practices dictate that PCRs should be received at least every 40 ms. <br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourcePTSError | The number of times that a presentation timestamp (PTS) error occurred. This error happens when a presentation timestamp (PTS) is not received at least every 700 ms. This can occur if the PTS is sent less frequently or not at all. The most common cause of this error is when the TS is scrambled.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 
| SourceTransportError | The number of times that a primary transport error occurred. This error indicates that the TS packet is unusable. When this error occurs, ignore all other TR 101 290 errors for this packet.<br />Units: Count<br />Valid dimensions:<br />+  Source ARN <br />+  Flow ARN <br />+  Availability Zone <br />+  All flows  | 