

# UPLINK\_ECHO\_ADC\_SPECTRUM

 `UPLINK_ECHO_ADC_SPECTRUM` telemetry reports the power of the echo signal across a range of frequencies for an uplink echo dataflow. An uplink echo dataflow receives a copy of the signal that the antenna transmits. Use it to plot the spectrum of the signal that the antenna transmits. To see how the spectrum changes during the contact, combine records over time to make a waterfall plot. 

 In version 1.0.0, the fields, units, and behavior are the same as [ANTENNA\_DOWNLINK\_ADC\_SPECTRUM](telemetry.antenna-downlink-adc-spectrum.md). The two types are separate so that each can get new versions independently. Use `telemetryType` to identify the type of each record. Don't assume that future versions of the two types will have the same fields. 

 AWS Ground Station delivers one record stream for each `antenna-uplink-echo` dataflow in your contact. Each record uses the dataflow `metadata` block. To find the dataflow that a record describes, see [Correlate telemetry with contact dataflows](telemetry.understanding-data.md#telemetry.understanding-data.correlate-dataflows). 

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

The following example shows an `UPLINK_ECHO_ADC_SPECTRUM` record. To make the example short, `powerValues` has only five values.

```
{
  "telemetryTypeAndVersion": "UPLINK_ECHO_ADC_SPECTRUM#1.0.0",
  "telemetryType": "UPLINK_ECHO_ADC_SPECTRUM",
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
    "minFrequency": 2048.0,
    "maxFrequency": 2052.0,
    "stepSize": 1.0,
    "powerValues": [-78.4, -60.1, -52.7, -59.9, -78.8],
    "powerValuesUnit": "DBM",
    "coherent": true
  }
}
```