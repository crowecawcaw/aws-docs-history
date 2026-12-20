

# Managing mobile settings

Mobile settings allow AWS Quick admins to enhance data security and maintain compliance standards for users accessing Quick through mobile devices. These settings apply to all users accessing Quick through the mobile application.

**To access mobile settings:**

1. Open the [Quick console](https://quicksight.aws.amazon.com/).

1. Choose the user icon at the top right, and then choose **Manage AWS Quick**.

1. Under the **Security** section, choose **Mobile settings**.

1. Choose settings to enhance your data security on mobile devices:
   + **Require use of biometrics or PIN to unlock device** - Check the box to enable this security requirement. When enabled, users must use fingerprint recognition, Face ID, device PINs, or other biometric authentication methods supported by their device to access AWS Quick.
   + **Require devices to use the latest version of the mobile operating system** - Check the box to enable this security requirement. When enabled, users must keep their mobile devices' operating systems up to date to access AWS Quick.

1. To manage how long users can remain logged in on mobile devices:

   1. Locate the **Current session lifetime for all devices** setting.

   1. Select the desired duration from the dropdown menu. The maximum session lifetime depends on your identity provider:
      + **IAM Identity Center**: Maximum session lifetime is 7 days.
      + **All other identity providers**: Maximum session lifetime is 30 days (default).

      The minimum session lifetime for all identity providers is 12 hours.

   1. Choose **Update** to apply your changes.

For instructions on turning voice mode on or off for mobile users, see [Managing custom permissions in AWS Quick](managing-custom-permissions.md). The setting applies to desktop and mobile.

## Best practices
<a name="mobile-best-practices"></a>
+ Regularly review and update mobile security settings to align with your organization's security policies
+ Set an appropriate session lifetime that balances security with user convenience
+ Enable biometric/PIN requirements for additional security, especially when dealing with sensitive data
+ Keep operating system requirements enabled to ensure devices have the latest security updates
+ Communicate changes in mobile settings to your users before implementation