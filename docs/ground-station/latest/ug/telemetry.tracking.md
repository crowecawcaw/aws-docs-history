

# TRACKING

 `TRACKING` telemetry reports the autotrack status and the tracking errors of the antenna during your contact. 

 AWS Ground Station delivers two versions of `TRACKING` telemetry. The versions are delivered at different times: 
+  **Version 1.0.0** – Sent when autotracking is enabled in your tracking config and when the antenna is actively using autotrack. 
+  **Version 1.1.0** – Sent during each contact where the autotrack capability is available at the antenna, also when your tracking config doesn't enable autotrack. Version 1.1.0 adds track receiver data and more tracking status values. 

**Note**  
 If the `autotrack` parameter in your TrackingConfig is set to `REMOVED`, AWS Ground Station doesn't deliver `TRACKING` version 1.0.0. For more information about tracking configs, see [Tracking Config](how-it-works.config.md#how-it-works.config-tracking). 

 We recommend that new applications use `TRACKING` version 1.1.0. 

 For the fields that all telemetry records contain, such as `telemetryTypeAndVersion`, see [Data format overview](telemetry.understanding-data.md#telemetry.understanding-data.format). 

 **Metadata fields** 

The following table describes the fields in the `metadata` block.


| Field | Type | Description | 
| --- | --- | --- | 
| groundStation | String | The name of the ground station, for example Ohio 1. | 
| satelliteId | String | The ID of the satellite resource in AWS Ground Station. | 
| contactId | String | The ID of the contact. | 

## TRACKING version 1.0.0
<a name="telemetry.tracking.v100"></a>

The following table describes the fields in the `data` block.


| Field | Type | Unit | Optional | Description | 
| --- | --- | --- | --- | --- | 
| sampleTimestamp | String | ISO 8601, UTC | No | The time that the telemetry data was sampled. | 
| trackingStatus | String | None | No | The tracking status of the antenna. For the valid values, see the following table. | 
| trackingErrorAzimuth | Number | Degrees | No | The tracking error in the azimuth axis. | 
| trackingErrorElevation | Number | Degrees | No | The tracking error in the elevation axis. | 

**Note**  
 The tracking error values represent adjustments from the ephemeris-based program track that AWS Ground Station applies during autotracking to maximize signal strength. 

 **Tracking status values** 

The following table describes the values of `trackingStatus` in version 1.0.0.


| Value | Description | 
| --- | --- | 
| TRACKING | The antenna has locked onto a signal that matches the mission profile and follows it across the sky. This is the normal state during a contact. | 
| ACQUIRING | The antenna is locating and locking onto the signal. The antenna points with program track, based on ephemeris data. | 
| MASKED | The predicted position of the satellite is behind an autotrack mask, so the antenna can't use autotrack reliably in that pointing direction. This typically occurs in areas of high RF interference, such as low elevations. | 

 **Example JSON** 

The following example shows a `TRACKING` version 1.0.0 record.

```
{
  "telemetryTypeAndVersion": "TRACKING#1.0.0",
  "telemetryType": "TRACKING",
  "telemetryVersion": "1.0.0",
  "scopeId": "12345678-1234-1234-1234-123456789012",
  "metadata": {
    "groundStation": "Ohio 1",
    "satelliteId": "87654321-4321-4321-4321-210987654321",
    "contactId": "12345678-1234-1234-1234-123456789012"
  },
  "data": {
    "sampleTimestamp": "2025-12-08T12:00:00.123Z",
    "trackingStatus": "TRACKING",
    "trackingErrorAzimuth": 0.2,
    "trackingErrorElevation": 0.1
  }
}
```

## TRACKING version 1.1.0
<a name="telemetry.tracking.v110"></a>

 Version 1.1.0 is sent during each contact where the autotrack capability is available at the antenna, also when your tracking config doesn't enable autotrack. If the autotrack capability isn't available at the antenna, AWS Ground Station doesn't deliver `TRACKING` telemetry. Use version 1.1.0 to find out why a contact didn't track, for example because the signal was weak or because the receivers had an incorrect configuration. 

The following table describes the fields in the `data` block.


| Field | Type | Unit | Optional | Description | 
| --- | --- | --- | --- | --- | 
| sampleTimestamp | String | ISO 8601, UTC | No | The time from the antenna clock. | 
| collectTimestamp | String | ISO 8601, UTC | No | The time that AWS Ground Station read the values from the antenna. | 
| trackingStatus | String | None | No | The autotrack status of the antenna. For the valid values, see Tracking status values. | 
| trackingErrorAzimuth | Number | Degrees | Yes | The tracking error in the azimuth axis. Absent when the antenna doesn't report autotrack errors. | 
| trackingErrorElevation | Number | Degrees | Yes | The tracking error in the elevation axis. Absent when the antenna doesn't report autotrack errors. | 
| selectedReceiver | String | None | Yes | The key in trackReceivers of the receiver that autotrack uses. Absent when the antenna doesn't report autotrack data. | 
| preferredReceiver | String | None | Yes | The key in trackReceivers of the receiver that autotrack is configured to prefer. Absent when the antenna doesn't report a preferred receiver, for example when the antenna is stowed. | 
| trackReceivers | Map | None | No | The state of each track receiver. Each key is a receiver index, for example "0". The map contains up to four receivers. The receivers that are present depend on the dataflows in your mission profile. | 
| coherent | Boolean | None | No | This value is normally false. For more information, see Coherency and [Coherency](telemetry.understanding-data.md#telemetry.understanding-data.coherency). | 

 Version 1.1.0 records also contain `telemetryTimestamp` at the top level. For more information about the timestamps, see [Timestamps](telemetry.understanding-data.md#telemetry.understanding-data.timestamps). 

 **Track receiver fields** 

The following table describes the fields in each entry of `trackReceivers`.


| Field | Type | Unit | Optional | Description | 
| --- | --- | --- | --- | --- | 
| centerFrequency | Number | MHz | No | The center frequency that the receiver is tuned to. | 
| bandwidth | Number | MHz | No | The bandwidth that the receiver is configured for. | 
| polarization | String | None | No | The polarization that the receiver is configured for. Valid values are RHCP and LHCP. | 
| acquisitionThreshold | Number | dB | No | The signal strength at which the receiver declares acquisition. | 
| signalStrength | Number | dB | No | The signal strength that the receiver measures. | 
| automaticGainControl | Number | dB | No | The gain that the automatic gain control (AGC) of the receiver applies. | 

 **Tracking status values** 

The following table describes the values of `trackingStatus` in version 1.1.0. The values `DISABLED`, `FAULT`, and `UNKNOWN` are new in version 1.1.0.


| Value | Description | 
| --- | --- | 
| TRACKING | Autotrack has locked onto the signal and moves the antenna to follow it. | 
| ACQUIRING | Autotrack is searching for the signal and isn't locked. The antenna points with program track, based on ephemeris data. This value is also used when autotrack tries to lock onto the signal again after it loses it. | 
| MASKED | The predicted position of the satellite is in an autotrack mask, so autotrack isn't used at that position. | 
| DISABLED | Autotrack isn't active. This happens when your tracking config doesn't enable autotrack. It also happens when the antenna reports that autotrack is disabled, for example while the antenna is stowed. The antenna points with program track, so POINTING telemetry continues to be correct. | 
| FAULT | The antenna reports an autotrack fault. | 
| UNKNOWN | The antenna reports an autotrack state that the other values don't describe. | 

 **Data when autotrack is disabled** 

 When `trackingStatus` is `DISABLED`, the record still contains the values that the antenna reports. This includes tracking errors, receivers, and the `trackReceivers` map. Signal strength and gain from the receivers can help you find out if a signal is weak or if a configuration is incorrect. 

 **Coherency** 

 AWS Ground Station makes each tracking record from two antenna messages. The `sampleTimestamp` is the time of the newer message. The values from the older message can be up to one second older than `sampleTimestamp`. For this reason, `coherent` is normally `false`. 

 **Example JSON** 

The following example shows a `TRACKING` version 1.1.0 record during autotrack.

```
{
  "telemetryTypeAndVersion": "TRACKING#1.1.0",
  "telemetryType": "TRACKING",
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
    "trackingStatus": "TRACKING",
    "trackingErrorAzimuth": 0.2,
    "trackingErrorElevation": 0.1,
    "selectedReceiver": "0",
    "preferredReceiver": "0",
    "trackReceivers": {
      "0": {
        "centerFrequency": 8200.0,
        "bandwidth": 2.0,
        "polarization": "RHCP",
        "acquisitionThreshold": 15.4,
        "signalStrength": 86.2,
        "automaticGainControl": 22.6
      },
      "1": {
        "centerFrequency": 2250.0,
        "bandwidth": 2.0,
        "polarization": "RHCP",
        "acquisitionThreshold": 15.4,
        "signalStrength": 84.9,
        "automaticGainControl": 15.1
      }
    },
    "coherent": false
  }
}
```