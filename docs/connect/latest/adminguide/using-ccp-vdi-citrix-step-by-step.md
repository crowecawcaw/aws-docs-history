

# Optimize Connect Customer audio for Citrix cloud desktops

Connect Customer makes it easier to deliver high-quality voice experiences when your agents are using Citrix Virtual Desktop Infrastructure (VDI) environments. Your agents can use their Citrix remote desktop applications such as Citrix Workspaces, to offload audio processing to the agent's local device and to automatically redirect audio to Connect Customer, resulting in improved audio quality over challenging networks. 

To get started, you can use the [Connect Customer open source libraries](https://github.com/amazon-connect/amazon-connect-streams) to create a new or update an existing agent user interface, such as a custom Contact Control Panel (CCP).

## System requirements
<a name="using-ccp-vdi-citrix-step-by-step-requirements"></a>

This section describes the system requirements for using the Citrix Unified Communications SDK with Connect Customer.

**Use CITRIX\_413 for Citrix UC SDK 4.1**  
Citrix has announced end of support for Unified Communications SDK (UC SDK) 3.1, which Connect Customer uses when `VDIPlatform` is `CITRIX`. For details, see [Supported UCSDK versions](https://docs.citrix.com/us/en/citrix-daas/multimedia/unified-communications-sdk-optimization.html#supported-ucsdk-versions) on the Citrix documentation website. UC SDK 3.1 continues to work after end of support, and `VDIPlatform=CITRIX` keeps working as it does today.  
You can switch `VDIPlatform` to `CITRIX_413` to use UC SDK 4.1. This is a configuration change in Connect Customer and doesn't require a Citrix upgrade.  
To get the improvements in UC SDK 4.1, we recommend the following Citrix versions:  
CWA 2508.10 or later for Windows, Linux, and Mac, or CWA 2507 or later for ChromeOS. These versions fix a bug in older CWA versions that caused dead air and dropped calls during mute operations.
VDA 2407 or later, or VDA 2402 LTSR CU4 or later. With these versions, softphone audio reconnects automatically after a Citrix session disconnects and reconnects.

### Citrix Workspace app version
<a name="citrix-requirements-cwa"></a>

Use CWA version 2508.10 or later for Windows, Linux, and Mac. For ChromeOS, use CWA version 2507 or later. For general Citrix UCSDK version compatibility, see [Citrix UCSDK compatibility documentation](https://community.citrix.com/tech-zone/learn/tech-briefs/ucssdk/) on the Citrix Tech Zone website. At a minimum, you must use CWA 2305 or later.

### Citrix server version
<a name="citrix-requirements-vda"></a>

The version of Citrix VDA (Virtual Delivery Agent) is recommended to be 2203 LTSR or later.

### Browser Local Network Access
<a name="citrix-requirements-lna"></a>

Chrome 147 and Edge 147 introduce Local Network Access prompts that can block Citrix UCSDK optimization. If you use these browser versions, audio optimization does not function until you apply the workaround. For details and workaround steps, see [Chrome 147 and Edge 147 Local Network Access Prompts Block UCSDK Optimization](https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX696569&articleTitle=Chrome_147_and_Edge_147_Local_Network_Access_Prompts_Block_UCSDK_Optimization) on the Citrix support website.

### Citrix server setup
<a name="citrix-requirements-server-setup"></a>

The Citrix UC SDK is not supported to use by default and the admin of the system needs to add an allow-list registry entry as follows:
+ **Key Path:** `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Citrix\WebSocketService`
+ **Key Name:** `ProcessWhitelist`
+ **Key Type:** `REG_MULTI_SZ`
+ **Key Value:**
  + `Chrome.exe`
  + `msedge.exe`

After you configure the registry successfully, restart the `CitrixHdxWebSocketService` using **Task Manager** to finish the setup.

![Using task manager in Windows to restart CitrixHdxWebSocketService.](https://docs.aws.amazon.com/connect/latest/adminguide/images/using-ccp-vdi-citrix-server-setup.png)


### Networking and firewall configuration
<a name="citrix-requirements-network"></a>
+ **Citrix server**: The admin needs to allow the Citrix server to access Connect Customer TCP/443 traffic to the domains mentioned in the following diagram. For more information, see [Set up your network](ccp-networking.md).
+ **Agent machine**: This solution requires a media connection between the agent's thin client and Connect Customer. To allow traffic between the agent's machine and Connect Customer's Softphone Media UDP Port 3478, see [Set up your network](ccp-networking.md).

![Citrix server and agent machine firewall settings.](https://docs.aws.amazon.com/connect/latest/adminguide/images/using-ccp-vdi-citrix-server-firewall.png)


### Unsupported CCP deployment
<a name="citrix-requirements-unsupported"></a>
+ Native CCP

## Confirm media flows between thin client and Connect Customer during the call
<a name="using-ccp-vdi-citrix-confirm-media-flow"></a>
+ **Use Task Manager (Windows) to verify**

  Launch the **Task Manager** on the agent's thin client and check to see if the HDX service is running or not. If it is running, then it means that the media is being redirected as expected.  
![Using task manager in Windows.](https://docs.aws.amazon.com/connect/latest/adminguide/images/using-ccp-vdi-citrix-confirm-media-flow-windows.png)