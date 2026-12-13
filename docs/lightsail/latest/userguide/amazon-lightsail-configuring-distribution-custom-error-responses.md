

# Configure a custom error response for your Lightsail distribution

You add, edit, and delete custom error responses on the **Details** tab of your Amazon Lightsail distribution's management page, in the **Custom Error Responses** part of the **Hosting settings** section. The **Hosting settings** section appears only for distributions that use a Lightsail bucket as the origin. You add custom error responses after you create the distribution.

A distribution can have up to 10 custom error responses, and each HTTP error code can have only one custom error response. For the meaning of each setting, see [Settings you configure](amazon-lightsail-distribution-custom-error-responses.md#distribution-custom-error-responses-settings).

## Prerequisites
<a name="distribution-custom-error-responses-prerequisites"></a>

Before you add a custom error response, complete the following prerequisites:
+ Create a distribution that uses a Lightsail bucket as its origin. For instructions on creating a distribution, see [Create and configure a distribution](amazon-lightsail-creating-content-delivery-network-distribution.md).
+ Upload the response page object to your bucket at the path you plan to specify. For example, if you set the response path to `/404.html`, the object `404.html` must be present in the root of your bucket. If the response page object is missing, the distribution can't serve it. For a bucket that uses private origin access, visitors see an Access Denied error (HTTP `403`) instead of your error page.

## Add a custom error response
<a name="distribution-custom-error-responses-add"></a>

Complete the following procedure to add a custom error response to your distribution.

1. Sign in to the [Lightsail console](https://lightsail.aws.amazon.com/).

1. In the left navigation pane, choose **Networking**.

1. Choose the name of the distribution that you want to add a custom error response to.

1. On the **Details** tab, scroll to the **Custom Error Responses** part of the **Hosting settings** section, and choose **Add custom error response**.

   A panel titled **Add custom error response** opens. If the distribution already has 10 custom error responses, the button isn't available.

1. For **Error response type**, choose one of the following options:
   + **Default error response** – Return the default error response for the HTTP error code.
   + **Custom error response** – Return a page that you specify.

1. For **HTTP error code**, choose the error code from the origin that you want to match, for example `403`. Codes that already have a custom error response aren't available.

1. For **Minimum TTL (seconds)**, the minimum time to live (TTL) for the error response, keep the default of 10 seconds or enter a value from 0 to 31536000 (one year). For how this value affects your distribution, see [How custom error responses work](amazon-lightsail-distribution-custom-error-responses.md#distribution-custom-error-responses-how-it-works).

1. If you chose **Custom error response**, complete the following settings:

   1. For **Response path**, enter the path to the response page object in your bucket, for example `/404.html`. The path must begin with a forward slash (/), and it can't contain spaces or the characters \#, %, or ^.

   1. For **HTTP response code**, choose the status code that the distribution returns to the visitor with the response page, for example `404`.

   The following example shows the completed panel for a custom error response that maps HTTP error code `403` to the `/404.html` page.  
![The Add custom error response panel with Custom error response selected, HTTP error code set to 403 Forbidden, Minimum TTL (seconds) set to 10, Response path set to /404.html, and HTTP response code set to 404 Not Found, above the Cancel and Save buttons.](https://docs.aws.amazon.com/lightsail/latest/userguide/images/amazon-lightsail-distribution-add-custom-error-response.png)

1. Choose **Save**.

   The panel closes, and a message confirms that you updated the custom error responses for your distribution. The new custom error response appears in the **Custom Error Responses** table.

   In the following example, the table shows the new custom error response. The **Actions** column in each row has an edit icon (pencil) and a delete icon (trash can).  
![The Custom Error Responses table on the distribution's Details tab, with one row that shows HTTP error code 403, Minimum TTL (seconds) 10, Response path /404.html, and HTTP response code 404. The Actions column shows an edit icon (pencil) and a delete icon (trash can).](https://docs.aws.amazon.com/lightsail/latest/userguide/images/amazon-lightsail-distribution-custom-error-responses-table.png)

## Edit a custom error response
<a name="distribution-custom-error-responses-edit"></a>

Complete the following procedure to change the settings of an existing custom error response.

1. Sign in to the [Lightsail console](https://lightsail.aws.amazon.com/).

1. In the left navigation pane, choose **Networking**.

1. Choose the name of the distribution that has the custom error response that you want to edit.

1. On the **Details** tab, scroll to the **Custom Error Responses** table in the **Hosting settings** section.

1. In the row of the custom error response, choose the edit icon (pencil) in the **Actions** column. The image at the end of [Add a custom error response](#distribution-custom-error-responses-add) shows this icon.

   A panel titled **Edit error response** opens with the current settings of the custom error response.

1. Change the settings that you want to update. You can choose a different **HTTP error code**, except for codes that another custom error response already uses.

   If you change **Error response type** from **Custom error response** to **Default error response**, the **Response path** and **HTTP response code** values aren't saved.

1. Choose **Save**.

   The panel closes, and a message confirms that you updated the custom error responses for your distribution.

## Delete a custom error response
<a name="distribution-custom-error-responses-delete"></a>

Complete the following procedure to delete a custom error response. After you delete it, your distribution returns the default error response for that HTTP error code.

1. Sign in to the [Lightsail console](https://lightsail.aws.amazon.com/).

1. In the left navigation pane, choose **Networking**.

1. Choose the name of the distribution that has the custom error response that you want to delete.

1. On the **Details** tab, scroll to the **Custom Error Responses** table in the **Hosting settings** section.

1. In the row of the custom error response, choose the delete icon (trash can) in the **Actions** column. The image at the end of [Add a custom error response](#distribution-custom-error-responses-add) shows this icon.

1. In the **Delete Custom Error Response** dialog, choose **Delete**. To keep the custom error response, choose **Cancel**.

   The dialog closes, and a message confirms that you deleted the custom error response for the HTTP error code.

## Examples
<a name="distribution-custom-error-responses-examples"></a>
+ Map HTTP error code **403** to response path `/404.html` with HTTP response code **404**. This is the recommended configuration for a static site that uses private origin access, where missing objects return 403.
+ Map HTTP error code **404** to response path `/404.html` with HTTP response code **404**, for cases where the origin returns a 404 directly.