

# ANTENNA\_UPLINK\_AMPLIFICATION

 `ANTENNA_UPLINK_AMPLIFICATION` telemetry reports the power levels and transmit state of the amplifier that serves an antenna uplink dataflow. Use it to see when the amplifier transmits and to monitor the power that it sends to the antenna. 

 The amplifier increases the power of the RF signal before the antenna transmits it. 

 AWS Ground Station delivers one record stream for each `antenna-uplink` dataflow in your contact. Each record uses the dataflow `metadata` block. To find the dataflow that a record describes, see [Correlate telemetry with contact dataflows](telemetry.understanding-data.md#telemetry.understanding-data.correlate-dataflows). 

 For the fields that all telemetry records contain, such as `telemetryTypeAndVersion`, see [Data format overview](telemetry.understanding-data.md#telemetry.understanding-data.format). 

 **Metadata fields** 

The following table describes the fields in the `metadata` block.


| Field | Type | Description | 
| --- | --- | --- | 
| contactId | String | The ID of the contact. | 
| dataflowId | String | The ID of the dataflow in the contact. For more information, see [Correlate telemetry with contact dataflows](telemetry.understanding-data.md#telemetry.understanding-data.correlate-dataflows). | 

 **Data fields** 

The following table describes the fields in the `data` block.


| Field | Type | Unit | Optional | Description | 
| --- | --- | --- | --- | --- | 
| collectTimestamp | String | ISO 8601, UTC | No | The time that AWS Ground Station read the values from the hardware. If AWS Ground Station read the values at different times, this is the oldest time. | 
| inputPower | Number | dBm | Yes | The power at the amplifier input. Absent when the antenna hardware doesn't report it. | 
| forwardPower | Number | dBm | Yes | The power that the amplifier sends toward the antenna. Present only when forwardPowerBelowNoiseFloor is false. | 
| forwardPowerBelowNoiseFloor | Boolean | None | No | true if the forward power is too low for the amplifier to measure. When this is true, forwardPower is absent. | 
| reflectedPower | Number | dBm | Yes | The power that returns to the amplifier from the antenna. Present only when reflectedPowerBelowNoiseFloor is false. | 
| reflectedPowerBelowNoiseFloor | Boolean | None | No | true if the reflected power is too low for the amplifier to measure. When this is true, reflectedPower is absent. | 
| attenuation | Number | dB | No | The attenuation that the amplifier applies. | 
| transmitEnabled | Boolean | None | No | true if the amplifier is transmitting. | 
| coherent | Boolean | None | No | Usually false. For more information, see Timestamps and coherency. | 

 **Timestamps and coherency** 

 Amplifier records don't include `sampleTimestamp`. AWS Ground Station reads amplifier values in more than one transaction, so `coherent` is usually `false`. Don't assume that all fields in a record were measured at the same time. Use amplifier telemetry to monitor the general state of the transmit chain, not to compare values at an exact time. 

 **Power below the noise floor** 

 When the forward or reflected power is lower than the amplifier can measure, the record doesn't include the power value. Instead, the related `*BelowNoiseFloor` field is `true`. Low reflected power is normal when the transmit chain operates correctly. To find out if a power value is present, read the `*BelowNoiseFloor` field. 

 **Example JSON** 

The following example shows an `ANTENNA_UPLINK_AMPLIFICATION` record when the amplifier transmits.

```
{
  "telemetryTypeAndVersion": "ANTENNA_UPLINK_AMPLIFICATION#1.0.0",
  "telemetryType": "ANTENNA_UPLINK_AMPLIFICATION",
  "telemetryVersion": "1.0.0",
  "telemetryTimestamp": "2026-12-08T12:00:00.456Z",
  "scopeId": "12345678-1234-1234-1234-123456789012",
  "metadata": {
    "contactId": "12345678-1234-1234-1234-123456789012",
    "dataflowId": "87654321-4321-4321-4321-210987654321"
  },
  "data": {
    "collectTimestamp": "2026-12-08T12:00:00.123Z",
    "inputPower": -5.8,
    "forwardPower": 44.0,
    "forwardPowerBelowNoiseFloor": false,
    "reflectedPower": 29.0,
    "reflectedPowerBelowNoiseFloor": false,
    "attenuation": 3.0,
    "transmitEnabled": true,
    "coherent": false
  }
}
```

The following example shows an `ANTENNA_UPLINK_AMPLIFICATION` record when the amplifier doesn't transmit. Both power values are below the noise floor.

```
{
  "telemetryTypeAndVersion": "ANTENNA_UPLINK_AMPLIFICATION#1.0.0",
  "telemetryType": "ANTENNA_UPLINK_AMPLIFICATION",
  "telemetryVersion": "1.0.0",
  "telemetryTimestamp": "2026-12-08T12:00:00.456Z",
  "scopeId": "12345678-1234-1234-1234-123456789012",
  "metadata": {
    "contactId": "12345678-1234-1234-1234-123456789012",
    "dataflowId": "87654321-4321-4321-4321-210987654321"
  },
  "data": {
    "collectTimestamp": "2026-12-08T12:00:00.123Z",
    "forwardPowerBelowNoiseFloor": true,
    "reflectedPowerBelowNoiseFloor": true,
    "attenuation": 3.0,
    "transmitEnabled": false,
    "coherent": false
  }
}
```