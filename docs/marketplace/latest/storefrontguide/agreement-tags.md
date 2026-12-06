

# Agreement tags

You can attach your own labels, called tags, to an AWS Marketplace agreement on the console, such as a cost center, a project code or an internal reference. Each tag is a key and a value. If the agreement began as a ServiceNow request through your storefront, the console also adds the ServiceNow request numbers for you. This page explains how to add, change and remove tags, and what the console does with what you type.

## Finding the page
<a name="agreement-tags-finding-page"></a>

1. Open the account that holds the agreement.

1. Choose **Offers** in the left navigation.

1. Open the **Agreements** tab.

1. Choose an agreement row. A **Details** panel opens on the right.

1. Scroll down to the **Tags** card, under the **Metadata** card.

You can also reach it from the **Customers** page (see [Customers](customers.md)):

1. Choose **Customers** in the left navigation and open a customer.

1. Open the customer's **Agreements** tab.

1. Choose an agreement row. An **Agreement details** panel opens on the right, with the same **Tags** card.

If the **Agreement details** panel cannot load the full agreement, it shows a shorter version of the details without the **Tags** card. An agreement opened from the **Metering** page has no **Tags** card.

The **Tags** card is not the **Metadata** card or its **Edit Metadata** button, which belong to the offer. It's also separate from usage allocation tags on the **Metering** page. For more information about usage allocation tags, see [Metering usage allocation tags](metering-usage-allocation-tags.md).

## Required roles
<a name="agreement-tags-required-roles"></a>


| Your role | What you can do | 
| --- | --- | 
| Owner or Admin | See, add, change and remove tags | 
| Account Admin on the account | See, add, change and remove tags | 
| Offer Management or Reporting Management | Open agreements, but not use tags. The Tags card shows "You don't have access to this account", and its table reads "No tags" even if the agreement has tags | 
| Listing Management only, or organization Viewer with no account role | Nothing. You cannot open agreements | 

If you hold more than one role, the role that allows the most applies. There is no view-only or tags-only role. To let someone work with tags, give them **Account Admin** on the account. That role controls the whole account, so grant it with care.

If you don't see the **Tags** card in an agreement's **Details** panel, it isn't turned on for your organization.

### API keys
<a name="agreement-tags-api-keys"></a>


| API key | What it can do | 
| --- | --- | 
| Created during connector setup, such as the Generate keys step of the AWS ACE connector | Read, add, change and remove tags in the account the connector is linked to | 
| Created on the API keys tab with Read access to Agreements | Read tags | 
| Created on the API keys tab with Read and write access to Agreements | Read, add, change and remove tags | 
+ If your **Organization** page has no **API keys** tab, you cannot create the last 2 kinds of key, and only keys created during connector setup apply to you.
+ Keys created during connector setup are not listed on the **API keys** tab. If you want a key limited to agreements, create one on the **API keys** tab with **Read** or **Read and write** access to **Agreements** only.

## To read an agreement's tags
<a name="agreement-tags-read-agreement-s-tags"></a>

1. Open the agreement's **Details** panel and find the **Tags** card. For more information about the Tags card, see [Finding the page](#agreement-tags-finding-page).

1. Read each row's **Key** and **Value**, and check its **Source**.

### Reading the Tags card
<a name="agreement-tags-reading-tags-card"></a>

The card is a table with 4 columns: **Key**, **Value**, **Source** and **Actions**. An agreement with no tags shows a single row reading "No tags". While the card loads, it briefly shows "No tags" even if the agreement has tags.

The **Source** column tells you where a tag came from:


| Source shows | What it is | Can you change it? | 
| --- | --- | --- | 
| manual | A tag added by you, another admin, or an API key | Yes. You can overwrite it or remove it | 
| servicenow | A tag the console added from the ServiceNow request behind the agreement | No. It is read-only | 

### ServiceNow tags
<a name="agreement-tags-servicenow-tags"></a>

When a buyer orders through your storefront with the [ServiceNow connector](connector-servicenow.md) set up, ServiceNow creates a request and a request item. If that order becomes an AWS Marketplace agreement, the console copies both numbers onto the agreement as 2 read-only tags. The following table describes them.


| Key | Value | Example | 
| --- | --- | --- | 
| snow.ticket | The ServiceNow request number | REQ0012345 | 
| snow.ticket\_item | The ServiceNow request item number | RITM0067890 | 
+ You do not need to do anything. These 2 numbers are the only details copied from ServiceNow.
+ The console adds them once, when the agreement first appears on the console. It doesn't update them if the request changes later.
+ Only agreements that started as a ServiceNow request through your storefront get them. Older agreements might not have them, and if adding them fails, the agreement still appears without them.
+ If several requests exist for the same storefront offer, the console uses the most recent one. If it matters, check the numbers in ServiceNow.

