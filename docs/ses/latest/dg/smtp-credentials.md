

# Obtaining Amazon SES SMTP credentials using IAM

**Note**  
Mail Manager SMTP is the recommended option for sending email over SMTP. For setup instructions, see [Creating SMTP credentials using Mail Manager](smtp-credentials-mail-manager.md). This topic describes the IAM user credential option.

You need Amazon SES SMTP credentials to access the SES SMTP interface.

## Requirements for the Amazon SES SMTP interface
<a name="ses-smtp-interface-requirements"></a>

To send email using the Amazon SES SMTP interface, you need the following:
+ The SMTP endpoint address. For a list of Amazon SES SMTP endpoints, see [SMTP endpoints](https://docs.aws.amazon.com/general/latest/gr/ses.html#ses_smtp_endpoints) in the *AWS General Reference*.
+ The SMTP interface port number. The port depends on the connection method. For more information, see [Connect to the Amazon SES SMTP interface](#smtp-credentials-connect).
+ An SMTP user name and password. SMTP credentials are unique to each AWS Region. You need SMTP credentials for each Region where you use this interface. An IAM-based SMTP user name is a 20-character string of letters and numbers.
**Important**  
Your SMTP credentials aren't identical to your AWS access keys. They also differ from the credentials that you use to sign in to the Amazon SES console. For more information, see [Types of Amazon SES credentials](send-email-concepts-credentials.md).

## Connect to the Amazon SES SMTP interface
<a name="smtp-credentials-connect"></a>

After you create the credentials, configure your SMTP client to connect to the regional Amazon SES SMTP endpoint. All connections require Transport Layer Security (TLS). Use STARTTLS or TLS Wrapper to establish an encrypted connection.

Some software uses the term Secure Sockets Layer (SSL) for TLS settings. Check your software documentation to confirm whether it supports STARTTLS, TLS Wrapper, or both.

Amazon Elastic Compute Cloud (Amazon EC2) throttles email traffic over port `25` by default. Use another port or submit a [Request to Remove Email Sending Limitations](https://aws-portal.amazon.com/gp/aws/html-forms-controller/contactus/ec2-email-limit-rdns-request). You can also use an [Amazon Virtual Private Cloud (Amazon VPC) endpoint](send-email-set-up-vpc-endpoints.md).

### STARTTLS
<a name="smtp-credentials-connect-starttls"></a>

With STARTTLS, you can upgrade an unencrypted connection to an encrypted connection. Use STARTTLS on port `25`, `587`, or `2587`. For protocol details, see [RFC 3207](https://www.ietf.org/rfc/rfc3207.txt) on the IETF website.

**To establish a STARTTLS connection**

1. Connect to the SMTP endpoint and issue an `EHLO` command.

1. Wait for the endpoint to announce STARTTLS support.

1. Issue the `STARTTLS` command and complete TLS negotiation.

1. Issue another `EHLO` command over the encrypted connection.

### TLS Wrapper
<a name="smtp-credentials-connect-tls-wrapper"></a>

With TLS Wrapper, you can start an encrypted connection without first establishing an unencrypted connection. It is also known as SMTP Secure (SMTPS) or the Handshake Protocol. Use TLS Wrapper on port `465` or `2465`.

Your client initiates TLS and uses it for the complete SMTP session. The endpoint presents its certificate before the client issues an `EHLO` command. TLS Wrapper is an older protocol, but many clients still support it.

## Email information to provide
<a name="smtp-parameters"></a>

Your SMTP client application assembles the message. The required information depends on the application that you use. At a minimum, the SMTP exchange requires the following:
+ a source address
+ a destination address
+ message data

If you enable feedback forwarding, bounces, complaints, and delivery notifications go to the `MAIL FROM` address. SES doesn't use a `Reply-To` address for these notifications.

## Obtaining SES SMTP credentials using the SES console
<a name="smtp-credentials-console"></a>

**Requirement**  
An IAM user can create SES SMTP credentials, but the user's policy must give them permission to use IAM itself, because SES SMTP credentials are created by using IAM. Your IAM policy must allow you to perform the following IAM actions: `iam:CreateUser`, `iam:CreateGroup`, `iam:PutGroupPolicy`, `iam:AddUserToGroup`, and `iam:CreateAccessKey`. If you try to create SES SMTP credentials using the console and your IAM user doesn't have these permissions, you may see an error or the SMTP credentials may be created without the proper policy settings.

**Important**  
Some of the IAM actions referenced above, specifically `iam:PutGroupPolicy` and `iam:AddUserToGroup`, have the [Permission management](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_understand-policy-summary-access-level-summaries.html#access_policies_access-level) access level which is the highest IAM level because it gives permission to grant or modify resource permissions in the service. Therefore, to improve the security of your AWS account, it is highly recommended that you restrict or regularly monitor these policies that include the Permissions management access level classification.

**To create your SMTP credentials**

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. Choose **SMTP settings** in the left navigation pane - this will open the **Simple Mail Transfer Protocol (SMTP) settings** page.

1. Choose **Create SMTP Credentials** in the upper-right corner - the IAM console will open.

1. (Optional) If you need to view, edit, or delete SMTP users you’ve already created, choose **Manage my existing SMTP credentials** in the lower-right corner - the IAM console will open. Details for managing SMTP credentials is given following these procedures.

1. For **Create User for SMTP**, type a name for your SMTP user in the **User Name** field. Alternatively, you can use the default value that is provided in this field. When you finish, choose **Create user** in the bottom-right corner.

1. Select **Show** under *SMTP password* - your SMTP credentials are shown on the screen.

1. Download these credentials by choosing **Download .csv file** or copy them and store them in a safe place, because you can't view or save your credentials after you close this dialog box.

1. Choose **Return to SES console**.

You can view a list of the SMTP credentials you've created using this procedure in the IAM console under **Access management** and choosing **Users** followed by using the search bar to find all users that you've assigned SMTP credentials.

You can also use the IAM console to delete existing SMTP users. To learn more about deleting users, see [Managing IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_manage.html) in the *IAM Getting Started Guide*.

If you want to change your SMTP password, delete your existing SMTP user in the IAM console. Then, to generate a new set of SMTP credentials, complete the previous procedures.

## Obtaining SES SMTP credentials by converting existing AWS credentials
<a name="smtp-credentials-convert"></a>

If you have a user that you set up using the IAM interface, you can derive the user's SES SMTP credentials from their AWS credentials.

**Important**  
Don't use temporary AWS credentials to derive SMTP credentials. The SES SMTP interface doesn't support SMTP credentials that have been generated from temporary security credentials. 

**To enable the IAM user to send email using the SES SMTP interface**

1. Derive the user's SMTP credentials from their AWS credentials by using the algorithm provided in this section following these procedures.

   Because you're starting from AWS credentials, the SMTP user name is the same as the AWS access key ID, so you only need to generate the SMTP password.

1. Sign in to the AWS Management Console and open the IAM console at [https://console.aws.amazon.com/iam/](https://console.aws.amazon.com/iam/).

1. Under **Access management**, choose **Polices** followed by **Create policy**.

1. In the **Policy editor**, select **JSON** and remove any example code in the editor.

1. Paste to the following permissions policy into the editor:

------
#### [ JSON ]

****  

   ```json
   {
   "Version":"2012-10-17",		 	 	 
       "Statement": [
           {
   "Effect": "Allow",
               "Action": "ses:SendRawEmail",
               "Resource": "*"
           }
       ]
   }
   ```

------

1. Select **Next** and enter `AmazonSesSendingAccess` in the **Policy name** field followed by **Create policy**.

1. Under **Access management**, choose **User groups** followed by **Create group**.

1. Enter `AWSSESSendingGroupDoNotRename` in the **User group name** field.

1. Add SMTP users to the group by selecting them from the **Add users to the group** table.

1. Attach the `AmazonSesSendingAccess` policy created previously by selecting it from the **Attach permissions policies** table followed by **Create user group**.

For more information about using SES with IAM, see [Identity and access management in Amazon SES](control-user-access.md).

**Note**  
Although you can generate SES SMTP credentials for any IAM user, we recommend that you create a separate IAM user when you generate your SMTP credentials. For information about why it's good practice to create users for specific purposes, go to [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/IAMBestPractices.html).

The following pseudocode shows the algorithm that converts an AWS secret access key to an SES SMTP password.

```
 1. // Modify this variable to include your AWS secret access key
 2. key = "{{wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY}}";
 3.             
 4. // Modify this variable to refer to the AWS Region that you want to use to send email.
 5. region = "{{us-west-2}}";
 6.             
 7. // The values of the following variables should always stay the same.
 8. date = "11111111";
 9. service = "ses";
10. terminal = "aws4_request";
11. message = "SendRawEmail";
12. version = 0x04;
13. 
14. kDate = HmacSha256(date, "AWS4" + key);
15. kRegion = HmacSha256(region, kDate);
16. kService = HmacSha256(service, kRegion);
17. kTerminal = HmacSha256(terminal, kService);
18. kMessage = HmacSha256(message, kTerminal);
19. signatureAndVersion = Concatenate(version, kMessage);
20. smtpPassword = Base64(signatureAndVersion);
```

Some programming languages include libraries that you can use to convert an IAM secret access key into an SMTP password. This section includes a code example that you can use to convert an AWS secret access key to an SES SMTP password using Python.

**Note**  
The following example uses **f-strings** that were introduced in Python 3.6; if using an older version, they won't work.
In the following example, the list of SMTP\_REGIONS is simply an example—your actual list of regions could be shorter or longer depending on which regions you plan to send email in as you'll need SMTP credentials for each AWS Region.

------
#### [ Python ]

```python
#!/usr/bin/env python3

import hmac
import hashlib
import base64
import argparse

# Regions that have an Amazon SES SMTP endpoint, as listed at
# https://docs.aws.amazon.com/general/latest/gr/ses.html
SMTP_REGIONS = [
    "us-east-2",  # US East (Ohio)
    "us-east-1",  # US East (N. Virginia)
    "us-west-1",  # US West (N. California)
    "us-west-2",  # US West (Oregon)
    "ap-south-1",  # Asia Pacific (Mumbai)
    "ap-northeast-3",  # Asia Pacific (Osaka)
    "ap-northeast-2",  # Asia Pacific (Seoul)
    "ap-southeast-1",  # Asia Pacific (Singapore)
    "ap-southeast-2",  # Asia Pacific (Sydney)
    "ap-northeast-1",  # Asia Pacific (Tokyo)
    "ca-central-1",  # Canada (Central)
    "eu-central-1",  # Europe (Frankfurt)
    "eu-west-1",  # Europe (Ireland)
    "eu-west-2",  # Europe (London)
    "eu-west-3",  # Europe (Paris)
    "eu-north-1",  # Europe (Stockholm)
    "sa-east-1",  # South America (Sao Paulo)
    "us-gov-west-1",  # AWS GovCloud (US)
    "us-gov-east-1",  # AWS GovCloud (US)
]

# These values are required to calculate the signature. Do not change them.
DATE = "11111111"
SERVICE = "ses"
MESSAGE = "SendRawEmail"
TERMINAL = "aws4_request"
VERSION = 0x04


def sign(key, msg):
    return hmac.new(key, msg.encode("utf-8"), hashlib.sha256).digest()


def calculate_key(secret_access_key, region):
    if region not in SMTP_REGIONS:
        raise ValueError(f"The {region} Region doesn't have an SMTP endpoint.")

    signature = sign(("AWS4" + secret_access_key).encode("utf-8"), DATE)
    signature = sign(signature, region)
    signature = sign(signature, SERVICE)
    signature = sign(signature, TERMINAL)
    signature = sign(signature, MESSAGE)
    signature_and_version = bytes([VERSION]) + signature
    smtp_password = base64.b64encode(signature_and_version)
    return smtp_password.decode("utf-8")


def main():
    parser = argparse.ArgumentParser(
        description="Convert a Secret Access Key to an SMTP password."
    )
    parser.add_argument("secret", help="The Secret Access Key to convert.")
    parser.add_argument(
        "region",
        help="The AWS Region where the SMTP password will be used.",
        choices=SMTP_REGIONS,
    )
    args = parser.parse_args()
    print(calculate_key(args.secret, args.region))


if __name__ == "__main__":
    main()
```

To obtain your SMTP password by using this script, save the preceding code as `smtp_credentials_generate.py`. Then, at the command line, run the following command:

```
python {{path/to/}}smtp_credentials_generate.py {{wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY}} {{us-east-1}}
```

In the preceding command, do the following:
+ Replace {{path/to/}} with the path to the location where you saved `smtp_credentials_generate.py`.
+ Replace {{wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY}} with the secret access key that you want to convert into an SMTP password.
+ Replace {{us-east-1}} with the AWS Region in which you want to use the SMTP credentials.

When this script runs successfully, the only output is your SMTP password.

------

## Migrating a SMTP user from an existing inline policy to a group policy (security recommendation)
<a name="migrate-inline-policy-to-group"></a>

**Important**  
If you created SES SMTP credentials before September 6, 2024, an inline policy and a tag have been attached to your SMTP user. SES is moving away from inline policies and encourages you to do the same as a security recommendation.

Before migrating a SMTP user off of an existing inline policy to a group policy, you must first create an IAM user group with the SES permissions policy to take the place of the inline policy. If you've already created this IAM user group, or it was automatically created for SMTP credentials you created from September 6, 2024 onward, you can skip directly to *step 10* in the following procedures.

**To migrate from an existing inline policy to a managed group**

1. Sign in to the AWS Management Console and open the IAM console at [https://console.aws.amazon.com/iam/](https://console.aws.amazon.com/iam/).

1. Under **Access management**, choose **Polices** followed by **Create policy**.

1. In the **Policy editor**, select **JSON** and remove any example code in the editor.

1. Paste to the following permissions policy into the editor:

------
#### [ JSON ]

****  

   ```json
   {
   "Version":"2012-10-17",		 	 	 
       "Statement": [
           {
   "Effect": "Allow",
               "Action": "ses:SendRawEmail",
               "Resource": "*"
           }
       ]
   }
   ```

------

1. Select **Next** and enter `AmazonSesSendingAccess` in the **Policy name** field followed by **Create policy**.

1. Under **Access management**, choose **User groups** followed by **Create group**.

1. Enter `AWSSESSendingGroupDoNotRename` in the **User group name** field.

1. Add SMTP users to the group by selecting them from the **Add users to the group** table.

1. Attach the `AmazonSesSendingAccess` policy created previously by selecting it from the **Attach permissions policies** table followed by **Create user group**.

   Now that you've created the IAM user group with the SES permissions policy, you can migrate a SMTP user from their current inline policy to this group policy as explained in the remaining steps.

1. Under **Access management**, choose **Users** followed by selecting the SMTP user you want to migrate.

1. Select the **Groups** tab and choose **Add user to groups**.

1. Select the `AWSSESSendingGroupDoNotRename` group followed by **Add user to group(s)**.

1. Select the **Permissions** tab and confirm that there are two rows listed with `AmazonSesSendingAccess` the in the **Policy name** column, one with *Inline* and one with *Group `AWSSESSendingGroupDoNotRename`* listed in the **Attached via** column.

1. Select only the row that contains `AmazonSesSendingAccess` in the **Policy name** column and *Inline* in the **Attached via** column followed by **Remove** and confirm with **Remove policy**.

   Verify the row with *Group `AWSSESSendingGroupDoNotRename`* in the **Attached via** column remains.

1. Select the **Tags** tab followed by **Manage tags**.

1. Select **Remove** next to the row that contains *InvokedBy* in the **Key** column and *SESConsole* in the **Value** column followed by **Save changes**.

**Important**  
The `AmazonSesSendingAccess` policy (either as an inline or group policy or both) must remain attached to the SMTP user to make sure their sending is not impacted. Only remove the inline policy after the group policy is attached to your user. 