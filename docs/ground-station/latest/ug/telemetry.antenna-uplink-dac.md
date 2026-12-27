

# ANTENNA\_UPLINK\_DAC

 `ANTENNA_UPLINK_DAC` telemetry reports the power and configuration of the converter that serves an antenna uplink dataflow. Use it to confirm that the ground station transmits at the expected frequency and power. 

 The digital-to-analog converter (DAC) converts your digital uplink signal into a radio frequency (RF) signal. 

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
| sampleTimestamp | String | ISO 8601, UTC | Yes | The time from the hardware clock. Absent when the antenna hardware doesn't report a clock. | 
| collectTimestamp | String | ISO 8601, UTC | No | The time that AWS Ground Station read the values from the hardware. | 
| inputPower | Number | dBFS | Yes | The signal level at the converter input, relative to the full scale of the converter. Absent when the antenna hardware doesn't report it. | 
| outputPower | Number | dBm | No | The power at the converter output. | 
| centerFrequency | Number | MHz | No | The center frequency of the uplink, expressed as the radio frequency (RF). | 
| bandwidth | Number | MHz | Yes | The bandwidth of the uplink. Absent when the antenna hardware reports only its configured maximum bandwidth, not the bandwidth of your signal. | 
| polarization | String | None | No | The polarization of the uplink. Valid values are RHCP (right-hand circular) and LHCP (left-hand circular). The polarization can't change during a contact. | 
| coherent | Boolean | None | No | true if all fields were read in one transaction or can't change during the contact. For more information, see [Coherency](telemetry.understanding-data.md#telemetry.understanding-data.coherency). | 

 **Example JSON** 

The following example shows an `ANTENNA_UPLINK_DAC` record.

```
{
  "telemetryTypeAndVersion": "ANTENNA_UPLINK_DAC#1.0.0",
  "telemetryType": "ANTENNA_UPLINK_DAC",
  "telemetryVersion": "1.0.0",
  "telemetryTimestamp": "2026-12-08T12:00:00.456Z",
  "scopeId": "12345678-1234-1234-1234-123456789012",
  "metadata": {
    "contactId": "12345678-1234-1234-1234-123456789012",
    "dataflowId": "87654321-4321-4321-4321-210987654321"
  },
  "data": {
    "sampleTimestamp": "2026-12-08T12:00:00.000Z",
    "collectTimestamp": "2026-12-08T12:00:00.123Z",
    "inputPower": -12.5,
    "outputPower": -19.0,
    "centerFrequency": 2050.0,
    "bandwidth": 2.0,
    "polarization": "RHCP",
    "coherent": true
  }
}
```