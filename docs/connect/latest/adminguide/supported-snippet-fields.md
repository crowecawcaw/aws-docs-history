

# Supported widget snippet fields in Connect Customer that are customizable

The following table lists the communications widget snippet fields that you can customize. Example code after the table shows how to use the snippet fields.


| Snippet field | Type | Description | Additional documentation | 
| --- | --- | --- | --- | 
| `snippetId` | String | Mandatory, auto-generated | n/a | 
| `styles` | String | Mandatory, auto-generated | n/a | 
| `supportedMessagingContentTypes` | Array | Mandatory, auto-generated | n/a | 
| `customLaunchBehavior` | Object | Customize how your website renders and launches the hosted widget icon | [Customize widget launch behavior and button icon for your website hosted in Connect Customer](customize-widget-launch.md), later in this topic | 
| `authenticate` | Function | Callback function to enable JWT security on your website | [Step 2: Specify the website domains where you expect to display the communications widget](add-chat-to-website.md#chat-widget-domains), earlier in this section. | 
| `customerDisplayName` | Function | Pass the customer display name when initializing a contact | [Pass the customer display name when a Connect Customer chat starts](pass-display-name-chat.md), later in this section. | 
| `customStyles` | Object | Override the default CSS styles | [Pass custom properties to override the defaults in the communications widget in Connect Customer](pass-custom-styles.md), later in this section. | 
| `chatDurationInMinutes` | Number | The total duration of the newly started chat session | Default: 1500 - Min 60, Max: 10080 | 
| `enableLogs` | Boolean | Enable the debugging logs | Default: false | 
| `language` | String | Connect Customer can do translations for supported ISO-639 format language codes. For more information, see [ https://en.wikipedia.org/wiki/List\_of\_ISO\_639-1\_codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).This would not translate custom text overrides and message content (both sent and received). | Default: en\_US. Supported: 'cs\_CZ', 'da\_DK', 'de\_DE', 'en\_AU', 'en\_CA', 'en\_GB', 'en\_US', 'es\_ES', 'fi\_FI', 'fr\_FR', 'hu\_HU', 'id\_ID', 'it\_IT', 'ja\_JP', 'ko\_KR', 'nl\_NL', 'nn\_NO' 'pt\_BR', 'pt\_PT', 'sk\_SK', 'sv\_SE', 'zh\_CN', 'zh\_TW' | 
| `disableCSM` | Boolean | Disable tracking of the client-side metrics from the communication widget. | Default: false | 
| `disableAsyncViewResponse` | Boolean | Controls how a customer's text message is handled while a view is awaiting a response. When `true`, text the customer sends while a view is displayed is delivered to the flow as the view's response—typically taking the view's no match branch—instead of being sent as a regular chat message. This does not prevent the customer from typing or sending; the message composer remains enabled. | Default: `false`. When `false`, text messages sent while a view is pending are delivered as normal chat messages and are not processed by the view's flow block. Set to `true` only when your flow is designed to consume free-text input as a view response. | 
| `enableEventReplay` | Boolean | Specifies whether your `registerCallback` callbacks for `PARTICIPANT_JOINED`, `PARTICIPANT_LEFT`, and `SYSTEM_MESSAGE` also run for events that they missed during a reconnect or before a page refresh. | Default: `false`. Set to `true` if these callbacks update your website or the widget, such as calling `hideComposer(false)` when an agent joins. After a page refresh, these callbacks run again for all of these events that occurred earlier in the current chat, including ones that they already handled. | 
| `nonce` | String | Handshake value between iframe and customer website csp policy. Example: customer csp allows 1234 nonce value, iframe which pulls in another script must have the same 1234 nonce value so that browser knows it is a trusted script by iframe parent site. | Default: undefined | 
| `customizationObject` | Object | Customize the widget layout and transcript | For more information, see [Additional customizations for your Connect Customer chat widget](pass-customization-object.md), later in this section. | 
| `contactAttributes` | Object | Pass attributes to the contact flow directly from snippet code, without any JWT setup | For more information, see [ Pass contact attributes when a chat initializes](https://docs.aws.amazon.com/connect/latest/adminguide/pass-contact-attributes-chat.html). | 
| `customDisplayNames` | Object | Override the System or Bot display name and logo configurations set in the Amazon Connect admin website. | For more information, see [ How to pass override system and bot display names and logos for the communications widget ](https://docs.aws.amazon.com/connect/latest/adminguide/pass-custom-styles.html#pass-override-system). | 
| `contactMetadataHandler` | Function | Callback function to access contactId. For example, add an event listener to handle scenarios like calling the StopContact function with the contactId when the browser tab is closed or maintaining chat persistence with a previous contactId.  |  | 
| `registerCallback` | Object | This allows to execute callbacks for the exposed lifecycle events. <br />For more information, see [amazon-connect-chatjs](https://github.com/amazon-connect/amazon-connect-chatjs).  | +  System exposed events are `'PARTICIPANT_IDLE'` , `'CHAT_ENDED'`, ` 'PARTICIPANT_RETURNED'`, `'PARTICIPANT_JOINED'`, `'PARTICIPANT_LEFT'`, ` 'CONNECTION_ESTABLISHED'`, `'CONNECTION_LOST'`, `'SYSTEM_MESSAGE'`, and ` 'AUTHENTICATION_INITIATED'`. `AUTHENTICATION_INITIATED` callback is executed when the contact reaches the [Authenticate Customer](authenticate-customer.md) flow block. The `SYSTEM_MESSAGE` callback runs for each system message, such as a prompt from your flow. <br />+  Custom exposed events are `WIDGET_FRAME_CLOSED`.   | 
| `initialMessage` | String | Message to be sent to the newly created chat. Length Constraints: Minimum of 1, Maximum of 1024. | To invoke the Lex bot configured in the contact flow using an initial message, modify the [Get customer input flow block](get-customer-input.md) by selecting the **Initialize bot with message** option. For more information, see [How to configure Get customer input flow block](get-customer-input.md#get-customer-input-properties). | 
| `authenticationParameters` | Object | This enables the [Authenticate Customer](authenticate-customer.md) flow block | For more information, see [Enable customer authentication](enable-connect-managed-auth.md). | 
| `mockLexBotTyping` | Boolean | Enable mocking typing indicator for Lex Bot messages. | Default: false | 
| `customStartChat` | Function | Callback function to call Start Chat API from your backend. | For more information, see [Hosted widget UI with custom Start Chat API](https://github.com/amazon-connect/amazon-connect-chat-interface#option-3-hosted-widget-ui-with-custom-start-chat-api)  | 

The following example shows how to add snippet fields to the HTML script that adds the chat widget to your web site.

```javascript
(function(w, d, x, id) {   /* ... */})(window, document, 
'amazon_connect', 'widgetId');
 amazon_connect('snippetId', 'snippetId');
 amazon_connect('styles', /* ... */);
 amazon_connect('registerCallback', {
    // Custom event example
    // WIDGET_FRAME_CLOSED
    /**
     * This event is triggered when user clicks on the chat widget close button, 
     * either widget close button was clicked when error in the chat session or normally by the user. 
     * This event can be used for webview use cases to go back to main app
     * 
     * @param {string} status - The reason for widget closure
     *   - "error_chat": Indicates the user clicked on widget close button due to an error in the chat session
     *   - "close_chat": Indicates the user clicked on widget close button normally by the user
     */
    'WIDGET_FRAME_CLOSED': (eventName, { status }) => {
        // You can implement custom logic based on the status value(error_chat or close_chat)
        if (status == "error_chat") {
            // handle error chat
        } else if (status == "close_chat") {
            // handle close chat  
        } 
    },
    // System event example
    /**
     * chatDetails: { 
     *     contactId: string, 
     *     participantId: string,
     *     participantToken: string,
     * }
     * data: {
     *     AbsoluteTime?: string,
     *     ContentType?: string,
     *     Type?: string,
     *     ParticipantId?: string,
     *     DisplayName?: string,
     *     ParticipantRole?: string,
     *     InitialContactId?: string
     * }
     */
    'PARTICIPANT_JOINED': (eventName, { chatDetails, data }) => {
        alert(`${data.ParticipantRole} joined the chat.`);
    },
    'event_Name_3': callback(function),
    'event_Name_4': callback(function),
    // ...
}); 
amazon_connect('initialMessage', 'Your initial message string');
amazon_connect('enableEventReplay', true);
// ... 
amazon_connect('snippetFieldHere', /* ... */);
<script/>
```