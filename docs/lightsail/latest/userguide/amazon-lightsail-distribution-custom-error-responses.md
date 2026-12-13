

# Add custom error responses to your Amazon Lightsail distribution

A *custom error response* tells your Amazon Lightsail distribution to return a page and a status code that you choose when the origin returns an error. Instead of showing visitors a raw error from the origin, the distribution serves the response page that you specify. For example, you can return a branded `404.html` page when a visitor requests an object that doesn't exist.

## How custom error responses work
<a name="distribution-custom-error-responses-how-it-works"></a>

Suppose a visitor requests a page that doesn't exist on your site, such as `{{your-distribution-domain}}/{{page-that-doesnt-exist}}`. The origin can't serve the page, so it returns an HTTP error status code. Without a custom error response, the visitor sees the raw error page from your Amazon Lightsail distribution.

For a bucket that uses private origin access, the raw error page shows an Access Denied error, as in the following example.

```xml
<Error>
  <Code>AccessDenied</Code>
  <Message>Access Denied</Message>
</Error>
```

When you set a custom error response, the visitor sees your custom error page instead, such as a `404.html` page in your bucket. You can also return a different HTTP status code to the visitor than the one the origin returned. For example, you can return `404` to the visitor even when the origin returned `403`.

**Note**  
Make sure the response page object exists in your bucket before you add the custom error response, as described in [Configure a custom error response](amazon-lightsail-configuring-distribution-custom-error-responses.md). If the object is missing, the distribution can't serve your custom page and returns the status code from that attempt instead.

The distribution caches an error response for the length of time set in **Minimum TTL (seconds)**, the minimum time to live (TTL) for the error response. When that time has passed, the distribution sends the next request for the object to the origin to check whether the object is available. The default is 10 seconds. Choose a duration based on the following trade-offs:
+ A short duration sends more requests to your origin than a long duration. For 5xx errors, the extra requests can make the problem that caused the error worse.
+ A long duration can keep returning the error response or your custom error page for a long time after the object becomes available again.

## When you need a custom error response for a static site
<a name="distribution-custom-error-responses-when-to-use"></a>

When you host a static site with a bucket origin and private origin access enabled, requests for objects that don't exist in the bucket return HTTP **403** (Forbidden). Without a custom error response, visitors who follow a broken link or mistype a path see a raw 403 error. To avoid this, map the 403 error code to a friendly page in your bucket, such as `/404.html`, so that visitors see a helpful page instead.

## Settings you configure
<a name="distribution-custom-error-responses-settings"></a>

When you add a custom error response, you configure the following settings:
+ **Error response type** – Choose what the distribution returns when the origin returns the HTTP error code:
  + **Default error response** – Returns the default error response for the HTTP error code instead of a page that you specify. You can still set **Minimum TTL (seconds)** to control how long the distribution caches the error. The console selects this option by default.
  + **Custom error response** – Returns a page that you specify in **Response path**, with the status code that you choose in **HTTP response code**.
+ **HTTP error code** – The error status code from the origin that you want to match, such as `403` or `404`. The custom error response applies only when the origin returns this code. Each HTTP error code can have only one custom error response.
+ **Minimum TTL (seconds)** – The minimum length of time that the distribution caches the error response before it checks the origin again for that object. Enter a value from 0 to 31536000 (one year). If you don't specify a value, the distribution uses a default of 10 seconds.
+ **Response path** – The path to the object that the distribution serves in place of the error, for example `/404.html`. The path is relative to the root of your bucket. It must begin with a forward slash (/), and it can't contain spaces or the characters \#, %, or ^. This setting appears only when you choose **Custom error response**.
+ **HTTP response code** – The status code that the distribution returns to the visitor along with the response page, for example `404` or `200`. This setting appears only when you choose **Custom error response**.

For instructions on adding a custom error response, see [Configure a custom error response](amazon-lightsail-configuring-distribution-custom-error-responses.md).

## HTTP error codes and what they mean
<a name="distribution-custom-error-responses-codes"></a>

Your distribution can return a custom error response for the following HTTP error codes. 4xx codes mean the request couldn't be fulfilled because of a client or request problem; 5xx codes mean the origin encountered a problem and couldn't fulfill the request.


| HTTP code | Type | What it means | 
| --- | --- | --- | 
| 400 | 4xx | Bad Request — the request was malformed. | 
| 403 | 4xx | Forbidden — the object can't be accessed. For a static site that uses private origin access, requests for objects that don't exist in the bucket return 403. | 
| 404 | 4xx | Not Found — the requested object doesn't exist. | 
| 405 | 4xx | Method Not Allowed — the request method isn't allowed for the object. | 
| 414 | 4xx | URI Too Long — the request URL is too long to process. | 
| 416 | 4xx | Range Not Satisfiable — the requested byte range of the object can't be served. | 
| 500 | 5xx | Internal Server Error — the origin encountered an unexpected error. | 
| 501 | 5xx | Not Implemented — the origin doesn't support the functionality to fulfill the request. | 
| 502 | 5xx | Bad Gateway — the origin returned an invalid response. | 
| 503 | 5xx | Service Unavailable — the origin is temporarily unable to handle the request. | 
| 504 | 5xx | Gateway Timeout — the origin didn't respond in time. | 

For more information about how distributions handle these status codes, see [How CloudFront processes HTTP 4xx and 5xx status codes from your origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HTTPStatusCodes.html).

## Topics
<a name="distribution-custom-error-responses-topics-toc"></a>
+ [Configure a custom error response](amazon-lightsail-configuring-distribution-custom-error-responses.md)

## Related information
<a name="distribution-custom-error-responses-related"></a>
+ [Reset the cache for your distribution](amazon-lightsail-resetting-distribution-cache.md)
+ [Configure caching for your distribution](amazon-lightsail-changing-default-cache-behavior.md)
+ [Host a static site using a Lightsail bucket and distribution](amazon-lightsail-static-site-hosting-tutorial.md)