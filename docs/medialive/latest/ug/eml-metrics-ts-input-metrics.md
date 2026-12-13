

# MPEG-TS input metrics

MPEG-TS input metrics relate to the MPEG transport stream that MediaLive receives in an input. They report problems in the transport stream itself, such as missing tables, timing errors, and corrupted packets.

Most of these metrics are based on the measurement guidelines in ETSI TR 101 290 (Measurement guidelines for DVB systems). Each metric description identifies the TR 101 290 indicator that it is based on, and how MediaLive differs from the indicator, if it does.

The metrics that detect missing content (PAT errors, PMT errors, PID errors, and PTS errors) are evaluated only while MediaLive is receiving packets. If the input stops completely, these metrics don't increase. Use the input loss and connection metrics for the input type to detect a complete loss of input.

If the channel implements automatic input failover, MediaLive reports each of these metrics separately for each input in the failover pair. Follow this guideline:
+ For a channel that implements automatic input failover, we recommend that you choose the dimension set that includes the ActiveInputFailoverLabel dimension, so that you get data for only one input. 
+ For a channel that doesn't implement automatic input failover, don't include the ActiveInputFailoverLabel dimension set. The metric won't report any data.

**Topics**
+ [MPEG-TS input bitrate](#eml-metrics-ts-input-bitrate)
+ [MPEG-TS input continuity counter errors](#eml-metrics-ts-input-continuity-counter-errors)
+ [MPEG-TS input PAT errors](#eml-metrics-ts-input-pat-errors)
+ [MPEG-TS input PCR errors](#eml-metrics-ts-input-pcr-errors)
+ [MPEG-TS input PCR jitter](#eml-metrics-ts-input-pcr-jitter)
+ [MPEG-TS input PCR offset](#eml-metrics-ts-input-pcr-offset)
+ [MPEG-TS input PID errors](#eml-metrics-ts-input-pid-errors)
+ [MPEG-TS input PMT errors](#eml-metrics-ts-input-pmt-errors)
+ [MPEG-TS input PTS errors](#eml-metrics-ts-input-pts-errors)
+ [MPEG-TS input sync loss](#eml-metrics-ts-input-sync-loss)
+ [MPEG-TS input transport errors](#eml-metrics-ts-input-transport-errors)

## MPEG-TS input bitrate
<a name="eml-metrics-ts-input-bitrate"></a>

The number of bits that MediaLive received in the input. Each datapoint covers one second, so you can use this metric to estimate the input bitrate: the Average statistic gives the average number of bits received per second over the period.

This value counts only the data that arrived. If packets are lost before they reach MediaLive, the value is lower than the bitrate that the upstream system sent.

This metric applies only to inputs that MediaLive receives as a live stream. It isn't reported for file inputs.

This metric is useful for confirming that the input is arriving at the expected bitrate.

**Details:**
+ Name: TsInputBitrate
+ Units: Count.
+ Each datapoint is the number of bits received in one second, so the value is in bits per second.
+ Meaning of zero: No data was received.
+ Meaning of no datapoints: There are no MPEG-TS inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover. Or the input is a file input.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Average, for bits per second. Use Sum for the total number of bits received in the period.

## MPEG-TS input continuity counter errors
<a name="eml-metrics-ts-input-continuity-counter-errors"></a>

The number of transport stream packets whose continuity counter is out of sequence. An out-of-sequence continuity counter indicates that packets were lost or duplicated, or that they arrived out of order. Each out-of-sequence packet is counted.

This metric is based on the ETSI TR 101 290 first priority indicator Continuity\_count\_error.

MediaLive doesn't count a continuity counter step in a packet that signals a discontinuity (the discontinuity\_indicator in the adaptation field).

This metric is useful for detecting packet loss in the network path between the upstream system and MediaLive.

**Details:**
+ Name: TsInputContinuityCounterErrors
+ Units: Count.
+ Meaning of zero: There were no continuity counter errors.
+ Meaning of no datapoints: There are no MPEG-TS inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## MPEG-TS input PAT errors
<a name="eml-metrics-ts-input-pat-errors"></a>

The number of problems with the program association table (PAT) on packet identifier (PID) 0. MediaLive counts these problems:
+ A PAT section with a table\_id other than 0x00. Each such section is counted.
+ A scrambled packet on PID 0. Each scrambled packet is counted.
+ No packets on PID 0 for 0.5 seconds or more. This is counted once, however long the PAT stays missing. MediaLive counts it again only if packets on PID 0 return and then go missing again.

This metric is based on the ETSI TR 101 290 first priority indicator PAT\_error.

This metric is useful for detecting an upstream system that has stopped sending the PAT or is sending it incorrectly. Without a PAT, MediaLive can't find the programs in the transport stream.

**Details:**
+ Name: TsInputPatErrors
+ Units: Count.
+ Meaning of zero: There were no PAT errors.
+ Meaning of no datapoints: There are no MPEG-TS inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## MPEG-TS input PCR errors
<a name="eml-metrics-ts-input-pcr-errors"></a>

The number of times that the difference between two consecutive program clock reference (PCR) values on a PCR packet identifier (PID) is more than 100 ms, and the stream doesn't signal a discontinuity. Each such gap is counted.

This metric is based on the ETSI TR 101 290 second priority indicator PCR\_discontinuity\_indicator\_error. MediaLive doesn't check the PCR repetition interval (PCR\_repetition\_error).

This metric is useful for detecting jumps in the stream timing that the upstream system didn't signal.

**Details:**
+ Name: TsInputPcrErrors
+ Units: Count.
+ Meaning of zero: There were no PCR errors.
+ Meaning of no datapoints: There are no MPEG-TS inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## MPEG-TS input PCR jitter
<a name="eml-metrics-ts-input-pcr-jitter"></a>

The worst-case variation in the arrival time of program clock reference (PCR) values, measured over intervals of approximately 1 second. If the input contains more than one program, the value is for the program with the largest jitter.

The value is the difference between when a PCR packet arrived and when it should have arrived, based on the previous PCR packet in the same program. A positive value means that the PCR packet arrived later than its PCR value indicates. A negative value means that it arrived earlier. In each interval, MediaLive reports the value with the largest magnitude.

This metric is related to the PCR overall jitter measurement (PCR\_OJ) in ETSI TR 101 290, but MediaLive measures it from the intervals between PCR arrivals, rather than with the filtered measurement that TR 101 290 describes.

This metric applies only to inputs that MediaLive receives as a live stream. It isn't reported for file inputs.

If the input stops, this metric might continue to report the last measured value. Check that the input is being received before you act on this value.

This metric is useful for detecting uneven delivery of the transport stream, for example because of network congestion.

**Details:**
+ Name: TsInputPcrJitterMs
+ Units: Milliseconds.
+ Meaning of zero: The PCR values arrived exactly on schedule.
+ Meaning of no datapoints: There are no MPEG-TS inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover. Or the input is a file input.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Maximum and Minimum. Use both statistics to see the variation in both directions.

## MPEG-TS input PCR offset
<a name="eml-metrics-ts-input-pcr-offset"></a>

The difference between how far the program clock reference (PCR) in the stream has advanced and how far the MediaLive system clock has advanced. The measurement starts from the first PCR that MediaLive received. The value is the average of the last 100 PCR samples, for the program with the largest offset. MediaLive restarts the measurement from 0 when the stream signals a PCR discontinuity or the PCR jumps unexpectedly.

This metric measures how the two clocks change relative to each other. It can't tell which clock is wrong. A positive value means that the source clock has advanced more than the MediaLive clock. A negative value means that it has advanced less. A value that keeps growing in either direction means that the two clocks run at different rates. For example, a value that keeps growing more positive can mean that the source clock runs fast or that the MediaLive clock runs slow.

This metric applies only to inputs that MediaLive receives as a live stream. It isn't reported for file inputs.

If the input stops, this metric might continue to report the last measured value. Check that the input is being received before you act on this value.

This metric is useful for detecting clock drift.

**Details:**
+ Name: TsInputPcrOffsetMs
+ Units: Milliseconds.
+ Meaning of zero: The source clock and the MediaLive clock have advanced by the same amount.
+ Meaning of no datapoints: There are no MPEG-TS inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover. Or the input is a file input.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Average or Maximum.

## MPEG-TS input PID errors
<a name="eml-metrics-ts-input-pid-errors"></a>

The number of times that an audio or video packet identifier (PID) stopped arriving for 5 seconds or more. Each PID is counted once, however long it stays missing. MediaLive counts it again only if packets on that PID return and then stop again. If several PIDs stop at the same time, each PID is counted.

This metric is based on the ETSI TR 101 290 first priority indicator PID\_error. ETSI TR 101 290 leaves the time limit to the implementer and recommends no more than 5 seconds for video and audio PIDs. PIDs that carry other content, such as subtitles and data, can legitimately arrive at irregular or long intervals. For these PIDs, a fixed time limit would report false errors. For this reason, MediaLive uses a 5-second limit and checks only video and audio PIDs.

MediaLive doesn't check a PID until its first packet arrives, and stops checking a PID that is removed from the program map table (PMT) or whose program is removed from the program association table (PAT).

This metric applies only to inputs that MediaLive receives as a live stream. It isn't reported for file inputs.

This metric is useful for detecting an upstream system that has stopped sending an audio or video stream that the PMT still lists.

**Details:**
+ Name: TsInputPidErrors
+ Units: Count.
+ Meaning of zero: There were no PID errors.
+ Meaning of no datapoints: There are no MPEG-TS inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover. Or the input is a file input.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## MPEG-TS input PMT errors
<a name="eml-metrics-ts-input-pmt-errors"></a>

The number of problems with a program map table (PMT). MediaLive counts these problems:
+ A scrambled packet on the PMT packet identifier (PID) of a program. Each scrambled packet is counted.
+ No packets on the PMT PID of a program for 0.5 seconds or more. This is counted once for each program, however long the PMT stays missing. MediaLive counts it again only if the PMT returns and then goes missing again.

If several programs lose their PMT at the same time, each program is counted.

This metric is based on the ETSI TR 101 290 first priority indicator PMT\_error.

This metric is useful for detecting an upstream system that has stopped sending the PMT for a program. Without a PMT, MediaLive can't find the audio and video streams in the program.

**Details:**
+ Name: TsInputPmtErrors
+ Units: Count.
+ Meaning of zero: There were no PMT errors.
+ Meaning of no datapoints: There are no MPEG-TS inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## MPEG-TS input PTS errors
<a name="eml-metrics-ts-input-pts-errors"></a>

The number of times that an audio or video packet identifier (PID) went more than 700 ms without a presentation timestamp (PTS). Each PID is counted once, however long the PTS stays missing. MediaLive counts it again only after a PTS arrives on that PID and then stops again. If several PIDs are affected at the same time, each PID is counted.

This metric is based on the ETSI TR 101 290 second priority indicator PTS\_error.

MediaLive doesn't check scrambled streams. MediaLive also doesn't check video streams that have a frame interval of 700 ms or more, or video streams for which the low video frame rate input setting is enabled.

This metric applies only to inputs that MediaLive receives as a live stream. It isn't reported for file inputs.

This metric is useful for detecting audio or video streams that are missing timing information.

**Details:**
+ Name: TsInputPtsErrors
+ Units: Count.
+ Meaning of zero: There were no PTS errors.
+ Meaning of no datapoints: There are no MPEG-TS inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover. Or the input is a file input.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## MPEG-TS input sync loss
<a name="eml-metrics-ts-input-sync-loss"></a>

The number of times that MediaLive lost synchronization with the transport stream. Synchronization is lost when two or more consecutive packets have a corrupted sync byte, and it is regained after five consecutive correct sync bytes. Each loss of synchronization is counted once, however long it lasts.

This metric is based on the ETSI TR 101 290 first priority indicator TS\_sync\_loss.

This metric is useful for detecting a transport stream that is corrupted or isn't a valid transport stream.

**Details:**
+ Name: TsInputSyncLossCount
+ Units: Count.
+ Meaning of zero: There was no sync loss.
+ Meaning of no datapoints: There are no MPEG-TS inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.

## MPEG-TS input transport errors
<a name="eml-metrics-ts-input-transport-errors"></a>

The number of packets that have the transport\_error\_indicator bit set in the packet header. This bit means that an upstream device detected an uncorrectable error in the packet. Each such packet is counted.

This metric is based on the ETSI TR 101 290 second priority indicator Transport\_error.

This metric is useful for detecting errors that occurred upstream of MediaLive, for example in a satellite or terrestrial receiver.

**Details:**
+ Name: TsInputTransportErrors
+ Units: Count.
+ Meaning of zero: There were no transport errors.
+ Meaning of no datapoints: There are no MPEG-TS inputs active or being prepared (by the schedule). Or you included the ActiveInputFailoverLabel in a channel that isn't set up for automatic input failover.
+ Supported dimension sets: 

  ChannelId, Pipeline

  ActiveInputFailoverLabel, ChannelId, Pipeline
+ Recommended statistic: Sum.