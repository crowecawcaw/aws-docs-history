

# Optimize WorkSpaces for real-time communication in WorkSpaces Personal

Amazon WorkSpaces offers a diverse range of techniques to facilitate the deployment of Unified Communication (UC) applications like Microsoft Teams, Zoom, Webex and others. In contemporary application landscapes, most UC applications consist of a variety of features, including 1:1 chat rooms, collaborative group chat channels, seamless file storage and exchange, live events, webinars, broadcasts, interactive screen sharing and control, whiteboarding, and offline audio/video messaging capabilities. Most of this functionality is seamlessly available on WorkSpaces as standard features, without the need for additional fine-tuning or enhancement. However, it's worth noting that real-time communication elements, particularly one-on-one calling and collective group meetings, represent an exception to this rule. The successful incorporation of such functionality frequently demands dedicated focus and planning during the process of WorkSpaces deployment.

When planning your implementation of real-time communication functionalities of UC applications on Amazon WorkSpaces, you have three distinct Real-Time Communication (RTC) configuration modes to choose from. The selection of which depends on the specific application or applications that you intend to provide to your users and the client devices you plan to use.

This document focus on optimizing the user experience for the most common UC applications in Amazon WorkSpaces. For WorkSpaces Core specific optimizations, please refer to the partner-specific documentation.

