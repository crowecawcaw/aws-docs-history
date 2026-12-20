

# Change your device settings in the Contact Control Panel (CCP) and agent workspace

When you're using the Contact Control Panel (CCP) or agent workspace, you can choose your preferred device for the audio, microphone, and ringer. For example, the ringer can play through your computer speaker while calls play through your headset.

Connect Customer saves these settings in your browser, so clearing the cache resets them. On a new computer or browser, set them again.

Your administrator gives you access to audio device settings in your security profile. For more information, see [Security profiles for Connect Customer and Contact Control Panel (CCP) access](connect-security-profiles.md).

## Prerequisite: Allow your browser to access your microphone
<a name="prerequisite-allow-mic"></a>

Before you change your audio device settings, give your browser permission to access your microphone. With this permission, the CCP or agent workspace can list your devices.

For instructions, see the help for your browser:
+ [Chrome](https://support.google.com/chrome/answer/2693767)
+ [Edge](https://support.microsoft.com/en-us/windows/windows-camera-microphone-and-privacy-a83257bc-e990-d54a-d212-b5e41beba857)
+ [Firefox](https://support.mozilla.org/en-US/kb/how-manage-your-camera-and-microphone-permissions#w_change-microphone-permissions) 

## Change audio device settings
<a name="change-audio-device-settings"></a>

------
#### [ CCP ]

**To change audio device settings**

1. At the top of the CCP, choose **Settings**.

1. Under **Audio Devices**, choose your **Speaker**, **Microphone**, **Ringer**, and **Audio enhancement** from the lists.  
![The Audio Devices settings in the CCP.](https://docs.aws.amazon.com/connect/latest/adminguide/images/settings-audio-devices-ccp.png)

1. Choose **Save**.

------
#### [ Agent workspace: legacy layout ]

**To change audio device settings**

1. At the top of the contact controls, choose **Settings** (the gear icon).

1. Under **Audio Devices**, choose your **Speaker**, **Microphone**, **Ringer**, and **Audio enhancement** from the lists.  
![The Audio Devices settings above the contact list in the legacy layout of the agent workspace.](https://docs.aws.amazon.com/connect/latest/adminguide/images/settings-audio-devices-agent-workspace-original.png)

1. Choose **Save**.

------
#### [ Agent workspace: Classic and Modern layouts ]

**To change audio device settings**

1. In the upper-right corner, choose your user name.

1. Choose **Device settings**.  
![The user menu in the Classic layout of the agent workspace, with Device settings marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/settings-audio-devices-agent-workspace-classic-1.png)

1. Under **Audio devices**, choose your **Speaker**, **Microphone**, **Ringer**, and **Audio enhancement** from the lists.  
![The Device settings dialog box, with the Audio devices group marked.](https://docs.aws.amazon.com/connect/latest/adminguide/images/settings-audio-devices-agent-workspace-classic-2.png)

1. Choose **Save**.

------

For more information about audio enhancement, see [Enable Audio Enhancement for agents in Connect Customer](audio-enhancement.md).

## Enable audio notifications for new chat messages
<a name="enable-chat-audio-notifications"></a>

New chat messages always appear as visual indicators in the CCP or agent workspace. You can also turn on an audio alert for new messages. This opt-in setting persists across sessions.

------
#### [ CCP ]

**To enable chat audio notifications**

1. At the top of the CCP, choose **Settings**.

1. Under **Notifications**, select **Enable Chat Audio Notifications**.

1. Choose **Save**.

------
#### [ Agent workspace: legacy layout ]

**To enable chat audio notifications**

1. At the top of the contact controls, choose **Settings** (the gear icon).

1. Under **Notifications**, select **Enable Chat Audio Notifications**.

1. Choose **Save**.

------
#### [ Agent workspace: Classic and Modern layouts ]

**To enable chat audio notifications**

1. In the upper-right corner, choose your user name.

1. Choose **Device settings**.

1. Under **Notifications**, select **Enable Chat Audio Notifications**.

1. Choose **Save**.

------

## Troubleshoot audio devices
<a name="audio-device-ts"></a>

Try the following fixes for audio device problems:
+ Check that your headset is connected to your computer.
+ Make sure that Windows exclusive mode is not enabled. For instructions that are appropriate for your device, search the internet for turning off Windows exclusive mode for your audio device. 
+ Make sure that the device is not muted or disabled in your operating system settings. Following are instructions for a Windows computer: 

  1. Press **Windows+I** to open **Settings**.

  1. Choose **System**, and then choose **Sound** on the left navigation pane.

  1. Scroll down the page and choose **Microphone privacy settings**.

  1. Under **Allow apps to access your microphone**, set the toggle to **On**.