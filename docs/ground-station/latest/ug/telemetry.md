

# Work with telemetry

 AWS Ground Station telemetry delivers near real-time metrics from AWS Ground Station antennas during your satellite contacts. You can use telemetry data to monitor contact performance, detect anomalies, and make informed decisions about your satellite communications. 

**Topics**
+ [How telemetry works](#telemetry.how-it-works)
+ [Available telemetry types](#telemetry.telemetry-types)
+ [Telemetry type availability](#telemetry.regional-availability)
+ [Set up telemetry](telemetry.setup.md)
+ [Understand telemetry data](telemetry.understanding-data.md)
+ [POINTING](telemetry.pointing.md)
+ [TRACKING](telemetry.tracking.md)
+ [ANTENNA\_DOWNLINK\_ADC](telemetry.antenna-downlink-adc.md)
+ [ANTENNA\_DOWNLINK\_ADC\_SPECTRUM](telemetry.antenna-downlink-adc-spectrum.md)
+ [ANTENNA\_UPLINK\_DAC](telemetry.antenna-uplink-dac.md)
+ [ANTENNA\_UPLINK\_AMPLIFICATION](telemetry.antenna-uplink-amplification.md)
+ [UPLINK\_ECHO\_ADC](telemetry.uplink-echo-adc.md)
+ [UPLINK\_ECHO\_ADC\_SPECTRUM](telemetry.uplink-echo-adc-spectrum.md)

## How telemetry works
<a name="telemetry.how-it-works"></a>

 To use telemetry, you configure a *TelemetrySinkConfig* that specifies where AWS Ground Station delivers telemetry data. You then add this config to your mission profile using the `telemetrySinkConfigArn` field. During contacts that use a telemetry-enabled mission profile, AWS Ground Station streams telemetry data to your account. 

**Note**  
 When you set up telemetry, you receive every telemetry type and version that AWS Ground Station delivers for your contacts. You can't select individual types or versions. Telemetry is on for all types, or off. 

 The telemetry delivery process works as follows: 

1.  You create a Kinesis Data Streams stream in your AWS account to receive telemetry data. The stream must be created in the same account and region from which you schedule your contacts. 

1.  You create an IAM role that grants AWS Ground Station permission to write data to your stream. 

1.  You create a TelemetrySinkConfig that references your stream and IAM role. 

1.  You add the TelemetrySinkConfig to your mission profile. 

1.  You list and reserve contacts using the new telemetry-enabled mission profile. 

1.  During contacts using this mission profile, AWS Ground Station streams telemetry data to your Kinesis Data Streams stream in near real-time. 

1.  You consume and process the telemetry data from your stream using AWS services or your own applications. 

## Available telemetry types
<a name="telemetry.telemetry-types"></a>

 AWS Ground Station provides the following telemetry types during contacts: 

**Note**  
AWS Ground Station is working on expanding the number of supported telemetry types.

`POINTING`  
 Reports the actual and commanded azimuth and elevation of the antenna during each contact. For more information, see [POINTING](telemetry.pointing.md). 

`TRACKING`  
 Reports the autotrack status and tracking errors of the antenna. Version 1.0.0 is sent when autotracking is enabled in your tracking config. Version 1.1.0 is sent during each contact where the autotrack capability is available at the antenna, and includes track receiver data. For more information, see [TRACKING](telemetry.tracking.md). 

`ANTENNA_DOWNLINK_ADC`  
 Reports received power and converter configuration for each `antenna-downlink` dataflow. For more information, see [ANTENNA\_DOWNLINK\_ADC](telemetry.antenna-downlink-adc.md). 

`ANTENNA_DOWNLINK_ADC_SPECTRUM`  
 Reports the spectrum of the received signal for each `antenna-downlink` dataflow. For more information, see [ANTENNA\_DOWNLINK\_ADC\_SPECTRUM](telemetry.antenna-downlink-adc-spectrum.md). 

`ANTENNA_UPLINK_DAC`  
 Reports converter output power and configuration for each `antenna-uplink` dataflow. For more information, see [ANTENNA\_UPLINK\_DAC](telemetry.antenna-uplink-dac.md). 

`ANTENNA_UPLINK_AMPLIFICATION`  
 Reports amplifier power levels and transmit state for each `antenna-uplink` dataflow. For more information, see [ANTENNA\_UPLINK\_AMPLIFICATION](telemetry.antenna-uplink-amplification.md). 

`UPLINK_ECHO_ADC`  
 Reports received power and converter configuration for each `antenna-uplink-echo` dataflow. For more information, see [UPLINK\_ECHO\_ADC](telemetry.uplink-echo-adc.md). 

`UPLINK_ECHO_ADC_SPECTRUM`  
 Reports the spectrum of the echo signal for each `antenna-uplink-echo` dataflow. For more information, see [UPLINK\_ECHO\_ADC\_SPECTRUM](telemetry.uplink-echo-adc-spectrum.md). 

 For an example of the telemetry that one contact delivers, see [Example: telemetry for a mission profile](telemetry.understanding-data.md#telemetry.understanding-data.example). 

## Telemetry type availability
<a name="telemetry.regional-availability"></a>

 Telemetry is available in all AWS Regions where AWS Ground Station operates. During contact execution, AWS Ground Station delivers telemetry from the antenna to the Region that you scheduled your contact from, providing cross-region support. 

 The telemetry types and fields that you receive can be different at [AWS Ground Station Dedicated Antennas](dedicated-antennas.md). For more information, see [Telemetry types and versions](telemetry.understanding-data.md#telemetry.understanding-data.types). 

 For a complete list of AWS Ground Station Regions and ground station locations, see [AWS Ground Station Locations](aws-ground-station-antenna-locations.md). 