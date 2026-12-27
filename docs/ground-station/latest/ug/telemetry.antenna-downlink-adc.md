

# ANTENNA\_DOWNLINK\_ADC

 `ANTENNA_DOWNLINK_ADC` telemetry reports the received power at the converter and the configuration that the converter reports for an antenna downlink dataflow. Use it to check received power and to confirm the frequency and bandwidth of each downlink dataflow. 

 The analog-to-digital converter (ADC) is the component in the ground station that converts the received radio frequency (RF) signal into digital samples. Most configuration values are read back from the antenna hardware. They show the actual state of the hardware, not the requested configuration. When the hardware doesn't report a value, such as polarization, AWS Ground Station uses the value from your dataflow configuration. 

 AWS Ground Station delivers one record stream for each `antenna-downlink` dataflow in your contact that uses an `AntennaDownlinkConfig`. This schema isn't currently available for dataflows that use an `AntennaDownlinkDemodDecodeConfig`. Each record uses the dataflow `metadata` block. To find the dataflow that a record describes, see [Correlate telemetry with contact dataflows](telemetry.understanding-data.md#telemetry.understanding-data.correlate-dataflows). 

**Note**  
 If several dataflows in your contact share one converter input, AWS Ground Station doesn't deliver `ANTENNA_DOWNLINK_ADC` or `ANTENNA_DOWNLINK_ADC_SPECTRUM` telemetry for those dataflows. In this case, the converter values describe all of the dataflows together, not one dataflow. 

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
| receivedPower | Number | dBm | No | The received power at the converter input. | 
| centerFrequency | Number | MHz | No | The center frequency of the dataflow, expressed as the radio frequency (RF), not an intermediate frequency. | 
| bandwidth | Number | MHz | No | The bandwidth of the dataflow. | 
| polarization | String | None | No | The polarization of the antenna feed for the dataflow. Valid values are RHCP (right-hand circular) and LHCP (left-hand circular). | 
| sampleRate | Number | MSPS | No | The rate at which the converter samples the signal, in millions of samples per second. | 
| inputGain | Number | dB | No | The gain applied at the converter input. | 
| enabled | Boolean | None | No | true if the converter is enabled. | 
| inputSaturation | Number | % | Yes | The percentage of samples that saturate the converter input. Absent when the antenna hardware doesn't report it. | 
| coherent | Boolean | None | No | true if all fields were read in one transaction. For more information, see [Coherency](telemetry.understanding-data.md#telemetry.understanding-data.coherency). | 

 **Coherency** 

 On most antenna hardware, all fields come from one reading and `coherent` is `true`. On some antenna hardware, AWS Ground Station reads `receivedPower` separately from the converter configuration. In this case, `coherent` is `false` and `sampleTimestamp` is absent. 

 **Example JSON** 

The following example shows an `ANTENNA_DOWNLINK_ADC` record.

```
{
  "telemetryTypeAndVersion": "ANTENNA_DOWNLINK_ADC#1.0.0",
  "telemetryType": "ANTENNA_DOWNLINK_ADC",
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
    "receivedPower": -42.5,
    "centerFrequency": 2250.0,
    "bandwidth": 20.0,
    "polarization": "RHCP",
    "sampleRate": 61.44,
    "inputGain": 10.0,
    "enabled": true,
    "coherent": true
  }
}
```