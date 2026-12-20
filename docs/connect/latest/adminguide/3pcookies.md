

# Allow Connect Customer to access cookies

Connect Customer uses cookies for authentication. Google Chrome requires you to authorize the use of Connect Customer cookies.

When you sign in to a Contact Control Panel (CCP) that another website embeds, an **Allow access to cookies** banner can appear. The CCP shows the following banner by default.

![The default Allow access to cookies banner.](https://docs.aws.amazon.com/connect/latest/adminguide/images/cookie-banner-default-ccp.png)


Or, the website that embeds the CCP can show a customized banner like the following.

![A customized Allow access to cookies banner.](https://docs.aws.amazon.com/connect/latest/adminguide/images/cookie-banner-custom-ccp.png)


**To grant access to cookies**

1. On the **Allow access to cookies** banner, choose **Grant access**.

1. At the next prompt, choose **Allow**.

You might need to repeat these steps periodically, for example, if your organization requires it every 30 days.

Your administrator manages how Connect Customer works with third-party cookies. For more information, see [Using Connect Customer with third-party cookies](admin-3pcookies.md).

## Grant access later
<a name="deny"></a>

If you don't choose **Grant access**, you can't sign in to the CCP.

**To grant access later**

1. Navigate to `chrome://settings/content/storageAccess`.

1. In the left navigation menu, choose **Privacy and security**.

1. Choose **Third-party cookies**.

1. Under **You blocked these sites from using info they've saved about you**, delete any entries associated with `awsapps.com` or `connect.aws`, as shown in the following image.  
![Chrome cookie settings with the list of blocked sites.](https://docs.aws.amazon.com/connect/latest/adminguide/images/3pcookies-delete.png)

1. Close your browser.

1. Open the CCP.

1. When prompted, choose **Grant access**, and then choose **Allow**.