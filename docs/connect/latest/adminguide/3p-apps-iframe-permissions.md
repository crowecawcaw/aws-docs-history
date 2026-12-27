

# Iframe permissions for third-party applications

When you configure third-party applications, you can specify `iframe` permission settings. You can change these permissions after creating the application.

By default, Connect Customer grants every third-party application four `iframe` permissions: `allow-forms`, `allow-popups`, `allow-same-origin`, and `allow-scripts`. If an application needs more, you can request additional `iframe` permissions when you register it.

**Note**  
Support for these permissions might vary by browser implementation.


| Permission | Description | 
| --- | --- | 
| Allow |  | 
| clipboard-read | Controls whether the application is allowed to read data from the clipboard. This permission is currently supported by Chrome, but not by Firefox or Safari. | 
| clipboard-write | Controls whether the application is allowed to write data to the clipboard. This permission is currently supported by Chrome, but not by Firefox or Safari. | 
| microphone | Controls whether the application is allowed to use audio input devices. | 
| camera | Controls whether the application is allowed to use video input devices. | 
| hid | Controls whether the application can use the Web Human Interface Device (WebHID) API to communicate with human interface devices, such as headsets and foot pedals. When the application requests a device, the browser prompts the user to choose one. Chrome and other Chromium-based browsers currently support this permission, but Firefox and Safari do not. | 
| local-network-access | Controls whether the application can make requests to devices on the local network. Chrome versions 142–144 use this name. Chrome version 145 and later use local-network and loopback-network instead. To support all Chrome versions, specify all three permissions. | 
| local-network | Controls whether the application can make requests to hosts on a private network, such as local network addresses, private IP addresses, and .local names. Chrome version 145 and later support this permission. | 
| loopback-network | Controls whether the application can make requests to services that run on the same computer as the browser, such as localhost, 127.0.0.1, and ::1. Chrome version 145 and later support this permission. | 
| Sandbox |  | 
| allow-forms | Allows the page to submit forms. Supported by default. | 
| allow-popups | Allows the application to open popups. Supported by default. | 
| allow-same-origin | If this token is not used, the resource is treated as being from a special origin that always fails the same-origin policy (potentially preventing access to data storage, cookies, and some JavaScript APIs). Supported by default. | 
| allow-scripts | Allows the page to run scripts. Supported by default. | 
| allow-downloads | Allows downloading files through an <a> or <area> element with the download attribute, or through navigation that leads to a file download. | 
| allow-modal | Allows the page to open modal windows with Window.alert(), Window.confirm(), Window.print(), and Window.prompt(). Opening a <dialog> element is allowed regardless of this permission. | 
| allow-storage-access-by-user-activation | Allows the application to use the Storage Access API to request access to unpartitioned cookies. | 
| allow-popups-to-escape-sandbox | Allows the application to open a new browsing context without forcing the sandbox flags upon it. | 

## Sample configuration
<a name="3p-apps-iframe-permissions-sample-configuration"></a>

Configure iframe permissions with a template similar to the following.

For example, to grant clipboard permissions:

```json
{
    "IframeConfig": {
        "Allow": [
            "clipboard-read",
            "clipboard-write"
        ],
        "Sandbox": [
            "allow-forms",
            "allow-popups",
            "allow-same-origin",
            "allow-scripts"
        ]
    }
}
```

**Important notes**
+ If you leave the iframe configuration field blank or set it to empty braces (`{}`), Connect Customer grants the following sandbox permissions:
  + allow-forms
  + allow-popups
  + allow-same-origin
  + allow-scripts

  ```json
  {
      "IframeConfig": {
          "Allow": [],
          "Sandbox": ["allow-forms", "allow-popups", "allow-same-origin", "allow-scripts"]
      }
  }
  ```
+ To explicitly configure an application with no permissions, you must set empty arrays for both `Allow` and `Sandbox`:

  ```json
  {
      "IframeConfig": {
          "Allow": [],
          "Sandbox": []
      }
  }
  ```