**Topics**
+ [Overview of media optimization modes](#media-optimization-modes-overview)
+ [Which RTC optimization mode to use?](#choosing-optimization-mode)
+ [RTC Optimization Guidance](#rtc-optimization-guidance)

## Overview of media optimization modes
<a name="media-optimization-modes-overview"></a>

Following are the media optimization options available.

### Option 1: Media Optimized Real-Time Communication (Media Optimized RTC)
<a name="media-optimized-rtc"></a>

In this mode, third-party UC and VoIP applications are executed on the remote WorkSpace, while their media framework is offloaded to the supported client for direct communication. The following UC applications use this approach on Amazon WorkSpaces:
+ [Zoom meetings](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0066757) on the Zoom website. Zoom media offloading works with Windows and macOS clients. For more information, see [Zoom media offloading on Windows and macOS clients](#zoom-media-optimized-rtc).
+ [Cisco Webex meetings](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cloudCollaboration/wbxt/vdi/wbx-vdi-deployment-guide.html) on the Cisco website
+ [Microsoft Teams 2.0](https://learn.microsoft.com/en-us/microsoftteams/vdi-2) on the Microsoft website

For Media Optimized RTC mode to function, the UC application vendor should develop the integration with WorkSpaces using one of the available Software Development Kits (SDK), such as the [DCV Extension SDK](https://docs.aws.amazon.com/dcv/latest/extsdkguide/what-is.html). This mode requires the UC components to be installed on the client device.

For more information about configuring this mode, see [Configure Media Optimized RTC](#configure-media-optimized-rtc).

### Option 2: In-Session Optimized Real-Time Communication (In-session Optimized RTC)
<a name="in-session-optimized-rtc"></a>

In this mode, the unaltered UC application runs on the WorkSpace, channeling audio and video traffic via the DCV to the client device. Local audio from the microphone and video stream from a webcam are redirected to the WorkSpace, where they are consumed by the UC application. This mode provides broad application compatibility and efficiently delivers the UC application from the remote WorkSpace to a variety of client platforms. You don't need to deploy the UC application components to the client device.

For more information about configuring this mode, see [Configure In-session Optimized RTC](#configure-in-session-optimized-rtc).

### Option 3: Direct Real-Time Communication (Direct RTC)
<a name="direct-rtc"></a>

In this mode, the application operating within the WorkSpace takes control over the physical or virtual telephone set located on the user's desk or client OS. This results in the audio traffic traversing directly from the physical telephone at the user's workstation or the virtual phone operating on the client device to the remote call peer. Notable instances of applications functioning within this mode encompass:
+ [Amazon Connect Customer Optimization for Amazon WorkSpaces](https://docs.aws.amazon.com/whitepapers/latest/best-practices-deploying-amazon-workspaces/connect-optimization.html)
+ [Genesys Cloud WebRTC media helper](https://help.mypurecloud.com/articles/about-webrtc-media-helper/)
+ [Microsoft Teams SIP Gateway](https://learn.microsoft.com/en-us/microsoftteams/sip-gateway-plan)
+ [Microsoft Teams Desk phones and Teams displays](https://www.microsoft.com/en-us/microsoft-teams/across-devices/devices/category/desk-phones-teams-displays/34)
+ Participation in audio conferencing through the dial-in or "dial my phone" features of the UC application.

For more information about configuring this mode, see [Configure Direct RTC](#configure-direct-rtc).

## Which RTC optimization mode to use?
<a name="choosing-optimization-mode"></a>

Different RTC optimization modes can be employed concurrently or set up to complement each other as a fallback. For instance, consider enabling Media Optimized RTC for Cisco Webex meetings. This configuration ensures that users experience optimized communication when accessing WorkSpace through a desktop client. However, in scenarios where Webex is accessed from a shared internet kiosk lacking UC optimization components, Webex will seamlessly transition to In-session Optimized RTC mode to maintain functionality. When users engage with multiple UC applications, the RTC configuration modes may vary based on their unique requirements.

The following table represents common UC application features and defines which RTC configuration mode provides the best result.


<table>
<thead>
  <tr><th>Feature</th><th>Direct RTC</th><th>Media Optimized RTC</th><th>In-session Optimized RTC</th></tr>
</thead>
<tbody>
  <tr><td><b>1:1 chat</b></td><td colspan="3">Does not require RTC configuration</td></tr>
  <tr><td><b>Group chat rooms</b></td><td colspan="3">Does not require RTC configuration</td></tr>
  <tr><td><b>Group audio conferencing</b></td><td>Best</td><td>Best</td><td>Good</td></tr>
  <tr><td><b>Group video conferencing</b></td><td>Good</td><td>Best</td><td>Good</td></tr>
  <tr><td><b>1:1 audio calls</b></td><td>Best</td><td>Best</td><td>Good</td></tr>
  <tr><td><b>1:1 video calls</b></td><td>Good</td><td>Best</td><td>Good</td></tr>
  <tr><td><b>Whiteboarding</b></td><td colspan="3">Does not require RTC configuration</td></tr>
  <tr><td><b>Audio/video clips/messaging</b></td><td>Not applicable</td><td>Good</td><td>Best</td></tr>
  <tr><td><b>File Sharing</b></td><td>Not applicable</td><td>Depends on UC application</td><td>Best</td></tr>
  <tr><td><b>Screen sharing and control</b></td><td>Not applicable</td><td>Depends on UC application</td><td>Best</td></tr>
  <tr><td><b>Webinars/Broadcast events</b></td><td>Not applicable</td><td>Good</td><td>Best</td></tr>
</tbody>
</table>


## RTC Optimization Guidance
<a name="rtc-optimization-guidance"></a>

### Configure Media Optimized RTC
<a name="configure-media-optimized-rtc"></a>

Media Optimized RTC mode is made possible by the UC application vendor use of the SDKs provided by Amazon. The architecture requires UC vendor to develop a UC-specific plugin or extension and deploy it to the client.

The SDK, which includes publicly available options like the DCV Extension SDK and customized private versions, establishes a control channel between the UC application module operating within the WorkSpace and a plugin on the client side. Typically, this control channel instructs the client extension to initiate or join a call. Once the call is established through the client-side extension, the UC plugin captures audio from the microphone and video from the webcam, which are then transmitted directly to the UC cloud or a call peer. The incoming audio is played locally, and video is overlaid on the remote client UI. The control channel is responsible for communicating the call's status.

![Diagram showing the Media Optimized RTC configuration.](https://docs.aws.amazon.com/workspaces/latest/adminguide/images/media-optimized-rtc.png)


Amazon WorkSpaces currently supports following applications with Media Optimized RTC mode:
+ [Zoom meetings](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0066757) on the Zoom website (for PCoIP and DCV WorkSpaces on Windows clients, and DCV WorkSpaces on macOS clients). For more information, see [Zoom media offloading on Windows and macOS clients](#zoom-media-optimized-rtc).
+ [Cisco Webex meetings](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cloudCollaboration/wbxt/vdi/wbx-vdi-deployment-guide.html) on the Cisco website (for DCV WorkSpaces only)
+ [Microsoft Teams 2.0](https://learn.microsoft.com/en-us/microsoftteams/vdi-2) on the Microsoft website (for DCV WorkSpaces only)

If you are using an application that is not on the list, it is advisable to engage the application vendor and request support for WorkSpaces Media Optimized RTC. To expedite this process, encourage them to contact [aws-av-offloading@amazon.com](mailto:aws-av-offloading@amazon.com).

While Media Optimized RTC mode enhances call performance and minimizes WorkSpace resource utilization, it does possess certain limitations:
+ The UC client extension must be installed on the client device.
+ The UC client extension requires independent management and updates.
+ UC client extensions might not be available on certain client platforms, such as, mobile platforms, or web clients.
+ Some UC application functionalities could be constrained in this mode; for instance, screen sharing behavior might differ.
+ Usage of client-side extensions might not be suitable for scenarios like Bring Your Own Device (BYOD) or shared kiosks.

If Media Optimized RTC mode proves unsuitable for your environment or certain users are unable to install the client extension, configuring In-session Optimized RTC mode as a fallback option is recommended.

### Zoom media offloading on Windows and macOS clients
<a name="zoom-media-optimized-rtc"></a>

To offload Zoom media processing from the WorkSpace, run the Zoom Virtual Desktop Infrastructure (VDI) client inside the WorkSpace, and install the Zoom VDI plugin on the computer that you use to connect to the WorkSpace. The plugin runs locally on that computer and handles the meeting audio and video, so this traffic doesn't pass through the WorkSpace streaming session. Installing the plugin in the WorkSpace has no effect.

#### Supported clients
<a name="zoom-client-support"></a>

Zoom media offloading works with the following WorkSpaces client applications. Use the Zoom setup guide for the platform that you use to connect to your WorkSpaces.


| Client platform | Supported WorkSpaces protocols | Minimum WorkSpaces client version | Zoom setup guide | Zoom VDI plugin | 
| --- | --- | --- | --- | --- | 
| Windows | DCV and PCoIP | Version 5.22.1 or later. | [Using Zoom for Amazon WorkSpaces](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0066757) on the Zoom website | Version 5.17.10 or later for DCV. Version 5.12.6 or later for PCoIP. The Zoom VDI client in the WorkSpace must be the same version. | 
| macOS | DCV | Version 5.22.1 or later. | [Zoom VDI for macOS](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0082954) on the Zoom website | Use the Zoom VDI plugin package for macOS that matches the Zoom VDI client in the WorkSpace. The plugin must not be newer than the client in the WorkSpace. | 
| Linux, web client, iPad, Android, Chromebook, zero clients | Not applicable | Not applicable | Zoom runs in In-session Optimized RTC mode. For more information, see [Option 2: In-Session Optimized Real-Time Communication (In-session Optimized RTC)](#in-session-optimized-rtc). | Not applicable | 

The minimum client version is the earliest WorkSpaces client version that is supported under the end of life policy. Earlier Windows and macOS client versions are no longer supported. For more information, see [End of life policy for WorkSpaces client applications](workspaces-eol.md).

Zoom publishes plugin and client releases independently of WorkSpaces. For the latest supported plugin versions, see the Zoom setup guide for your platform.

#### Setting up Zoom media offloading
<a name="zoom-media-offloading-setup"></a>

The Group Policy and registry steps require administrator permissions. If you don't have them, ask your administrator to complete those steps.

To prepare the WorkSpace, complete the following steps.

**To prepare the WorkSpace for Zoom media offloading**

1. Open the Group Policy Management console.

1. For DCV WorkSpaces, enable the **Extensions** Group Policy setting. For instructions on enabling this setting, see [Configure extensions for DCV](group_policy.md#extensions).

1. For DCV WorkSpaces, disable the **Automatic reconnect** Group Policy setting. For instructions on disabling this setting, see [Set the session resume timeout for DCV](group_policy.md#gp_auto_resume_wsp).

1. For PCoIP WorkSpaces, create the registry key on the WorkSpace. For instructions on creating the registry key, see [Create the registry key on a Windows WorkSpaces host](group_policy.md#zoom-integ-create-registry-key).

To install the Zoom components and start Zoom, complete the following steps.

**To install the Zoom components**

1. In the WorkSpace, install the Zoom VDI client (`ZoomInstallerVDI.msi`).

1. On your local computer, install the Zoom VDI plugin for your platform. For plugin versions, see [Supported clients](#zoom-client-support). On macOS, install the **Zoom VDI Plugin Management** component with the plugin.

1. Restart the WorkSpace, and then reconnect. The restart takes a few minutes. Disconnecting and reconnecting without a restart might leave the plugin disconnected. Plugin connection and pairing can take a few moments after you reconnect. If **VDI plugin status** doesn't show **Connected** after that, see [Verifying that media offloading is active](#zoom-verify-offloading).

1. In the WorkSpace, close any regular Zoom client, and then start the Zoom VDI client.

#### Pairing a macOS client with the WorkSpace
<a name="zoom-macos-pairing"></a>

On Windows, the plugin connects automatically when you connect to the WorkSpace. On macOS, the plugin pairs with the Zoom VDI client in the WorkSpace by using a QR code or a six-digit code.

To grant the required permissions on macOS, open **Zoom VDI Plugin Management** on the Mac, choose the **Permissions** tab, and grant the permissions that it requests. Pairing doesn't work unless you grant both of the following permissions:
+ **Accessibility**
+ **Screen Recording**

If prompted, also open **System Settings**, choose **Privacy & Security**, choose **Accessibility**, and turn on `ZoomVDI` and `ZoomMediaPluginHost.app`. You need an administrator account on the Mac to install the plugin.

To pair with a QR code, complete the following steps.

**To pair with a QR code**

1. Open your Zoom account settings, and turn on **QR Pairing Code for Zoom VDI Plugin**. You do this only once. Your Zoom account administrator might need to turn on this setting.

1. Connect to your WorkSpace from the WorkSpaces macOS client, and then sign in to the Zoom VDI client in the WorkSpace. A QR code appears in the WorkSpace window.

1. The plugin on the Mac scans the code and shows a pairing dialog. Choose **Approve**. To skip this step next time, select **Always approve this device**.

If the QR code doesn't appear within about 10 seconds, maximize the WorkSpace window or switch it to full screen, and try again. Alternatively, pair with the six-digit code that the WorkSpace displays. On the Mac, choose **Pair** in the Zoom VDI pairing widget, or open **Zoom VDI Plugin Management**, choose **Virtual Desktops**, and enter the code.

#### Verifying that media offloading is active
<a name="zoom-verify-offloading"></a>

To verify that media offloading is active, complete the following steps.

**To verify that media offloading is active**

1. In the Zoom VDI client in the WorkSpace, choose **Settings**, and then choose **Statistics**.

1. Choose the **VDI** tab.

1. Confirm that **VDI plugin status** shows **Connected**. On macOS, a green dot also appears in the Zoom VDI client after pairing succeeds.

If there is no **VDI** tab, you are using a regular Zoom client. Close it and open the Zoom VDI client.

If **VDI plugin status** doesn't show **Connected**, or the green dot doesn't appear on macOS, complete the following steps to restore the connection between the plugin and the Zoom VDI client.

1. Restart the WorkSpace. The restart takes a few minutes.

1. Confirm that the plugin and the Zoom VDI client are the same version.

1. Confirm that you granted the Accessibility and Screen Recording permissions on macOS.

#### Platform limits
<a name="zoom-offloading-limits"></a>

The following table lists the limits of Zoom media offloading.


| Limit | Client platform | Details | 
| --- | --- | --- | 
| Plugin on the local computer | Windows and macOS | You must install the Zoom VDI plugin on the local computer. Zoom media offloading is available only from clients that have the plugin. Clients without a plugin, such as the web client and mobile clients, use In-session Optimized RTC mode. | 
| Plugin version | Windows and macOS | The Zoom VDI plugin must be the same version as, or an older version than, the Zoom VDI client in the WorkSpace. When you update, you must update the client in the WorkSpace first. | 
| Monitors and connections | macOS | Zoom media offloading supports a single monitor and one WorkSpace connection at a time. | 
| Permissions | macOS | The plugin must have the Accessibility and Screen Recording permissions. Pairing succeeds only when you grant both. | 

For more information about other Zoom VDI limits in macOS, see the [Zoom VDI for macOS](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0082954) guide on the Zoom website.

### Configure In-session Optimized RTC
<a name="configure-in-session-optimized-rtc"></a>

In the In-session Optimized RTC mode, the UC application operates on the WorkSpace without any modifications, providing a like-local experience. The audio and video streams generated by the application are captured by DCV and transmitted to the client side. At the client, the microphone (on both DCV and PCoIP WorkSpaces) and webcam (only on DCV WorkSpaces) signals are captured, redirected back to the WorkSpace, and seamlessly passed to the UC application.

Notably, this option ensures exceptional compatibility, even with legacy applications, offering a cohesive user experience regardless of the application's origin. In-session optimization works with web client as well.

![Diagram showing the In-session Optimized RTC configuration.](https://docs.aws.amazon.com/workspaces/latest/adminguide/images/in-session-optimized-rtc.png)


DCV has been meticulously optimized to enhance the performance of Remote RTC mode. The optimization measures encompass:
+ Utilization of an Adaptive UDP-based QUIC transport, ensuring efficient data transmission.
+ Establishment of a low-latency audio path, facilitating fast audio input and output.
+ Implementation of voice-optimized audio codecs to maintain audio quality while reducing CPU and network utilization.
+ Webcam redirection, enabling the integration of webcam functionalities.
+ Configuration of webcam resolution to optimize performance.
+ Integration of adaptive display codecs to balance speed and visual quality.
+ Audio jitter correction, guaranteeing smooth audio transmission.

These optimizations collectively contribute to a robust and fluid experience in Remote RTC mode.

For information about integrating your web application with WebRTC redirection, see [Integrate your web application with WebRTC redirection](webrtc-redirection-integration.md).

#### Sizing recommendations
<a name="sizing-recommendations"></a>

To effectively support Remote RTC mode, it's crucial to ensure proper sizing of Amazon WorkSpaces. The remote WorkSpace must meet or exceed the system requirements of the respective Unified Communication (UC) application. The following table outlines the minimum supported and recommended WorkSpaces configurations for popular UC applications when used for video and audio calls:


<table>
<thead>
  <tr><th colspan="3"> </th><th colspan="2">Video calls</th><th colspan="2">Audio calls</th><th> </th></tr>
  <tr><th>Application</th><th>CPU requirements for RTC app</th><th>RAM requirements for RTC app</th><th>Minimally supported WorkSpace</th><th>Recommended WorkSpace</th><th>Minimally supported WorkSpace</th><th>Recommended WorkSpace</th><th>Reference</th></tr>
</thead>
<tbody>
  <tr><td>Microsoft Teams</td><td>2 core required, 4 core recommended</td><td>4.0 GB RAM</td><td>Power (4 vCPU, 16 GB memory)</td><td> <ul><li>PowerPro (8 vCPU, 32 GB memory)</li><li>GeneralPurpose.4xlarge (16vCPU, 64 GB memory)</li><li>GeneralPurpose.8xlarge (32vCPU, 128 GB memory)</li></ul> </td><td>Performance (2 vCPU, 8 GB memory)</td><td> <ul><li>PowerPro (8 vCPU, 32 GB memory)</li><li>GeneralPurpose.4xlarge (16vCPU, 64 GB memory)</li><li>GeneralPurpose.8xlarge (32vCPU, 128 GB memory)</li></ul> </td><td><a href="https://learn.microsoft.com/en-us/microsoftteams/hardware-requirements-for-the-teams-app">Hardware requirements for Microsoft Teams</a></td></tr>
  <tr><td>Zoom</td><td>2 core required, 4 core recommended</td><td>4.0 GB RAM</td><td>Power (4 vCPU, 16 GB memory)</td><td> <ul><li>PowerPro (8 vCPU, 32 GB memory)</li><li>GeneralPurpose.4xlarge (16vCPU, 64 GB memory)</li><li>GeneralPurpose.8xlarge (32vCPU, 128 GB memory)</li></ul> </td><td>Performance (2 vCPU, 8 GB memory)</td><td> <ul><li>PowerPro (8 vCPU, 32 GB memory)</li><li>GeneralPurpose.4xlarge (16vCPU, 64 GB memory)</li><li>GeneralPurpose.8xlarge (32vCPU, 128 GB memory)</li></ul> </td><td><a href="https://support.zoom.us/hc/en-us/articles/201362023-Zoom-system-requirements-Windows-macOS-Linux">Zoom system requirements: Windows, macOS, Linux</a></td></tr>
  <tr><td>Webex</td><td>2 core required</td><td>4.0 GB RAM</td><td>Power (4 vCPU, 16 GB memory)</td><td> <ul><li>PowerPro (8 vCPU, 32 GB memory)</li><li>GeneralPurpose.4xlarge (16vCPU, 64 GB memory)</li><li>GeneralPurpose.8xlarge (32vCPU, 128 GB memory)</li></ul> </td><td>Performance (2 vCPU, 8 GB memory)</td><td> <ul><li>PowerPro (8 vCPU, 32 GB memory)</li><li>GeneralPurpose.4xlarge (16vCPU, 64 GB memory)</li><li>GeneralPurpose.8xlarge (32vCPU, 128 GB memory)</li></ul> </td><td><a href="https://help.webex.com/en-us/article/fz1e4b/System-requirements-for-Webex-services">System requirements for Webex services</a></td></tr>
</tbody>
</table>


It's important to note that video conferencing involves significant resource usage for video encoding and decoding. In physical machine scenarios, these tasks are offloaded to the GPU. In non-GPU WorkSpaces, these tasks are performed on the CPU in parallel with remote protocol encoding. Therefore, for users regularly engaged in video streaming or video calls, opting for the PowerPro or higher configuration is highly recommended.

Screen sharing also consumes notable resources, with resource consumption increasing with higher resolutions. As result, on non-GPU WorkSpaces, screen sharing is often limited to a lower frame rate.

#### Leverage the UDP-based QUIC transport with DCV
<a name="leaverage-udp-based-quic-transport"></a>

UDP transport is particularly well-suited for transmitting RTC applications. To maximize efficiency, ensure that your network is set up to utilize QUIC transport for DCV. Note that UDP-based transport is available with native clients only.

#### Configure UC application for WorkSpaces
<a name="configure-uc-application"></a>

For enhanced video processing capabilities, such as background blur, virtual backgrounds, reactions, or hosting live events, opting for a GPU-enabled WorkSpace is essential to achieve optimal performance.

Most of the UC applications provide guidance to disable advanced video processing to reduce CPU utilization on non-GPU WorkSpaces.

For more information, refer to the following resources.
+ Microsoft Teams: [Teams for Virtualized Desktop Infrastructure](https://learn.microsoft.com/en-us/microsoftteams/vdi-2)
+ Zoom Meetings: [Managing the user experience for incompatible VDI plugins](https://support.zoom.us/hc/en-us/articles/4411856902285-Managing-the-user-experience-for-incompatible-VDI-plugins-)
+ Webex: [Deployment guide for Webex App for Virtual Desktop Infrastructure (VDI) - Manage and troubleshoot Webex App for VDI [Webex App]](https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cloudCollaboration/wbxt/vdi/wbx-vdi-deployment-guide/manage-teams-vdi.html#id_138538)
+ Google Meet: [Using VDI](https://support.google.com/a/answer/1279090?hl=en#VDI)

#### Enable bi-directional audio and webcam redirection
<a name="enable-bi-directional-audio-webcam-redirection"></a>

Amazon WorkSpaces inherently support audio-in, audio-out, and camera redirection through video-in by default. However, if these features have been disabled for any specific reasons, you can follow the provided guidance to re-enable redirection. For more information, refer to [Enable or disable video-in redirection for DCV](https://docs.aws.amazon.com/workspaces/latest/adminguide/group_policy.html#gp_video_in_wsp) in the *Amazon WorkSpaces Administration Guide*. Users need to select the camera they want to use in session after connecting. For more information, users should refer to [Webcams and other video devices](https://docs.aws.amazon.com/workspaces/latest/userguide/peripheral_devices.html#devices-webcams) in the *Amazon WorkSpaces User Guide*.

#### Limit maximum webcam resolution
<a name="limit-maximum-webcam-resolution"></a>

For users employing Power, PowerPro, GeneralPurpose.4xlarge, or GeneralPurpose.8xlarge WorkSpaces for video conferencing, it is strongly recommended to restrict the maximum resolution of redirected webcams. In the case of PowerPro, GeneralPurpose.4xlarge, or GeneralPurpose.8xlarge, the recommended maximum resolution is 640 pixels in width by 480 pixels in height. For Power, the recommended maximum resolution is 320 pixels in width by 240 pixels in height.

Complete the following steps to configure the maximum webcam resolution.

1. Open the Windows Registry Editor.

1. Navigate to the following registry path:

   ```
   HKEY_USERS/S-1-5-18/Software/GSettings/com/nicesoftware/dcv/webcam
   ```

1. Create a string value named `max-resolution` and set it to the desired resolution in the `(X,Y)` format, where `X` represents the horizontal pixel count (width) and `Y` represents the vertical pixel count (height). For example, specify `(640,480)`) to represent a resolution that is 640 pixels in width and 480 pixel in height.

#### Enable voice-optimized audio configuration
<a name="enable-voice-optimized-audio-configuration"></a>

By default, WorkSpaces are set to deliver 7.1 high-fidelity audio from WorkSpaces to the client, ensuring superior music playback quality. However, if your primary use case involves audio or video conferencing, modifying the audio codec profile to a voice-optimized setting can conserve CPU and network resources.

Complete the following steps to set the audio profile to voice optimized.

1. Open the Windows Registry Editor.

1. Navigate to the following registry path:

   ```
   HKEY_USERS/S-1-5-18/Software/GSettings/com/nicesoftware/dcv/audio
   ```

1. Create a string value name `default-profile` and set it to `voice`.

#### Use good quality headsets for audio and video calls
<a name="use-good-quality-headsets"></a>

To enhance the audio experience and prevent echo, it's crucial to utilize high-quality headsets. Utilizing desktop speakers can lead to echo issues on the remote end of the call.

### Configure Direct RTC
<a name="configure-direct-rtc"></a>

The configuration of Direct RTC mode depends on the specific Unified Communication (UC) application and does not necessitate any changes in the WorkSpaces configuration. The following list offers a non-exhaustive compilation of optimizations for various UC applications.

![Diagram showing the Direct RTC configuration.](https://docs.aws.amazon.com/workspaces/latest/adminguide/images/direct-rtc.png)

+ Microsoft Teams:
  + [Plan for SIP Gateway](https://learn.microsoft.com/en-us/microsoftteams/sip-gateway-plan)
  + [Audio Conferencing in Microsoft 365](https://learn.microsoft.com/en-us/microsoftteams/audio-conferencing-in-office-365)
  + [Plan your Teams voice solution](https://learn.microsoft.com/en-us/microsoftteams/cloud-voice-landing-page)
+ Zoom Meetings:
  + [Enabling or disabling toll call dial-in numbers](https://support.zoom.us/hc/en-us/articles/360060920371-Enabling-or-disabling-toll-call-dial-in-numbers)
  + [Using desk phone call control](https://support.zoom.us/hc/en-us/articles/4912628206477-Using-desk-phone-call-control)
  + [Desk phone companion mode](https://support.zoom.us/hc/en-us/articles/360049007912-Desk-phone-companion-mode)
+ Webex:
  + [Webex App \| Make calls with your desk phone](https://help.webex.com/en-us/article/5mgmmb/Webex-App-%7C-Make-calls-with-your-desk-phone)
  + [Webex App \| Supported calling options](https://help.webex.com/en-us/article/xga73p/Webex-App-%7C-Supported-calling-options)
+ BlueJeans:
  + [Dialing into a Meeting from a Desk Telephone](https://support.bluejeans.com/s/article/Dialing-into-a-meeting-from-a-Desk-Telephone)
+ Genesys:
  + [Genesys Cloud WebRTC media helper](https://help.mypurecloud.com/articles/about-webrtc-media-helper/)
+ Amazon Connect Customer:
  + [Connect Customer Optimization for Amazon WorkSpaces](https://docs.aws.amazon.com/whitepapers/latest/best-practices-deploying-amazon-workspaces/connect-optimization.html)
+ Google Meet:
  + [Use a phone for audio in a video meeting](https://support.google.com/meet/answer/9518557?hl=en)