## To add a tag
<a name="agreement-tags-add-tag"></a>

1. Open the agreement's **Details** panel and find the **Tags** card.

1. In **Key**, enter the tag's name, for example `cost_center`. Use only unaccented letters (A-Z, a-z), digits, `_`, `-` and `.`.

1. In **Value**, enter the tag's value, for example `CC-4410`.

1. Choose **Add tag**. The button stays unavailable until both fields are filled in and the key is valid.

The table updates with the new tag and both fields clear. The new row is the confirmation.

## To change a tag
<a name="agreement-tags-change-tag"></a>

There is no **Edit** button. To change a value, add the tag again:

1. Enter the existing key in **Key**, exactly as it appears in the table.

1. Enter the new value in **Value**.

1. Choose **Add tag**.

The new value replaces the old one, and the tag keeps its place in the table.

Two things here are worth understanding, because they surprise people:
+ **Overwriting is silent.** The console does not warn you that the key already exists. If you meant to add a new tag and reused a key by accident, the old value is gone.
+ **Keys are case-sensitive.** `Cost_Center` and `cost_center` are 2 different tags. Typing a key with different capitals adds a second tag rather than changing the first.

## To remove a tag
<a name="agreement-tags-remove-tag"></a>

1. Find the tag's row in the **Tags** card.

1. Choose the trash icon in the **Actions** column.

The row disappears immediately. There is no confirmation and no undo. If you remove a tag by mistake, add it again with the same key and value.

## Limits
<a name="agreement-tags-limits"></a>


| What | Limit | Notes | 
| --- | --- | --- | 
| Length of a key | 121 characters | The console accepts up to 128 as you type, but a key longer than 121 is refused when you save it | 
| Length of a value | 1,024 characters | The Value field has no counter, so a long value is only refused when you save it | 
| Tags on one agreement | 50 | ServiceNow tags count towards this. With both present, you can add 48 of your own | 
| Total size of one agreement's tags | About 32 KB | All keys and values together. Accented and non-Latin letters take up more room | 
| How often you can save | About 10 times a minute on one agreement, plus an hourly limit | See the paragraph after this table | 

Each choice of **Add tag** or the trash icon can count as a save, even one that is refused. Each person has their own limit. If you reach it, the console tells you how many seconds to wait. After the hourly limit, the wait can be up to an hour.

## After you save a tag
<a name="agreement-tags-happens-after-save-tag"></a>

The console cleans some text before it saves it, and it doesn't warn you. After you save, check the saved tag in the table. The following table describes the rules. Most of these rules affect values. A key can contain only letters, digits, `_`, `-` and `.`, so the rule that matters most for a key is 2 hyphens in a row.


| If you enter | What happens when you save | 
| --- | --- | 
| Extra spaces, such as  CC 4410  | They are removed: CC 4410 | 
| A lone &, < or > | Each is saved as a short code (&amp;, &lt;, &gt;), and you see that code in the table. Each code also counts as several characters towards the limits | 
| A word inside angle brackets, such as <draft> or <TBD> | Most such text is removed. Some, such as <strong> or <code>, are kept, and a closing tag is added (for example, <code> is saved as <code></code>). Avoid angle brackets in values | 
| Some phrases that read like database or script commands | The console might remove that part of the text or replace it with [SANITIZED]. Ordinary words can trigger this. For example, Execute Q3 budget is saved as [SANITIZED]Q3 budget. A value such as onsite=yes, a word starting with "on" followed by =, is removed completely, which removes the tag | 
| Two hyphens in a row (--) | The console removes the 2 hyphens and everything after them. For example, CC--4410 is saved as CC | 
| A key that loses characters this way | The console saves the shorter key, which replaces any tag that already has that key. For example, cost--center is saved as cost | 
| A value with nothing left after these changes | The console doesn't save the tag, and it removes any existing tag with that key. The save still looks successful | 

## Notifications when a tag changes
<a name="agreement-tags-will-told-someone-changes-tag"></a>

No. A tag change doesn't do anything outside the card itself.
+ No one is notified. Adding, changing, or removing a tag sends no email and no console notification.
+ Buyers do not see tags. Your storefront doesn't show them.
+ Tags are not sent to AWS Marketplace. They don't become part of your AWS Marketplace agreement or offer, or AWS resource tags.
+ ServiceNow does not see tags. AWS Marketplace Storefront doesn't write your tags back to the ServiceNow request.

## Messages you might see
<a name="agreement-tags-messages-may-see"></a>

Most messages appear as a red banner at the top of the **Tags** card. Choose the **X** on the banner to close it.


