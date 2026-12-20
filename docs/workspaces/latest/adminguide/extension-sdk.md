

# Amazon DCV Extension SDK for WorkSpaces

DCV enables high-performance remote access to WorkSpaces instances for a wide range of workloads and use cases. With the Amazon DCV Extension SDK, developers can customize the DCV WorkSpaces experience for end users, including:
+ Facilitating custom hardware support.
+ Enhancing the usability of third-party applications in remote sessions. For example, adding local audio termination for VoIP applications or local video playback for conferencing applications.
+ Providing accessibility software like screen readers with information about the remote session and applications running remotely.
+ Allowing security software to analyze the security posture of the local endpoint to allow conditional access policies.
+ Performing arbitrary data transfers over an established remote session.

For information about getting started with the Amazon DCV Extension SDK, see [What is the Amazon DCV Extension SDK?](https://docs.aws.amazon.com/dcv/latest/extsdkguide/what-is.html) in the *Amazon DCV Extension SDK Developer Guide*. The SDK is available in the [aws-samples/dcv-extension-sdk](https://github.com/aws-samples/dcv-extension-sdk) repository on the GitHub website. For integration examples, see the [aws-samples/dcv-extension-sdk-samples](https://github.com/aws-samples/dcv-extension-sdk-samples) repository on the GitHub website.

## Requirements
<a name="extension-sdk-requirements"></a>

To use the DCV Extension SDK with WorkSpaces, you need the following:
+ WorkSpaces that use the DCV streaming protocol.
+ A WorkSpace that runs Windows, Ubuntu, Red Hat Enterprise Linux, or Rocky Linux.
+ One of the following WorkSpaces client applications:
  + Windows client version 5.9.0.4110 or later
  + macOS client version 5.31.0 or later
  + Linux client version 2025.1 or later

  The Android and iOS client applications and Web Access don't support the DCV Extension SDK.
+ Extensions enabled on the WorkSpace. By default, WorkSpaces doesn't support extensions, so you must enable them:
  + For Windows WorkSpaces, see [Configure extensions for DCV](group_policy.md#extensions).
  + For Linux WorkSpaces, see [Enable or disable extensions](manage-linux-workspaces.md#linux_extensions).