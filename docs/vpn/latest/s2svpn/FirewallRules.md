

# Firewall rules for an AWS Site-to-Site VPN customer gateway device

You must have a static IP address to use as the endpoint for the IPsec tunnels that connect your customer gateway device to AWS Site-to-Site VPN endpoints. If a firewall is in place between AWS and your customer gateway device, the rules in the following tables must be in place to establish the IPsec tunnels. The IP addresses for the AWS-side will be in the configuration file.


**Inbound (from the internet)**  

<table>
<tbody>
  <tr><th colspan="2">Input rule I1</th></tr>
  <tr><td>Source IP</td><td>Tunnel1 Outside IP</td></tr>
  <tr><td>Dest IP</td><td>Customer Gateway</td></tr>
  <tr><td>Protocol</td><td>UDP</td></tr>
  <tr><td>Source port</td><td>500</td></tr>
  <tr><td>Destination</td><td>500</td></tr>
  <tr><th colspan="2">Input rule I2</th></tr>
  <tr><td>Source IP</td><td>Tunnel2 Outside IP</td></tr>
  <tr><td>Dest IP</td><td>Customer Gateway</td></tr>
  <tr><td>Protocol</td><td>UDP</td></tr>
  <tr><td>Source port</td><td>500</td></tr>
  <tr><td>Destination port</td><td>500</td></tr>
  <tr><th colspan="2">Input rule I3</th></tr>
  <tr><td>Source IP</td><td>Tunnel1 Outside IP</td></tr>
  <tr><td>Dest IP</td><td>Customer Gateway</td></tr>
  <tr><td>Protocol</td><td>IP 50 (ESP)</td></tr>
  <tr><th colspan="2">Input rule I4</th></tr>
  <tr><td>Source IP</td><td>Tunnel2 Outside IP</td></tr>
  <tr><td>Dest IP</td><td>Customer Gateway</td></tr>
  <tr><td>Protocol</td><td>IP 50 (ESP)</td></tr>
</tbody>
</table>



**Outbound (to the internet)**  

<table>
<tbody>
  <tr><th colspan="2">Output rule O1</th></tr>
  <tr><td>Source IP</td><td>Customer Gateway</td></tr>
  <tr><td>Dest IP</td><td>Tunnel1 Outside IP</td></tr>
  <tr><td>Protocol</td><td>UDP</td></tr>
  <tr><td>Source port</td><td>500</td></tr>
  <tr><td>Destination port</td><td>500</td></tr>
  <tr><th colspan="2">Output rule O2</th></tr>
  <tr><td>Source IP</td><td>Customer Gateway</td></tr>
  <tr><td>Dest IP</td><td>Tunnel2 Outside IP</td></tr>
  <tr><td>Protocol</td><td>UDP</td></tr>
  <tr><td>Source port</td><td>500</td></tr>
  <tr><td>Destination port</td><td>500</td></tr>
  <tr><th colspan="2">Output rule O3</th></tr>
  <tr><td>Source IP</td><td>Customer Gateway</td></tr>
  <tr><td>Dest IP</td><td>Tunnel1 Outside IP</td></tr>
  <tr><td>Protocol</td><td>IP 50 (ESP) </td></tr>
  <tr><th colspan="2">Output rule O4</th></tr>
  <tr><td>Source IP</td><td>Customer Gateway</td></tr>
  <tr><td>Dest IP</td><td>Tunnel2 Outside IP</td></tr>
  <tr><td>Protocol</td><td>IP 50 (ESP)</td></tr>
</tbody>
</table>


Rules I1, I2, O1, and O2 enable the transmission of IKE packets. Rules I3, I4, O3, and O4 enable the transmission of IPsec packets that contain the encrypted network traffic.

**Note**  
If you are using NAT traversal (NAT-T) on your device, ensure that UDP traffic on port 4500 is also allowed to pass between your network and the AWS Site-to-Site VPN endpoints. Check if your device is advertising NAT-T.