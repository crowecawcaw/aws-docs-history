

# Understand telemetry data

 Telemetry data is delivered as Base64-encoded JSON records to your Kinesis Data Streams stream. Each record contains information collected during your satellite contact, including metadata about the contact and the sampled telemetry measurements. 

## Data format overview
<a name="telemetry.understanding-data.format"></a>

 Each telemetry record contains the following components: 

Telemetry type and version  
 Identifies the specific type of telemetry data and its schema version. This allows you to parse different telemetry types appropriately. For more information about schema versioning, see [Schema versioning and evolution](#telemetry.understanding-data.schema-evolution). 

Telemetry timestamp  
 The `telemetryTimestamp` field. The time that AWS Ground Station published the record. Use this field to sort records of all telemetry types in one order. This field is present in all telemetry types except version 1.0.0 of `POINTING` and `TRACKING`. For more information, see [Timestamps](#telemetry.understanding-data.timestamps). 

Scope ID  
 A unique identifier for the scope of the telemetry. You can use it to correlate telemetry data with specific contacts. 

Metadata  
 Identifiers of the AWS Ground Station resources that the record is about. Each field in the `metadata` block is an identifier that you can use with the AWS Ground Station API. `POINTING` and `TRACKING` records identify the ground station, satellite, and contact. Dataflow telemetry identifies the contact and the dataflow. For more information, see [Correlate telemetry with contact dataflows](#telemetry.understanding-data.correlate-dataflows). 

Data  
 The sampled telemetry measurements specific to the telemetry type. In all telemetry types except version 1.0.0 of `POINTING` and `TRACKING`, the `data` block also contains `collectTimestamp` and `coherent`. 

 Telemetry records are delivered to your Kinesis Data Streams stream with a partition key in the following format: 

```
SCOPE#{{scopeId}}#TELEMETRY_ID#{{telemetryId}}#TELEMETRY_VERSION#{{telemetryVersion}}
```

 With this partition key, all telemetry of one type for one contact goes to the same shard in your Kinesis Data Streams stream. As a result, the records of that type for that contact are usually in order. 

## Telemetry types and versions
<a name="telemetry.understanding-data.types"></a>

 The following table lists the telemetry types that AWS Ground Station delivers, their current schema versions, and where each type is described. 


| Telemetry type | Versions | Delivered for | More information | 
| --- | --- | --- | --- | 
| POINTING | 1.0.0, 1.1.0 | Each contact | [POINTING](telemetry.pointing.md) | 
| TRACKING | 1.0.0, 1.1.0 | Each contact where the autotrack capability is available at the antenna. Version 1.0.0 only when autotrack is used. | [TRACKING](telemetry.tracking.md) | 
| ANTENNA\_DOWNLINK\_ADC | 1.0.0 | Each antenna-downlink dataflow that uses an AntennaDownlinkConfig. This schema isn't currently available for dataflows that use an AntennaDownlinkDemodDecodeConfig. | [ANTENNA\_DOWNLINK\_ADC](telemetry.antenna-downlink-adc.md) | 
| ANTENNA\_DOWNLINK\_ADC\_SPECTRUM | 1.0.0 | Each antenna-downlink dataflow that uses an AntennaDownlinkConfig. This schema isn't currently available for dataflows that use an AntennaDownlinkDemodDecodeConfig. | [ANTENNA\_DOWNLINK\_ADC\_SPECTRUM](telemetry.antenna-downlink-adc-spectrum.md) | 
| ANTENNA\_UPLINK\_DAC | 1.0.0 | Each antenna-uplink dataflow | [ANTENNA\_UPLINK\_DAC](telemetry.antenna-uplink-dac.md) | 
| ANTENNA\_UPLINK\_AMPLIFICATION | 1.0.0 | Each antenna-uplink dataflow | [ANTENNA\_UPLINK\_AMPLIFICATION](telemetry.antenna-uplink-amplification.md) | 
| UPLINK\_ECHO\_ADC | 1.0.0 | Each antenna-uplink-echo dataflow | [UPLINK\_ECHO\_ADC](telemetry.uplink-echo-adc.md) | 
| UPLINK\_ECHO\_ADC\_SPECTRUM | 1.0.0 | Each antenna-uplink-echo dataflow | [UPLINK\_ECHO\_ADC\_SPECTRUM](telemetry.uplink-echo-adc-spectrum.md) | 

 Some AWS Ground Station Dedicated Antennas don't deliver all telemetry types. For more information, see the page for each telemetry type. 

 You don't need to change your configuration to receive new telemetry types or versions. All contacts that use a telemetry-enabled mission profile receive them. For more information, see [Schema versioning and evolution](#telemetry.understanding-data.schema-evolution). 

## Example: telemetry for a mission profile
<a name="telemetry.understanding-data.example"></a>

 This example shows the telemetry that one contact delivers. The contact uses a mission profile with a TelemetrySinkConfig, a tracking config that enables autotrack, and the following dataflows. 


| Dataflow | Configuration | 
| --- | --- | 
| antenna-downlink | S band, 2250 MHz center frequency, 20 MHz bandwidth, RHCP polarization, digitized delivery | 
| antenna-uplink | S band, 2050 MHz center frequency, RHCP polarization | 
| antenna-uplink-echo | The echo of the antenna uplink | 

 The following table shows the telemetry that the contact delivers. The example assumes a ground station that delivers all telemetry types and an antenna with the autotrack capability. The **Record streams** column shows how many separate sequences of records you receive for each type, one for each version and dataflow. 


| Telemetry type | Versions | Records for | Metadata fields | Record streams | 
| --- | --- | --- | --- | --- | 
| POINTING | 1.0.0, 1.1.0 | The contact | groundStation, satelliteId, contactId | 2 | 
| TRACKING | 1.0.0, 1.1.0 | The contact | groundStation, satelliteId, contactId | 2 | 
| ANTENNA\_DOWNLINK\_ADC | 1.0.0 | The antenna-downlink dataflow | contactId, dataflowId | 1 | 
| ANTENNA\_DOWNLINK\_ADC\_SPECTRUM | 1.0.0 | The antenna-downlink dataflow | contactId, dataflowId | 1 | 
| ANTENNA\_UPLINK\_DAC | 1.0.0 | The antenna-uplink dataflow | contactId, dataflowId | 1 | 
| ANTENNA\_UPLINK\_AMPLIFICATION | 1.0.0 | The antenna-uplink dataflow | contactId, dataflowId | 1 | 
| UPLINK\_ECHO\_ADC | 1.0.0 | The antenna-uplink-echo dataflow | contactId, dataflowId | 1 | 
| UPLINK\_ECHO\_ADC\_SPECTRUM | 1.0.0 | The antenna-uplink-echo dataflow | contactId, dataflowId | 1 | 

 In total, the contact delivers 10 record streams. `TRACKING` version 1.0.0 is delivered only while the antenna uses autotrack. 

 Records about different dataflows have the same `contactId` and a different `dataflowId`. The following example shows the `metadata` blocks of an `ANTENNA_DOWNLINK_ADC` record and an `UPLINK_ECHO_ADC` record from the same contact. 

```
"metadata": {
  "contactId": "12345678-1234-1234-1234-123456789012",
  "dataflowId": "87654321-4321-4321-4321-210987654321"
}

"metadata": {
  "contactId": "12345678-1234-1234-1234-123456789012",
  "dataflowId": "11111111-2222-3333-4444-555555555555"
}
```

 If your mission profile has more than one `antenna-downlink` dataflow, you receive a separate record stream of each antenna downlink type for each dataflow. These records have the same `telemetryTypeAndVersion` and a different `dataflowId`. 

 To find out which dataflow each `dataflowId` identifies, see [Correlate telemetry with contact dataflows](#telemetry.understanding-data.correlate-dataflows). 

## Timestamps
<a name="telemetry.understanding-data.timestamps"></a>

 A telemetry record can contain up to three timestamps. Each timestamp comes from a different clock and has a different use. All timestamps use ISO 8601 format in UTC with millisecond precision, for example `2026-12-08T12:00:00.123Z`. AWS Ground Station truncates timestamps to milliseconds. It doesn't round them. 

The following table describes each timestamp.


| Field | Location | Clock | Description | 
| --- | --- | --- | --- | 
| telemetryTimestamp | Top level of the record | AWS Ground Station publisher clock | The time that AWS Ground Station published the record. This field has the same location in all telemetry types. Use it to sort records of different types in one order. | 
| collectTimestamp | data block | AWS Ground Station collector clock | The time that AWS Ground Station read the values from the antenna hardware. If the values in a record were read at different times, this is the oldest time. | 
| sampleTimestamp | data block | Ground station hardware clock | The time that the hardware reports for the values in the record. When this field is present in a record where coherent is true, it applies to all values in the data block. When coherent is false, the page for each telemetry type tells you which values it applies to. This field is absent from telemetry types or records where the hardware doesn't report a clock that applies to all values. | 

 AWS Ground Station synchronizes the publisher clock and the collector clock with Network Time Protocol (NTP). The hardware clock is independent of these clocks. If the hardware clock has an error, `sampleTimestamp` can be different from `collectTimestamp` by more than the normal delay. 

**Note**  
 Version 1.0.0 of `POINTING` and `TRACKING` contains only `sampleTimestamp`. 

## Coherency
<a name="telemetry.understanding-data.coherency"></a>

 The `data` block of each record contains a Boolean `coherent` field. This field tells you if you can compare the values in the record as measurements from the same time. 

 A record is *coherent* when AWS Ground Station reads all values in one transaction from the antenna hardware. A record is also coherent if a value can't change during the contact. For example, the polarization of an uplink is set for the full contact. 
+  When `coherent` is `true`, all values in the `data` block describe the same time. 
+  When `coherent` is `false`, AWS Ground Station read the values in more than one transaction. Don't assume that the values describe exactly the same time. 

 A coherent record doesn't always contain `sampleTimestamp`. If a coherent record contains `sampleTimestamp`, the timestamp applies to all values in the record. 

 The value of `coherent` depends on the telemetry type and the antenna hardware. The antenna hardware can be different at AWS Ground Station Dedicated Antennas. The page for each telemetry type tells you the expected value. 

**Note**  
 Version 1.0.0 of `POINTING` and `TRACKING` doesn't contain `coherent`. 

## Units and optional fields
<a name="telemetry.understanding-data.fields"></a>

 **Units** 

 Field names don't include units. The section for each telemetry type gives the unit of each numeric field. The unit of a numeric field doesn't change in a schema version, with one exception. In spectrum telemetry, `powerValuesUnit` gives the unit of `powerValues`, and this unit can change. If AWS Ground Station changes the unit of any other field, it releases a new major version. 

 **Optional fields** 

 The **Optional** column in the data fields table of each telemetry type shows if a field is optional. A field marked **No** is in every record of that type and version. A field marked **Yes** can be absent. 

 AWS Ground Station doesn't include an optional field in a record when there is no valid value for it. AWS Ground Station doesn't send `null` or a placeholder value, such as `0` or `-1`. A field can be absent for the following reasons: 
+ The antenna hardware for your contact doesn't report the value.
+ The value doesn't apply to the current state of the hardware.

 The fields that are present can be different between contacts at different ground stations. They can also be different between records in the same contact. Make sure that your application can process records that don't contain the optional fields. 

 **Maps** 

 Some fields are maps with string keys, for example `trackReceivers` in `TRACKING`. A map doesn't always contain all possible keys. The order of the keys isn't guaranteed. 

## Correlate telemetry with contact dataflows
<a name="telemetry.understanding-data.correlate-dataflows"></a>

 A contact can have more than one dataflow, for example a downlink dataflow and an uplink dataflow. Downlink, uplink, and uplink echo telemetry records apply to one dataflow. To find the dataflow for a record, use the `dataflowId` field in the `metadata` block. 

 The `metadata` block of dataflow telemetry contains the following fields: 

contactId  
The identifier of the contact.

dataflowId  
The identifier of the dataflow in the contact.

 **To find the dataflow for a telemetry record** 

1.  Call the [DescribeContact](https://docs.aws.amazon.com/ground-station/latest/APIReference/API_DescribeContact.html) API with the `contactId` from the record. 

   ```
   aws groundstation describe-contact \
       --contact-id {{contact-id}}
   ```

1.  In the response, find the entry in `dataflowList` where `dataflowId` is equal to the `dataflowId` from the record. 

1.  Use the `source` and `destination` of that entry to identify the configs for the dataflow. For more information, see [DataflowDetail](https://docs.aws.amazon.com/ground-station/latest/APIReference/API_DataflowDetail.html) in the *AWS Ground Station API Reference*. 

 The following example shows part of a `DescribeContact` response. 

```
{
  "contactId": "12345678-1234-1234-1234-123456789012",
  "dataflowList": [
    {
      "dataflowId": "87654321-4321-4321-4321-210987654321",
      "source": {
        "configType": "antenna-downlink",
        "configId": "11111111-2222-3333-4444-555555555555"
      },
      "destination": {
        "configType": "dataflow-endpoint",
        "configId": "66666666-7777-8888-9999-000000000000"
      }
    }
  ]
}
```

 In this example, a telemetry record with `dataflowId` equal to `87654321-4321-4321-4321-210987654321` describes the antenna downlink dataflow. 

## Reading data from Kinesis Data Streams stream
<a name="telemetry.understanding-data.reading"></a>

 Telemetry data is delivered to your Kinesis Data Streams stream and can be consumed using standard stream consumption patterns. When reading data from your stream, keep the following considerations in mind. 

 **Base64 decoding** 

 Data in Kinesis Data Streams stream is Base64-encoded. You must decode the data before parsing it as JSON. For more information, see [ Working with Amazon Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/working-with-streams.html). 

 **Using the Kinesis Data Streams Data Viewer** 

 For quick access to your telemetry data, the Kinesis Data Streams stream console offers a Data Viewer feature. When using this feature: 
+  Telemetry delivery can occur to any shard within your stream. 
+  The default starting position reads from the latest records in the shard. 
+  You might need to adjust the selected shard and use the "At timestamp" starting position to view received records. 

 **Using the Kinesis Client Library** 

 The Kinesis Client Library (KCL) manages many of the complexities associated with consuming data from Kinesis Data Streams stream, including shard management, checkpointing, and load balancing. We recommend using KCL for production telemetry consumption applications. 

 For more information, see [Developing Consumers Using the Kinesis Client Library](https://docs.aws.amazon.com/streams/latest/dev/kcl.html). 

 **Best practices for consumption** 
+  **Minimize latency** - Use Enhanced Fan-Out to read from Kinesis Data Streams stream with dedicated throughput and lower latency compared to polling. For more information, see [ Developing Enhanced Fan-Out Consumers](https://docs.aws.amazon.com/streams/latest/dev/enhanced-consumers.html). 
+  **Dedicated stream** - Use a dedicated Kinesis Data Streams stream for your AWS Ground Station telemetry integration. Sharing a stream with other applications can cause write throughput saturation and telemetry delivery failures. 
+  **On-demand capacity** - Deploy your Kinesis Data Streams stream in on-demand provisioning mode to allow automatic scaling of shards based on throughput. 
+  **Monitor throughput** - Monitor your stream for throttling using CloudWatch metrics. For more information, see [ Monitoring Amazon Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/monitoring-with-cloudwatch.html). 

## Schema versioning and evolution
<a name="telemetry.understanding-data.schema-evolution"></a>

 The `telemetryVersion` field in each record indicates the schema version. Telemetry schema versions follow semantic versioning. Each version has three numbers, in the format {{major}}.{{minor}}.{{patch}}. A new minor or patch version is backward compatible. An application that processes the earlier version can process the new version without changes. A new major version isn't backward compatible. 

 **Version numbers** 

 The following table shows which number AWS Ground Station increases for each type of change. 


| Number | Type of change | 
| --- | --- | 
| Major | A change that isn't backward compatible. For example:<br />+ A field is removed.<br />+ The type of a field changes.<br />+ The meaning or unit of a field changes.<br />+ A required field becomes optional. | 
| Minor | A backward compatible change. For example:<br />+ A field is added.<br />+ An optional field becomes required.<br />+ AWS Ground Station changes how it populates a field without a change to the meaning of the field. | 
| Patch | A backward compatible bug fix that corrects data that AWS Ground Station delivered incorrectly. | 

 Make sure that your application ignores fields that it doesn't recognize, and doesn't fail when an optional field is absent. 

 **How new versions arrive in your stream** 

 AWS Ground Station delivers new telemetry types and versions automatically. You don't need to change your mission profile or your TelemetrySinkConfig. When AWS Ground Station releases a new version of a telemetry type, it usually delivers both the new version and the earlier version during each contact. In some cases, for example after a hardware change at a ground station, AWS Ground Station can't deliver the earlier version. Each version is a separate record. Use `telemetryTypeAndVersion` to tell them apart. 

 For example, when `POINTING` version 1.1.0 is released, your stream receives the following records for each contact: 
+  **Before the release** – Records with `telemetryTypeAndVersion` set to `POINTING#1.0.0`. 
+  **After the release** – Records with `POINTING#1.0.0` and records with `POINTING#1.1.0`. Both versions describe the same antenna data. 

**Note**  
 You receive every telemetry type and version that AWS Ground Station delivers. You can't select individual types or versions. When AWS Ground Station releases a new telemetry type, such as `ANTENNA_DOWNLINK_ADC`, records of that type start to arrive in your stream. You don't need to change your configuration. New types add records to your stream, so make sure that your stream has the capacity for them. 

 Each telemetry type and version has its own partition key. For this reason, records of a new type or version can be written to a different shard than the records that you already receive. For more information, see [Data format overview](#telemetry.understanding-data.format). 

 AWS Ground Station retires earlier versions after a period of time. After AWS Ground Station retires a version, it doesn't deliver that version. Plan to update your application to use the latest version of each telemetry type. 

 **Handling schema changes** 
+  AWS Ground Station can add new telemetry types. 
+  Existing telemetry types can receive new versions. 
+  Make sure that your applications can process unknown telemetry types and versions. 
+  Parse the `telemetryTypeAndVersion`, `telemetryType`, and `telemetryVersion` fields to determine how to process each record. 
+  If you process two versions of the same type, make sure that your application doesn't count the same data two times. For example, process only the latest version that your application supports. 

**Tip**  
 We recommend that your application can parse more than one schema version of each telemetry type. Then your application continues to work when AWS Ground Station releases a new version. 