

# Securely connect your distribution to a bucket

*Private origin access* lets your Amazon Lightsail distribution serve content from a private Lightsail bucket. With private origin access enabled, your distribution reads objects from the bucket, so you don't need to make any objects public or change your bucket access to **All objects are public and read-only**. The bucket can stay set to **All objects are private**, and your distribution has read access to it. When you choose a bucket as the origin, the distribution connects to the bucket over HTTPS.

## How private origin access works
<a name="distribution-private-origin-access-how-it-works"></a>

When you enable private origin access, Lightsail grants your distribution read access to the private bucket, and the distribution serves the bucket's objects to visitors over HTTPS. You don't manage public permissions or object ACLs for the content that the distribution serves. The bucket stays private, and your distribution can read from it.

**Important**  
Private origin access controls how your distribution reaches your bucket. It does not make the served content private. Any object that your distribution serves is publicly reachable by anyone who has your distribution's URL. Publish only content that you intend to be public, and don't place private or sensitive objects in a bucket that you use for website hosting.

**Note**  
When you enable private origin access, you can access your bucket's contents from your distribution even with account-level Block Public Access enabled. For more information, see [Block public access for buckets](amazon-lightsail-block-public-access-for-buckets.md).

## Enable or disable private origin access
<a name="distribution-private-origin-access-configure"></a>

You select **Enable private origin access** when you create a distribution with a bucket as the origin. You can also enable or disable it later on the distribution's management page.

The following image shows **Enable private origin access** selected in the **Hosting settings** section.

![The Hosting settings section with the Enable private origin access check box selected.](https://docs.aws.amazon.com/lightsail/latest/userguide/images/amazon-lightsail-static-site-private-origin-access.png)


After you disable private origin access, your distribution can't read objects in a private bucket. Requests for objects that aren't in the distribution's cache return an Access Denied error (HTTP `403`), unless the objects are public.

**Note**  
When you disable private origin access, your distribution and your web browser can continue to serve previously cached objects until the cache expires or you reset it. To clear the distribution cache, choose **Reset cache** on your distribution's management page. For more information, see [Reset the cache for your distribution](amazon-lightsail-resetting-distribution-cache.md).

For a full walkthrough, see [Host a static site using a Lightsail bucket and distribution](amazon-lightsail-static-site-hosting-tutorial.md).

## Related information
<a name="distribution-private-origin-access-related"></a>
+ [Block public access for buckets](amazon-lightsail-block-public-access-for-buckets.md)
+ [Add custom error responses to your distribution](amazon-lightsail-distribution-custom-error-responses.md)
+ [Host a static site using a Lightsail bucket and distribution](amazon-lightsail-static-site-hosting-tutorial.md)
+ [Understand distribution origins](amazon-lightsail-distribution-origins.md)