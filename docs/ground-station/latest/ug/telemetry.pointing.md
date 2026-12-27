

# POINTING

 `POINTING` telemetry reports the direction that the antenna points during your contact. 

 AWS Ground Station delivers two versions of `POINTING` telemetry, and delivers both versions for each contact. Version 1.1.0 contains all fields of version 1.0.0, and adds `telemetryTimestamp`, `collectTimestamp`, and `coherent`. 

 We recommend that new applications use `POINTING` version 1.1.0. 

 For the fields that all telemetry records contain, such as `telemetryTypeAndVersion`, see [Data format overview](telemetry.understanding-data.md#telemetry.understanding-data.format). 

 **Metadata fields** 

The following table describes the fields in the `metadata` block.


| Field | Type | Description | 
| --- | --- | --- | 
| groundStation | String | The name of the ground station, for example Ohio 1. | 
| satelliteId | String | The ID of the satellite resource in AWS Ground Station. | 
| contactId | String | The ID of the contact. | 

**Note**  
 The actual antenna position might differ from the commanded position because of physical limitations or mechanical delays during the contact. 

## POINTING version 1.0.0
<a name="telemetry.pointing.v100"></a>

The following table describes the fields in the `data` block.


| Field | Type | Unit | Optional | Description | 
| --- | --- | --- | --- | --- | 
| sampleTimestamp | String | ISO 8601, UTC | No | The time that the telemetry data was sampled. | 
| azimuth | Number | Degrees | No | The actual azimuth angle of the antenna. | 
| elevation | Number | Degrees | No | The actual elevation angle of the antenna. | 
| commandedAzimuth | Number | Degrees | No | The commanded azimuth angle. This is the azimuth angle that the antenna moves to. | 
| commandedElevation | Number | Degrees | No | The commanded elevation angle. This is the elevation angle that the antenna moves to. | 

 **Example JSON** 

The following example shows a `POINTING` version 1.0.0 record.

```
{
  "telemetryTypeAndVersion": "POINTING#1.0.0",
  "telemetryType": "POINTING",
  "telemetryVersion": "1.0.0",
  "scopeId": "12345678-1234-1234-1234-123456789012",
  "metadata": {
    "groundStation": "Ohio 1",
    "satelliteId": "87654321-4321-4321-4321-210987654321",
    "contactId": "12345678-1234-1234-1234-123456789012"
  },
  "data": {
    "sampleTimestamp": "2025-12-08T12:00:00.123Z",
    "azimuth": 180.5,
    "elevation": 45.2,
    "commandedAzimuth": 180.0,
    "commandedElevation": 45.0
  }
}
```

## POINTING version 1.1.0
<a name="telemetry.pointing.v110"></a>

The following table describes the fields in the `data` block.


| Field | Type | Unit | Optional | Description | 
| --- | --- | --- | --- | --- | 
| sampleTimestamp | String | ISO 8601, UTC | No | The time from the antenna clock. | 
| collectTimestamp | String | ISO 8601, UTC | No | The time that AWS Ground Station read the values from the antenna. | 
| azimuth | Number | Degrees | No | The actual azimuth angle of the antenna. | 
| elevation | Number | Degrees | No | The actual elevation angle of the antenna. | 
| commandedAzimuth | Number | Degrees | No | The commanded azimuth angle. This is the azimuth angle that the antenna moves to. | 
| commandedElevation | Number | Degrees | No | The commanded elevation angle. This is the elevation angle that the antenna moves to. | 
| coherent | Boolean | None | No | This value is normally true. The antenna reports all pointing values and sampleTimestamp in one message. For more information, see [Coherency](telemetry.understanding-data.md#telemetry.understanding-data.coherency). | 

 Version 1.1.0 records also contain `telemetryTimestamp` at the top level. For more information about the timestamps, see [Timestamps](telemetry.understanding-data.md#telemetry.understanding-data.timestamps). 

 **Example JSON** 

The following example shows a `POINTING` version 1.1.0 record.

```
{
  "telemetryTypeAndVersion": "POINTING#1.1.0",
  "telemetryType": "POINTING",
  "telemetryVersion": "1.1.0",
  "telemetryTimestamp": "2026-12-08T12:00:00.456Z",
  "scopeId": "12345678-1234-1234-1234-123456789012",
  "metadata": {
    "groundStation": "Ohio 1",
    "satelliteId": "87654321-4321-4321-4321-210987654321",
    "contactId": "12345678-1234-1234-1234-123456789012"
  },
  "data": {
    "sampleTimestamp": "2026-12-08T12:00:00.000Z",
    "collectTimestamp": "2026-12-08T12:00:00.123Z",
    "azimuth": 180.5,
    "elevation": 45.2,
    "commandedAzimuth": 180.0,
    "commandedElevation": 45.0,
    "coherent": true
  }
}
```