

# SRT input metrics

SRT input metrics relate to Secure Reliable Transport (SRT) inputs (SRT caller inputs and SRT listener inputs) that MediaLive receives.

While an SRT input is disconnected, the SRT gauge metrics (jitter, packet loss percentage, and round trip time) report 0. Use [SRT input connected](#eml-metrics-srt-input-connected) to tell a healthy 0 from a disconnected input.

For the number of seconds in which an SRT input contained unrecoverable packets, see [Channel input error seconds](eml-metrics-input-metrics.md#eml-metrics-input-error-seconds).

If the channel implements automatic input failover, MediaLive reports each of these metrics separately for each input in the failover pair. Follow this guideline:
+ For a channel that implements automatic input failover, we recommend that you choose the dimension set that includes the ActiveInputFailoverLabel dimension, so that you get data for only one input. 
+ For a channel that doesn't implement automatic input failover, don't include the ActiveInputFailoverLabel dimension set. The metric won't report any data.

**Topics**
+ [SRT input ARQ recovered packets](#eml-metrics-srt-input-arq-recovered)
+ [SRT input connected](#eml-metrics-srt-input-connected)
+ [SRT input disconnections](#eml-metrics-srt-input-disconnections)
+ [SRT input dropped packets](#eml-metrics-srt-input-dropped)
+ [SRT input jitter](#eml-metrics-srt-input-jitter)
+ [SRT input not recovered packets](#eml-metrics-srt-input-not-recovered)
+ [SRT input packet loss percentage](#eml-metrics-srt-input-packet-loss-percent)
+ [SRT input received packets](#eml-metrics-srt-input-received)
+ [SRT input round trip time](#eml-metrics-srt-input-round-trip-time)

## SRT input ARQ recovered packets
<a name="eml-metrics-srt-input-arq-recovered"></a>

The number of SRT packets that were initially missing and then arrived in time, usually because SRT retransmitted them. *ARQ* (automatic repeat request) is the retransmission mechanism that SRT uses to recover missing packets.

MediaLive calculates this value on a sampling window that is four times the negotiated SRT latency, with a minimum of 1 second and a maximum of 60 seconds. Datapoints therefore arrive in bursts. Use this metric to look at trends over longer periods, rather than second by second. A connection that lasts less than one sampling window reports no recovered packets.

Over a long period, Dropped packets = ARQ recovered packets \+ Not recovered packets. Over short periods the values might not add up exactly, because ARQ recovered packets is calculated on a longer sampling window.

This metric is useful for confirming that SRT retransmission is recovering packets that the network drops.

**Details:**
+ Name: SrtInputArqRecoveredPacketCount
+ Units: Count.
+ Meaning of zero: No missing packets arrived in time during the period. This value can also occur if a sampling window hasn't completed yet.
+ Meaning of no datapoints: There are no SRT inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## SRT input connected
<a name="eml-metrics-srt-input-connected"></a>

An indicator of whether the SRT input is connected to the upstream system. A value of 1 means that the SRT connection is established. A value of 0 means that the input isn't connected.

While the value of this metric is 0, the SRT gauge metrics ([SRT input jitter](#eml-metrics-srt-input-jitter), [SRT input packet loss percentage](#eml-metrics-srt-input-packet-loss-percent), and [SRT input round trip time](#eml-metrics-srt-input-round-trip-time)) report 0. In this case, 0 doesn't mean that the connection is healthy. Read those metrics together with this metric. For example, set up alarms on those metrics that apply only when SrtInputConnected is 1. The SRT packet count metrics stop increasing while the input is disconnected.

This metric is useful for detecting when the SRT connection to the upstream system has ended, for example because the upstream system closed the connection or the network path failed.

**Details:**
+ Name: SrtInputConnected
+ Units: None.
+ Meaning of zero: False (the SRT input isn't connected).
+ Meaning of no datapoints: There are no SRT inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Minimum (the input was disconnected at some point in the period) or Maximum (the input was connected at some point in the period).

## SRT input disconnections
<a name="eml-metrics-srt-input-disconnections"></a>

The number of times that the source status changed from connected to disconnected.

An established SRT connection ends when the upstream system closes it, or when the SRT protocol closes it because it has received nothing from the upstream system, not even keepalive packets, for about 5 seconds. This usually means that the upstream system or the network path failed. A pause in content on a connection that stays open doesn't count as a disconnection.

MediaLive reports this metric even while the input remains disconnected.

This metric is useful for identifying an unstable connection between MediaLive and the upstream system.

**Details:**
+ Name: SrtInputDisconnectionCount
+ Units: Count.
+ Meaning of zero: The input didn't lose its connection during the period.
+ Meaning of no datapoints: There are no SRT inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## SRT input dropped packets
<a name="eml-metrics-srt-input-dropped"></a>

The number of SRT packets that were lost during transit. This value is measured before any error correction takes place, so it might include packets that SRT later recovered.

*Dropped* means packets that SRT detected as missing from the stream (a gap in packet sequence numbers). Each missing packet is counted once, whether SRT later recovered it by retransmission or the packet simply arrived late.

Over a long period, Dropped packets = ARQ recovered packets \+ Not recovered packets. Over short periods the values might not add up exactly, because ARQ recovered packets is calculated on a longer sampling window.

This metric is useful for monitoring the condition of the network between MediaLive and the upstream system. To find out whether dropped packets were lost from the input, look at [SRT input not recovered packets](#eml-metrics-srt-input-not-recovered).

**Details:**
+ Name: SrtInputDroppedPacketCount
+ Units: Count.
+ Meaning of zero: An SRT input was being ingested and no packets were lost during transit.
+ Meaning of no datapoints: There are no SRT inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## SRT input jitter
<a name="eml-metrics-srt-input-jitter"></a>

The longest gap between consecutive packet arrivals during the most recent 1-second window. This value reflects both how evenly the upstream system sends packets and variation that the network adds.

This metric is a measurement of the time between packet arrivals. It isn't the jitter that is defined in RFC 3550. If the connection stays up but packets stop arriving, the value drops back to 0.

This metric reports 0 while the input is disconnected. To tell a healthy 0 from a disconnected input, see [SRT input connected](#eml-metrics-srt-input-connected).

This metric is useful for spotting bursty delivery from the upstream system or the network.

**Details:**
+ Name: SrtInputJitterMs
+ Units: Milliseconds.
+ Meaning of zero: No packets arrived during the window, or the input isn't connected.
+ Meaning of no datapoints: There are no SRT inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Maximum.

## SRT input not recovered packets
<a name="eml-metrics-srt-input-not-recovered"></a>

The number of SRT packets that were lost during transit and that error correction didn't recover. *Not recovered* means packets that SRT couldn't recover by retransmission before the SRT latency expired.

Over a long period, Dropped packets = ARQ recovered packets \+ Not recovered packets. Over short periods the values might not add up exactly, because ARQ recovered packets is calculated on a longer sampling window.

This metric is useful for detecting content loss. If this metric is non-zero, content was lost from the input. If the number of dropped packets is high but the number of not recovered packets is low, SRT retransmission is working. If this metric is persistently non-zero, consider increasing the SRT latency.

**Details:**
+ Name: SrtInputNotRecoveredPacketCount
+ Units: Count.
+ Meaning of zero: No packets were permanently lost.
+ Meaning of no datapoints: There are no SRT inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## SRT input packet loss percentage
<a name="eml-metrics-srt-input-packet-loss-percent"></a>

The percentage of SRT packets that were lost during transit, even if SRT later recovered them, measured over 1-second windows.

This percentage includes packets that SRT later recovered by retransmission. It therefore reflects network conditions, rather than content that was lost from the input.

This metric reports 0 while the input is disconnected. To tell a healthy 0 from a disconnected input, see [SRT input connected](#eml-metrics-srt-input-connected).

This metric is useful for monitoring the condition of the network between MediaLive and the upstream system.

**Details:**
+ Name: SrtInputPacketLossPercent
+ Units: Percent.
+ Meaning of zero: No packets were lost during transit, or the input isn't connected.
+ Meaning of no datapoints: There are no SRT inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Maximum (peak loss) or Average.

## SRT input received packets
<a name="eml-metrics-srt-input-received"></a>

The number of unique SRT packets received. If a packet is retransmitted, MediaLive counts it once.

This metric is useful for confirming that MediaLive is receiving content from the upstream system.

**Details:**
+ Name: SrtInputReceivedPacketCount
+ Units: Count.
+ Meaning of zero: An SRT input is connected, but no packets were received during the period.
+ Meaning of no datapoints: There are no SRT inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## SRT input round trip time
<a name="eml-metrics-srt-input-round-trip-time"></a>

The estimate by SRT of the round trip time between MediaLive and the upstream system.

This metric reports 0 while the input is disconnected. To tell a healthy 0 from a disconnected input, see [SRT input connected](#eml-metrics-srt-input-connected).

This metric is useful for choosing the SRT latency. SRT guidance is to set the latency to several times the round trip time. This metric is also useful for spotting changes in the network path.

**Details:**
+ Name: SrtInputRoundTripTimeMs
+ Units: Milliseconds.
+ Meaning of zero: The input isn't connected.
+ Meaning of no datapoints: There are no SRT inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Average or Maximum.