| What you see | What it means | What to do | 
| --- | --- | --- | 
| Use letters, digits, \_ - . only | Shown under the fields. The key contains a character that is not allowed, or is longer than 128 characters | Remove spaces, accented letters and any symbol other than \_, - and .. Keep the key to 121 characters or fewer | 
| Invalid tag key format | The key is between 122 and 128 characters long | Shorten the key to 121 characters or fewer | 
| Validation failed. | The value is longer than 1,024 characters, or nothing valid was left of the key after characters were removed from it (see [After you save a tag](#agreement-tags-happens-after-save-tag)) | Shorten the value, or use a key made of plain words and numbers | 
| Cannot modify a resolver-managed tag | The key you typed matches a ServiceNow tag already on the agreement | Choose a different key. ServiceNow tags are read-only | 
| Agreement exceeds 50-tag limit | Adding this new key takes the agreement past 50 tags | Remove tags you no longer need, then try again. You can still change the value of an existing tag | 
| Agreement tags exceed the 32 KB limit | Saving makes the agreement's tags too large in total | Shorten some values or remove tags | 
| Rate limit exceeded | You made too many tag changes on this agreement in a short time. It can also appear when the card opens if you have opened this agreement's tags, or changed them, many times in a short time. A second message also appears: "Too many requests. Please try again in N seconds." | Wait the number of seconds shown, then try again | 
| You don't have access to this account | Your role does not allow tags | An organization Owner or Admin, or an Account Admin on the account, can give you Account Admin. For more information about the required roles, see [Required roles](#agreement-tags-required-roles). | 
| This feature is not available on your current plan. Please upgrade. | This feature isn't turned on for your organization. | No action on the console turns it on. | 
| Agreement not found | The agreement could not be found in this account | Reload the Agreements list | 
| Not found | The tags could not be reached on this agreement | Reload the page, then open the agreement again | 
| Failed to load tags | The tags could not be loaded, often because of a connection problem | Close the panel and open it again | 
| Failed to update tag | The save or removal did not go through, often because of a connection problem | Try again. If it keeps failing for the same value, simplify the value (remove symbols or markup) and try again | 
| An internal error occurred. | Something went wrong on our side | Try again later | 

## How your tags are protected
<a name="agreement-tags-tags-protected"></a>
+ Only the roles and API keys listed in [Required roles](#agreement-tags-required-roles) can add, change or remove tags.
+ Anyone who can open the account's agreements can see their tags. The **Offer Management** and **Reporting Management** roles can't see tags on the console. But tag values are in the agreement details that these roles can read. API keys with **Read** access to **Agreements** can read them too.
+ You can't change or remove ServiceNow tags on the console or through the API.
+ Tags belong to the agreement and its account. AWS Marketplace Storefront checks each request against your organization's roles and API keys. So users in other organizations can't reach your agreements or their tags.
+ AWS Marketplace Storefront stores tags encrypted, alongside the agreement, and keeps them for as long as the agreement exists. Our backups might keep a copy for a limited time after you remove a tag.
+ The console shows tag values as plain text and doesn't run them as code.
+ When someone saves a change, AWS Marketplace Storefront records who made it and which keys changed, but never the values. You can't see this record on the console, and there is no tag history.
+ Tag values are not checked for sensitive content. Do not put passwords, access keys or personal information in a tag.

## Notes
<a name="agreement-tags-notes"></a>
+ You add, change or remove one tag at a time. There is no import or bulk edit on the console.
+ When you export the **Agreements** list to Excel or CSV, the export doesn't include tags. You also can't search or filter the list by tag.
+ The **Tags** card loads when you open the panel and doesn't refresh on its own. If you and another admin edit the same agreement at the same time, the last save wins for any key that you both changed. Close and reopen the panel to see the latest tags.
+ If the **Tags** card was there before and has gone, reload the page.
+ You can close the panel at any time. The console discards anything that you typed into **Key** or **Value** but didn't save.
+ If the agreement already has a ServiceNow tag with the key `snow.ticket` or `snow.ticket_item`, you can't add your own tag with the same key. On other agreements you can, and it shows with Source `manual`. Avoid these keys for your own tags so they are not mistaken for ServiceNow numbers.
+ A key that starts with `manual.` is treated as the same key without it. For example, saving `manual.cost_center` replaces your `cost_center` tag. Avoid starting a key with `manual.`. If you do, the tag might show with a blank key or a key that still starts with `manual.`. The console might also be unable to remove it. Choosing its trash icon can also remove a different tag instead (for example, your `x` tag when the row shows `manual.x`).

## Related topics
<a name="agreement-tags-related"></a>
+ [Metering usage allocation tags](metering-usage-allocation-tags.md)
+ [Offers and agreements](marketplace-offers-agreements.md)