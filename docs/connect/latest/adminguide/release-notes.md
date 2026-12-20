

# Release notes

## Version summary
<a name="version-summary"></a>

The following table summarizes the differences between Amazon Connect Customer Client Application versions. Version 4.0.0 is cumulative: it includes the capabilities introduced in 3.0.2 and the corrections delivered in 3.0.3, 3.0.4, 3.0.5, and 3.0.6.


| Version | Release date | Download | Summary | 
| --- | --- | --- | --- | 
| 4.0.0 | December 15, 2026 | [Download v4.0.0](https://d4yqf2f7seiym.cloudfront.net/builds/AmazonConnectClientWin-v4.0.0.zip) | Adds support for [Live screen monitoring](live-screen-monitoring.md) and reduces CPU usage during screen recording. | 
| 3.0.6 | November 6, 2026 | [Download v3.0.6](https://d4yqf2f7seiym.cloudfront.net/builds/AmazonConnectClientWin-v3.0.6.zip) | Improves policy-based redaction accuracy for browser windows during page loads and navigation. | 
| 3.0.5 | October 21, 2026 | - | Improves policy-based redaction accuracy, screen recording reliability, and installer upgrades. | 
| 3.0.4 | August 13, 2026 | - | Fixes an Amazon.Connect.Client.Messaging.NativeHost.exe crash during full browser shutdown and the resulting Windows Event Viewer errors. | 
| 3.0.3 | July 30, 2026 | - | Improves redaction completion at contact end, window-monitoring cleanup, and support for international characters in window titles. | 
| 3.0.2 | June 1, 2026 | - | Adds optional [policy-based screen recording redaction](rule-based-redaction-screen-recording.md) and supporting browser and Windows monitoring components. | 
| 2.0.3 | June 13, 2025 | - | Provides standard agent screen recording. It does not include policy-based redaction for screen recordings. | 

## Release notes for v4.0.0
<a name="release-notes-4-0-0"></a>

### Features
<a name="release-notes-4-0-0-features"></a>

Version 4.0.0 adds support for [Live screen monitoring](live-screen-monitoring.md) on Windows agent workstations. With live screen monitoring, a supervisor can see an agent's desktop in real time, during a contact.

### New components
<a name="release-notes-4-0-0-new-components"></a>

Version 4.0.0 adds the following new components:
+ Screen recorder (`AmazonConnectClientRecorder.exe`, a new executable) – Records the agent's screen.
+ Live screen monitoring – Monitors the agent's screen in real time during a contact.

### Improvements and fixes in 4.0.0
<a name="release-notes-4-0-0-fixes"></a>

Version 4.0.0 includes the following improvements and fixes:
+ Reduced CPU usage during screen recording.
+ Improved the proportions of screen recordings on workstations with a very wide desktop, for example three monitors side by side.

### System prerequisites
<a name="release-notes-4-0-0-prerequisites"></a>

No additional prerequisites need to be installed on the agent's workstation for this release.

If the agent workstation has endpoint security or application control software, allow `AmazonConnectClientRecorder.exe` in that software.

## Release notes for v3.0.6
<a name="release-notes-3-0-6"></a>

### Features
<a name="release-notes-features"></a>

No new features in this release. Version 3.0.6 is a fix release that improves policy-based screen recording redaction.

### New components
<a name="release-notes-new-components"></a>

No new components in this release.

### Fixes in 3.0.6
<a name="release-notes-fixes"></a>
+ Reduced brief over-redaction of browser windows during page loads and navigation when policy-based screen recording redaction is enabled.

### System prerequisites
<a name="release-notes-prerequisites"></a>

No additional prerequisites need to be installed on the agent's workstation for this release.

## Release notes for v3.0.5
<a name="release-notes-3-0-5"></a>

### Features
<a name="release-notes-3-0-5-features"></a>

No new features in this release. Version 3.0.5 is a fix release that improves policy-based screen recording redaction, screen recording reliability, and the installer.

### New components
<a name="release-notes-3-0-5-new-components"></a>

No new components in this release.

### Fixes in 3.0.5
<a name="release-notes-3-0-5-fixes"></a>
+ Improved the accuracy and responsiveness of policy-based screen recording redaction, especially for browser windows.
+ Improved the reliability of starting new screen recordings.
+ Improved installer upgrades and error reporting.

### System prerequisites
<a name="release-notes-3-0-5-prerequisites"></a>

No additional prerequisites need to be installed on the agent's workstation for this release.

## Release notes for v3.0.4
<a name="release-notes-3-0-4"></a>

### Features
<a name="release-notes-3-0-4-features"></a>

Compared with version 2.0.3, version 3.0.x adds optional [policy-based screen recording redaction](rule-based-redaction-screen-recording.md). Configured in contact flows, it creates a separate redacted recording using URL or window title rules in denylist or allowlist mode, with no agent action required.

### New components
<a name="release-notes-3-0-4-new-components"></a>
+ Browser helper (`Amazon.Connect.Client.Messaging.NativeHost.exe`, a new executable) – Relays browser context from the extension to the Amazon Connect Customer Client Application.
+ Window-monitoring library (`Amazon.Connect.Client.WindowMonitor.dll`, a new library) – Tracks application-window changes and positions.

### Fixes in 3.0.4
<a name="release-notes-3-0-4-fixes"></a>
+ Fixed a `NativeHost.exe` crash that could occur after complete browser shutdown, and eliminated associated Windows Event Viewer error logs. Closing only the CCP tab or another browser tab did not trigger the defect. Screen recordings and other Connect Customer features were unaffected in earlier versions as `NativeHost.exe` automatically restarts whenever the agent reopens the browser and CCP.

### System prerequisites
<a name="release-notes-3-0-4-prerequisites"></a>

No additional prerequisites need to be installed on the agent's workstation for this release.