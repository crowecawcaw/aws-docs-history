

# ANTENNA\_DOWNLINK\_ADC\_SPECTRUM

 `ANTENNA_DOWNLINK_ADC_SPECTRUM` telemetry reports the power of the received signal across a range of frequencies for an antenna downlink dataflow. Use it to plot the spectrum of your downlink, find interference, and confirm that your signal is in the expected band. To see how the spectrum changes during the contact, combine records over time to make a waterfall plot. 

 The analog-to-digital converter (ADC) is the component in the ground station that converts the received radio frequency (RF) signal into digital samples. AWS Ground Station measures the spectrum at the converter. 

 AWS Ground Station delivers one record stream for each `antenna-downlink` dataflow in your contact that uses an `AntennaDownlinkConfig`. This schema isn't currently available for dataflows that use an `AntennaDownlinkDemodDecodeConfig`. Each record uses the dataflow `metadata` block. To find the dataflow that a record describes, see [Correlate telemetry with contact dataflows](telemetry.understanding-data.md#telemetry.understanding-data.correlate-dataflows). 

**Note**  
 Some AWS Ground Station Dedicated Antennas don't deliver `ANTENNA_DOWNLINK_ADC_SPECTRUM` telemetry. 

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
| sampleTimestamp | String | ISO 8601, UTC | No | The time from the hardware clock. | 
| collectTimestamp | String | ISO 8601, UTC | No | The time that AWS Ground Station read the values from the hardware. | 
| minFrequency | Number | MHz | No | The radio frequency (RF) of the first value in powerValues. | 
| maxFrequency | Number | MHz | No | The radio frequency (RF) of the last value in powerValues. | 
| stepSize | Number | MHz | No | The frequency difference between two adjacent values in powerValues. | 
| powerValues | Array of numbers | See powerValuesUnit | No | The measured power at each frequency, in order from minFrequency to maxFrequency. | 
| powerValuesUnit | String | None | No | The unit of each value in powerValues. Valid values are DBM (decibels relative to one milliwatt) and DBFS (decibels relative to the full scale of the converter). | 
| coherent | Boolean | None | No | true if all fields were read in one transaction. For more information, see [Coherency](telemetry.understanding-data.md#telemetry.understanding-data.coherency). | 

 **Calculate the frequency of each value** 

 Spectrum records don't include a frequency for each value. To calculate the frequency of the value at index {{i}} in `powerValues`, use the following formula. The first index is 0. 

```
frequency = minFrequency + (i * stepSize)
```

 The frequency of the last value is equal to `maxFrequency`. 

 **Power units** 

 The unit of `powerValues` depends on the antenna hardware. The unit at a ground station can change in the same schema version, for example when AWS Ground Station calibrates the hardware. Always read `powerValuesUnit` in each record before you use the values. Don't compare `DBM` values with `DBFS` values. A `DBFS` value is relative to the maximum level of the converter, so it doesn't show the absolute power of the signal. 

 **Record size** 

 Spectrum records are larger than other telemetry records because they contain an array of values. A spectrum record can be up to approximately 22 KB. Make sure that your Kinesis Data Streams stream has the capacity for this data. We recommend on-demand capacity mode. For more information, see [Reading data from Kinesis Data Streams stream](telemetry.understanding-data.md#telemetry.understanding-data.reading). 

 **Example JSON** 

The following example shows an `ANTENNA_DOWNLINK_ADC_SPECTRUM` record. To make the example short, `powerValues` has only five values.

```
{
  "telemetryTypeAndVersion": "ANTENNA_DOWNLINK_ADC_SPECTRUM#1.0.0",
  "telemetryType": "ANTENNA_DOWNLINK_ADC_SPECTRUM",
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
    "minFrequency": 8198.0,
    "maxFrequency": 8202.0,
    "stepSize": 1.0,
    "powerValues": [-80.2, -61.5, -55.1, -60.8, -79.9],
    "powerValuesUnit": "DBM",
    "coherent": true
  }
}
```