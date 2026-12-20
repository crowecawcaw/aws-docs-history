

# System and network requirements for screen recording in Connect Customer

This topic provides the system requirements for using screen recording and live screen monitoring, and describes the detailed dataflow they use in each platform.

## System requirements
<a name="sr-requirements"></a>

Here are the minimum system requirements for agent devices to perform screen recording and live screen monitoring. Using live screen monitoring together with agent screen recording does not require additional system resources. You'll need to scope additional memory, bandwidth, and CPU for the operating system and anything else running on the device to avoid resource contention. 
+ CPU: 2.0 GHz (4 cores or 4 vCPU recommended)
+ Memory: 4 GB
+ Network: 600 Kbps

### Supported operating systems
<a name="supported-os"></a>
+ 64-bit Windows 10 and 11 based on the x86-64 architecture
+ Chrome OS version 140 or higher enrolled in a Google Enterprise Domain

Live screen monitoring is available only when the agent workstation runs Windows. This requirement does not apply to the supervisor. The supervisor can monitor from any operating system that has a supported browser.

**Note**  
When Windows multi-session configuration is enabled allowing multiple agents to use a single Windows host, make sure that the agent's workstation has the recommended resource availability for each concurrent session.

## Network requirements
<a name="network-requirements"></a>

### Local port of the Amazon Connect Customer Client Application
<a name="port-used-for-screen-recording"></a>

The Amazon Connect Customer Client Application communicates with the CCP through a local websocket on port 5431 (on Windows) and 35431 (on Chrome OS). Each feature that uses the application needs this connection. The connection stays on the agent workstation, so you do not need to allow this port in your firewall.

### URLs to add to your firewall allow list
<a name="firewall-allowlist"></a>

To ensure smooth screen recording functionality, add the following URL patterns to your allow list.

#### Client App authentication
<a name="firewall-client-app-authentication"></a>

`https://your-connect-instance-alias.my.connect.aws/taps/client/auth`

#### Screen recording upload (from CCP)
<a name="firewall-screen-recording-upload"></a>

We recommend the wildcard `connect-recording-staging-*.s3.dualstack.your-region-name.amazonaws.com`

