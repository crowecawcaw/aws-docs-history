

# Supported features

Amazon DCV offers a Windows client, Linux client, web browser client, and macOS client. The clients offer similar feature sets, but there are some differences. Choose the Amazon DCV client that meets your specific requirements.

The following table compares the features that are supported by the Amazon DCV clients.


| Feature | [Windows client](client-windows.md) | [Web browser client](client-web.md) | [Linux client](client-linux.md) | [macOS client](client-mac.md) | 
| --- | --- | --- | --- | --- | 
| [Connect to Windows Amazon DCV servers](using-connecting.md) | ✓ | ✓ | ✓ | ✓ | 
| [Connect to Linux Amazon DCV servers](using-connecting.md) | ✓ | ✓ | ✓ | ✓ | 
| [QUIC UDP transport protocol](using-connecting.md) | ✓ | ✗ | ✓ | ✓ | 
| [Manage streaming modes](using-streaming.md) | ✓ | ✓ | ✓ | ✓ | 
| [Transfer files](using-transfer.md) | ✓ | ✓ | ✓ | ✓ | 
| [Print from sessions](using-print.md) | ✓ | ✓1 | ✓ | ✓ | 
| [Copy and paste](using-copy-paste.md) | ✓ | ✓ | ✓ | ✓ | 
| [Smart card support](using-smartcard.md) | ✓ | ✗ | ✓ | ✓ | 
| [USB remotization support](using-usb.md) | ✓ (installable client) | ✗ | ✗ | ✗ | 
| [Connection file support](using-connection-file.md) | ✓ | ✗ | ✓ | ✓ | 
| Stereo 2.0 audio playback | ✓ | ✓ | ✓ | ✓ | 
| Surround sound audio playback | ✓ (up to 7.1) | ✗ | ✓ (up to 5.1) | ✗ | 
| Stereo 2.0 audio recording | ✓ | ✓ | ✓ | ✓ | 
| Touchscreen support | ✓ (Windows 10 and later) | ✓ 2 | ✓ | ✗ | 
| Stylus support | ✓ (Windows 10 and later) | ✓ 3 | ✓ | ✓ | 
| Gamepad support | ✓ (Windows 10 and later) | ✓ | ✗ | ✓6 | 
| [Multiple monitor support](using-multiple-screens.md) | ✓ | ✓4 | ✓ | ✓ | 
| [Extending full screen across selected monitors](using-multiple-screens.md) | ✓ | ✓ | ✓ | ✓ | 
| [Webcam support](using-webcam.md) | ✓ | ✓ 5 | ✓ | ✓ | 
| [Setting time zone](setting-timezone.md) | ✓ | ✓ | ✓ | ✓ | 
| [Using accurate audio/video synchronization](using-av-sync.md) | ✓ | ✗ | ✓ | ✓ | 
| [Amazon DCV Extensions](https://docs.aws.amazon.com/dcv/latest/extsdkguide/what-is.html) | ✓ | ✗ | ✓ | ✓ | 
| [WebAuthN](https://docs.aws.amazon.com/dcv/latest/adminguide/config-webauthn-redirect.html) | ✓ | ✗ | ✓ | ✓ | 

<sup>1</sup>These clients support printing to a file only. They don't support printing to a local printer.

<sup>2</sup> Supported by Firefox, Edge, and Google Chrome.

<sup>3</sup> Supported in Chromium-based browsers only. This includes Google Chrome and Microsoft Edge version 79 and later. Tilt and pressure events aren't supported in other browsers.

<sup>4</sup>Support for up to two monitors.

<sup>5</sup>Supported in Chromium-based browsers only. This includes Google Chrome and Microsoft Edge version 79 and later. This doesn't include Firefox and Safari.

<sup>6</sup>Supported gamepads on macOS: DualShock 4 (PS4), DualSense (PS5), and Xbox controllers. Third-party or compatible controllers are not supported.

For more information about the Amazon DCV server features, see [ Amazon DCV server features](https://docs.aws.amazon.com/dcv/latest/adminguide/servers.html#features) in the *Amazon DCV Administrator Guide*.