

# AWS Ground Station Site Capabilities

 To simplify your experience, AWS Ground Station determines a common set of capabilities for an antenna type and then deploys multiple antenna to a ground station location. Part of the onboarding steps ensures your satellite is compatible with the antenna types at a specific location. When you reserve a contact, you indirectly determine the antenna type used. This ensures your experience at a particular ground station location remains the same over time regardless of which antennas are being used. The specific performance of your contact will vary due to a wide variety of environmental concerns such as weather at the site. 

Currently, all sites support the following capabilities:

**Note**  
 Each row in the following table indicates an independent communication path, unless otherwise indicated. Duplicate rows exist to reflect our multi-channel capabilities that allow multiple communication paths to be used concurrently. 


<table>
<thead>
  <tr><th>Capability Type</th><th>Frequency Range</th><th>Bandwidth Range</th><th>Polarization</th><th>Common Name</th><th>Notes</th></tr>
</thead>
<tbody>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>50 - 400 MHz</td><td>RHCP</td><td rowspan="10">X-band wideband downlink</td><td rowspan="10"> This capability requires the use of the <a href="https://docs.aws.amazon.com/ground-station/latest/gs-agent-ug">AWS Ground Station Agent</a>. <br /> This capability is not supported in Alaska 1 or Punta Arenas 1. <br /> The aggregate bandwidth must not exceed 400MHz per polarization at each location. <br /> All utilized frequency ranges must be non-overlapping. </td></tr>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>50 - 400 MHz</td><td>RHCP</td></tr>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>50 - 400 MHz</td><td>RHCP</td></tr>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>50 - 400 MHz</td><td>RHCP</td></tr>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>50 - 400 MHz</td><td>RHCP</td></tr>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>50 - 400 MHz</td><td>LHCP</td></tr>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>50 - 400 MHz</td><td>LHCP</td></tr>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>50 - 400 MHz</td><td>LHCP</td></tr>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>50 - 400 MHz</td><td>LHCP</td></tr>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>50 - 400 MHz</td><td>LHCP</td></tr>
  <tr><td>antenna-downlink</td><td>2200 - 2290 MHz</td><td>Up to 40 MHz</td><td>RHCP</td><td rowspan="2">S-band downlink</td><td rowspan="2">Only one polarization can be used at a time</td></tr>
  <tr><td>antenna-downlink</td><td>2200 - 2290 MHz</td><td>Up to 40 MHz</td><td>LHCP</td></tr>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>Up to 40 MHz</td><td>RHCP</td><td rowspan="2">X-band narrowband downlink</td><td rowspan="2">Only one polarization can be used at a time</td></tr>
  <tr><td>antenna-downlink</td><td>7750 - 8500 MHz</td><td>Up to 40 MHz</td><td>LHCP</td></tr>
  <tr><td>antenna-uplink</td><td>2025 - 2110 MHz</td><td>Up to 40 MHz</td><td>RHCP</td><td rowspan="2">S-band uplink</td><td rowspan="2">Only one polarization can be used at a time<br />EIRP 20-50 dBW</td></tr>
  <tr><td>antenna-uplink</td><td>2025 - 2110 MHz</td><td>Up to 40 MHz</td><td>LHCP</td></tr>
  <tr><td>antenna-uplink-echo</td><td>2025 - 2110 MHz</td><td>2 MHz</td><td>RHCP</td><td rowspan="2">Uplink echo</td><td rowspan="2">Matches antenna-uplink restrictions</td></tr>
  <tr><td>antenna-uplink-echo</td><td>2025 - 2110 MHz</td><td>2 MHz</td><td>LHCP</td></tr>
  <tr><td>antenna-downlink-demod-decode</td><td>7750 - 8500 MHz</td><td>Up to 500 MHz</td><td>RHCP</td><td rowspan="2">X-band demodulated and decoded downlink</td><td></td></tr>
  <tr><td>antenna-downlink-demod-decode</td><td>7750 - 8500 MHz</td><td>Up to 500 MHz</td><td>LHCP</td><td></td></tr>
  <tr><td>tracking</td><td>N/A</td><td>N/A</td><td>N/A</td><td>N/A</td><td>Support for auto-tracking and program tracking</td></tr>
</tbody>
</table>


\* RHCP = right-handed circular polarization, and LHCP = left-handed circular polarization. For more information on polarization, see [Circular polarization](https://en.wikipedia.org/wiki/Circular_polarization).