If you prefer not to use wildcards, the full list of endpoints is available at [https://screenrecording.connect.aws/config/connect-recording-endpoint-allowlist.json](https://screenrecording.connect.aws/config/connect-recording-endpoint-allowlist.json)

This list might be updated in the future. Refer to the `createDate` field at the top of the file to check for updates.

#### Browser extension updates (required for policy-based redaction)
<a name="firewall-browser-extension-updates"></a>

If you use [policy-based redaction](rule-based-redaction-screen-recording.md), the agent's browser must be able to download and update the Connect Customer browser extension. Allow outbound HTTPS to the following.

We recommend the wildcard `https://screenrecording.connect.aws/*`, which covers all current and future extension paths for both browsers.

If you prefer not to use wildcards, allow these specific URLs:


| Browser | URL | 
| --- | --- | 
| Google Chrome and Microsoft Edge | https://screenrecording.connect.aws/chromeos/amazon-connect-extension/releases/updates.xml | 
| Google Chrome and Microsoft Edge | https://screenrecording.connect.aws/chromeos/amazon-connect-extension/releases/amazon-connect-extension.crx | 
| Mozilla Firefox | https://screenrecording.connect.aws/firefox/amazon-connect-extension/releases/updates.json | 
| Mozilla Firefox | https://screenrecording.connect.aws/firefox/amazon-connect-extension/releases/amazon-connect-extension.xpi | 

For extension identifiers and deployment instructions, see [Deploy the browser extension](deploy-browser-extension.md).

#### Live screen monitoring
<a name="firewall-live-screen-monitoring"></a>

To use live screen monitoring, allow outbound connections to the following endpoints from the agent workstation and from the supervisor workstation. This applies to each network control on the path, such as a firewall or a proxy server.


| Domain | Subnet | Port | Requirement | 
| --- | --- | --- | --- | 
| \*.chime.aws | 99.77.128.0/18<br />2600:f0f0:4100::/40 | 443 (TCP) | Required | 
| \*.chime.aws | 99.77.128.0/18<br />2600:f0f0:4100::/40 | 3478 (UDP) | Strongly recommended | 

**Note**  
We strongly recommend allowing outbound UDP port 3478. If the network blocks UDP, live screen monitoring uses TCP port 443 as a fallback. With TCP, the live view can have higher latency and degraded viewer experience.

Live screen monitoring needs no inbound connections.

### Proxy support
<a name="proxy-support"></a>

The Amazon Connect Customer Client Application for Windows, version 3.0.2 or later, can connect through a web proxy for Client App authentication. With version 4.0.0 or later, live screen monitoring can also connect through the proxy.
+ The Amazon Connect Customer Client Application uses the WinINet proxy settings of the agent's Windows user account, including proxy auto-configuration (PAC) files.
+ The only proxy authentication method that the Amazon Connect Customer Client Application supports is Kerberos.

The following connections do not use the proxy settings of the Amazon Connect Customer Client Application:
+ Screen recording upload – The agent's browser uploads the recording and uses its own proxy settings.
+ The local connection between the agent's browser and the Amazon Connect Customer Client Application – This connection stays on the agent workstation, at `127.0.0.1`. Make sure that the browser bypasses the proxy for this connection.
+ UDP for live screen monitoring – UDP does not go through a web proxy. To use UDP port 3478, the agent workstation must have a direct connection. Without that connection, live screen monitoring uses TCP port 443.

### Sequence diagram
<a name="sequence-diagram"></a>

**Agent screen recording**

The following sequence diagram shows the network calls between different components involved in screen recording.

![A sequence diagram shows the network calls between different components involved in screen recording.](https://docs.aws.amazon.com/connect/latest/adminguide/images/sequence-diagram.png)

+ In Windows, the Connect Customer Client is the combination of the Amazon.Connect.Client.Service background process and Amazon.Connect.Client.RecordingSession.
+ In ChromeOS, the Connect Customer Client is the combination of Isolated Web App and Browser extension.

**Live screen monitoring**

The following sequence diagram shows the network calls between the components of live screen monitoring. The components are the supervisor's browser, the agent's CCP, the Amazon Connect Customer Client Application, Amazon Connect Customer, and the live screen monitoring endpoints.

![The Client Application sends the live view through the live screen monitoring endpoints to the supervisor's browser.](https://docs.aws.amazon.com/connect/latest/adminguide/images/live-screen-monitoring-sequence.png)


The diagram shows the following network calls:

1. The CCP in the agent's browser and the Amazon Connect Customer Client Application on the agent workstation use a local WebSocket connection (port 5431).

1. The Amazon Connect Customer Client Application authenticates with Amazon Connect Customer.

1. The supervisor's browser sends the request to start monitoring to Amazon Connect Customer (TCP port 443).

1. Amazon Connect Customer sends a start signal to the CCP, on the connection that the CCP already has open.

1. The CCP sends the start signal to the Amazon Connect Customer Client Application.

1. The Amazon Connect Customer Client Application connects to the live screen monitoring endpoints on TCP port 443. It sends the live view of the agent's desktop over UDP port 3478, or over TCP port 443 if UDP is not available.

1. The supervisor's browser connects to the same endpoints on TCP port 443. It receives the live view over UDP port 3478, or over TCP port 443 if UDP is not available.

1. (Optional) If the instance saves recordings of monitoring sessions, the CCP uploads the recording over HTTPS. For the endpoint, see [Screen recording upload (from CCP)](#firewall-screen-recording-upload).

The following details apply to these connections:
+ All connections start from the customer environment. The agent workstation and the supervisor workstation do not connect to each other.
+ The stop request and the stop signal use the same connections as the start request and the start signal.
+ For the hosts and ports, see [Client App authentication](#firewall-client-app-authentication) and [Live screen monitoring](#firewall-live-screen-monitoring).

## Browser enterprise policy for local network access
<a name="browser-enterprise-policy"></a>

Modern browsers enforce Local Network Access (LNA) restrictions on WebSocket connections. These restrictions block the local WebSocket connection between the Contact Control Panel and the Amazon Connect Customer Client Application, causing screen recordings to fail.

For screen recording to work, you must deploy the appropriate browser enterprise policy to your agents' workstations for each browser they use. The policy pre-grants the minimal network access for the Contact Control Panel, so agents are neither blocked nor prompted. Configure the policy to allow the Contact Control Panel to reach the Amazon Connect Customer Client Application over the local connection; the policy name, the value to configure, and the configuration examples differ by browser – see the following sections.

### Google Chrome and Microsoft Edge
<a name="browser-enterprise-policy-chromium"></a>

Starting with Google Chrome version 147 and Microsoft Edge version 147, Chromium-based browsers enforce LNA restrictions on WebSocket connections.

Deploy the **LoopbackNetworkAllowedForUrls** enterprise policy. Example policy value: `[*.]my.connect.aws`
+ For Google Chrome, see [LoopbackNetworkAllowedForUrls](https://chromeenterprise.google/policies/#LoopbackNetworkAllowedForUrls) in the Chrome enterprise policy documentation.
+ For Microsoft Edge, see [LoopbackNetworkAllowedForUrls](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/loopbacknetworkallowedforurls) in the Edge enterprise policy documentation.

The following example commands set the registry policy for the domain `[*.]my.connect.aws` on Windows:

```
reg add "HKLM\SOFTWARE\Policies\Google\Chrome\LoopbackNetworkAllowedForUrls" /v 1 /t REG_SZ /d "[*.]my.connect.aws"
reg add "HKLM\SOFTWARE\Policies\Microsoft\Edge\LoopbackNetworkAllowedForUrls" /v 1 /t REG_SZ /d "[*.]my.connect.aws"
```

For more details on this browser change, see [New permission prompt for Local Network Access](https://developer.chrome.com/blog/local-network-access) in the Chrome developer documentation.

### Mozilla Firefox
<a name="browser-enterprise-policy-firefox"></a>

Starting with Mozilla Firefox version 154, Firefox enforces LNA restrictions on WebSocket connections.

Deploy the **LocalNetworkAccess** enterprise policy and add the loopback address `127.0.0.1` to the **SkipDomains** list. On Firefox, list the loopback address that the Amazon Connect Customer Client Application listens on, rather than your Contact Control Panel domain.

**Note**  
This policy permits local network access to the loopback address from any site, not only from your Contact Control Panel. It is currently the most restrictive policy that allows screen recording to work on Firefox. A more narrowly scoped policy that limits the exemption to your Contact Control Panel is pending a future Firefox update.

Example `policies.json` configuration:

```json
{
  "policies": {
    "LocalNetworkAccess": {
      "Enabled": true,
      "SkipDomains": ["127.0.0.1"],
      "Locked": true
    }
  }
}
```

The following example command sets the equivalent policy through the Windows registry (GPO):

```
reg add "HKLM\SOFTWARE\Policies\Mozilla\Firefox\LocalNetworkAccess\SkipDomains" /v 1 /t REG_SZ /d "127.0.0.1"
```

For details, see [LocalNetworkAccess](https://firefox-admin-docs.mozilla.org/reference/policies/localnetworkaccess/) in the Firefox enterprise policy documentation.

## Requirements for policy-based redaction
<a name="rule-based-redaction-requirements"></a>

If you use [Policy-based redaction for screen recordings](rule-based-redaction-screen-recording.md), agent workstations must meet the following additional requirements.
+ **Browser** – One of the following:
  + Google Chrome 120 or later
  + Microsoft Edge 120 or later
  + Mozilla Firefox 120 or later

  Browsers other than Chrome, Edge, and Firefox do not report URLs to the Amazon Connect Customer Client Application, so URL rules cannot match pages in those browsers. You can still match windows in those browsers by using window title rules based on the browser's window title.
+ **Amazon Connect Customer Client Application** – Version 3.0.2 or later. See [Amazon Connect Customer Client Application](amazon-connect-client-app.md).
+ **Connect Customer browser extension** – Version 2.1.0 or later. The extension must be installed and enabled on every browser that agents use during recorded contacts. See [Deploy the browser extension](deploy-browser-extension.md).
+ **Local network access policy** – If agents use Chrome version 147 or later, Edge version 147 or later, or Firefox version 154 or later, deploy the browser enterprise policy to allow local network access from the Connect Customer CCP origin to 127.0.0.1:5431. For details, see [Browser enterprise policy for local network access](#browser-enterprise-policy).

Display scaling from 100% through 200% is supported on single-monitor and multi-monitor workstations.