

# Supported features

Amazon DCV offers a Windows client, Linux client, web browser client, and macOS client. The clients offer similar feature sets, but there are some differences. Choose the Amazon DCV client that meets your specific requirements.

The following table compares the features that are supported by the Amazon DCV clients.


| Feature | [Windows client](client-windows.md) | [Web browser client](client-web.md) | [Linux client](client-linux.md) | [macOS client](client-mac.md) | 
| --- | --- | --- | --- | --- | 
| [Connect to Windows Amazon DCV servers](using-connecting.md) | Yes | Yes | Yes | Yes | 
| [Connect to Linux Amazon DCV servers](using-connecting.md) | Yes | Yes | Yes | Yes | 
| [QUIC UDP transport protocol](using-connecting.md) | Yes | No | Yes | Yes | 
| [Manage streaming modes](using-streaming.md) | Yes | Yes | Yes | Yes | 
| [Transfer files](using-transfer.md) | Yes | Yes | Yes | Yes | 
| [Print from sessions](using-print.md) | Yes | Yes1 | Yes | Yes | 
| [Copy and paste](using-copy-paste.md) | Yes | Yes | Yes | Yes | 
| [Smart card support](using-smartcard.md) | Yes | No | Yes | Yes | 
| [USB remotization support](using-usb.md) | Yes (installable client) | No | No | No | 
| [Connection file support](using-connection-file.md) | Yes | No | Yes | Yes | 
| Stereo 2.0 audio playback | Yes | Yes | Yes | Yes | 
| Surround sound audio playback | Yes (up to 7.1) | No | Yes (up to 5.1) | No | 
| Stereo 2.0 audio recording | Yes | Yes | Yes | Yes | 
| Touchscreen support | Yes (Windows 10 and later) | Yes2 | Yes | No | 
| Stylus support | Yes (Windows 10 and later) | Yes3 | Yes | Yes | 
| Gamepad support | Yes (Windows 10 and later) | Yes | No | Yes6 | 
| [Multiple monitor support](using-multiple-screens.md) | Yes | Yes4 | Yes | Yes | 
| [Extending full screen across selected monitors](using-multiple-screens.md) | Yes | Yes | Yes | Yes | 
| [Webcam support](using-webcam.md) | Yes | Yes5 | Yes | Yes | 
| [Setting time zone](setting-timezone.md) | Yes | Yes | Yes | Yes | 
| [Using accurate audio/video synchronization](using-av-sync.md) | Yes | No | Yes | Yes | 
| [Amazon DCV Extensions](https://docs.aws.amazon.com/dcv/latest/extsdkguide/what-is.html) | Yes | No | Yes | Yes | 
| [WebAuthN](https://docs.aws.amazon.com/dcv/latest/adminguide/config-webauthn-redirect.html) | Yes | No | Yes | Yes | 

<sup>1</sup>These clients support printing to a file only. They don't support printing to a local printer.

<sup>2</sup> Supported by Firefox, Edge, and Google Chrome.

<sup>3</sup> Supported in Chromium-based browsers only. This includes Google Chrome and Microsoft Edge version 79 and later. Tilt and pressure events aren't supported in other browsers.

<sup>4</sup>Support for up to two monitors.

<sup>5</sup>Supported in Chromium-based browsers only. This includes Google Chrome and Microsoft Edge version 79 and later. This doesn't include Firefox and Safari.

<sup>6</sup>Supported gamepads on macOS: DualShock 4 (PS4) and Xbox controllers. Third-party or compatible controllers are not supported.

For more information about the Amazon DCV server features, see [ Amazon DCV server features](https://docs.aws.amazon.com/dcv/latest/adminguide/servers.html#features) in the *Amazon DCV Administrator Guide*.