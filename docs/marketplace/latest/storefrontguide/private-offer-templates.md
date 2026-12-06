

# Private offer templates

A private offer template is a saved, reusable private offer for one of your products. It holds the pricing, contract or usage length, payment schedule, end user license agreement (EULA) choice and how long the offer stays open. You start an offer from a template instead of from scratch, and automated offers use templates to create offers at checkout. This page covers creating, using, changing and removing templates, and how they work with automated offers.

## Finding the page
<a name="private-offer-templates-finding-page"></a>

1. Choose **Offers** in the left navigation.

1. Open the **Offer Templates** tab.

Templates belong to an account, so you see the templates for the account you are working in. Templates also appear on the **Create** menu under **Offer**, in **Search Template** and **Save template**. They also appear on your storefront's **Automated Offers** page.


| Column | What it shows | 
| --- | --- | 
| Template Name | The name you gave the template | 
| Type | Single Product or Multi Product | 
| Offer Type | Direct, or CPPO (Channel Partner Private Offer) for a product you resell | 
| Created Date | When it was created | 
| Created By | Who created it. Older templates show - (see [Notes](#private-offer-templates-notes)) | 
| Updated Date | When it was last changed | 
| Last Used | When an offer was last created from it, by anyone on the account or by an automated offer | 

At the top of the list are a search field, **Refresh** and **Export**. Each row has a menu with **Use**, **Edit**, **Clone** and **Delete**. Search matches the name, type, offer type or creator. To search by type, use `product` for **Single Product** and `cart` for **Multi Product**.

## Required roles
<a name="private-offer-templates-required-roles"></a>


| Your role | What you can do | 
| --- | --- | 
| Organization Owner or Admin | Everything on this page, including choosing a template in the Automated Offers form | 
| Account Admin or Offer Management on the account | See, create, use, edit, clone, delete and export the account's templates, and save an offer as a template | 
| Storefront Admin | Open Automated Offers, but the Offer template list is empty. You can still edit or delete an existing automated offer, including changing which products and buyer groups get the templates already on it | 

If you can create channel partner private offers (CPPOs), you can also create CPPO templates.

If you don't see the **Offer Templates** tab, it isn't turned on for your organization.

## To create a template
<a name="private-offer-templates-create-template"></a>

These steps make a direct template, for a product you own.

1. On the **Offers** or **Offer Templates** tab, choose **Create** > **Offer Template**. This opens **Create Private Offer Template**.

1. Enter a **Template Name** (see [Limits](#private-offer-templates-limits)).

1. Choose **Single Product** as the **Private Offer Template Type**. **Multi Product** templates cannot be used in **Search Template** or automated offers.

1. Under **Select ISV**, choose **Self** ("Create private offer for the products you own").

1. Choose the product under **Select Product**. Only Limited and Public products are listed, and DaaS products are not.

1. Select **Flexible payment schedule** if you want buyers to pay in installments. It isn't available for Subscription products.

1. Choose **Next**.

On the next page, set the template's pricing and terms:

1. Fill in pricing and terms as you do for an offer. You add buyers and the offer name later.

1. Under **EULA version**, choose the EULA. To use your own, choose **Custom EULA**, then upload your documents under **EULA files**:
   + Choose **Add file** for another file.
   + Each file is checked after upload. Wait until it shows **Ready to use**. For more information about file checks, see [Secure file uploads](secure-file-uploads.md).
   + AWS Marketplace Storefront combines the files into one PDF, in the order listed. To change the order, use the up and down arrows.

1. Under **Offer expiration**, choose **Offer expiry days**.

1. Choose **Create Template**.

You return to the tab and see "Offer template added successfully". Nothing is saved until you choose **Create Template**, and drafts are not kept.

### Differences for a CPPO template
<a name="private-offer-templates-different-cppo-template"></a>

For more information about how channel partner private offers (CPPOs) work, see [Channel partner private offers (CPPO)](marketplace-coselling-partners.md#channel-partner-private-offers).

Follow the preceding steps, with these changes:

1. At step 4, choose the ISV (the software seller whose product you resell). Only independent software vendors (ISVs) that have given you a selling authorization are listed.

1. At step 5, the products listed are the ISV's products in those selling authorizations.

1. Under **Select Selling Authorization**, choose a **Selling Authorization** and the **Selling Authorization Type**.

1. If **Accept reseller contract** appears, select the check box that starts with "I accept the Reseller Contract".

1. On the pricing step, set your price in the **Price adjustment** card:
   + Enter a **Markup** percentage, or a **Fixed price** if the selling authorization has a payment schedule.
   + If **Price adjustment method** appears, choose **Apply markup percentage** or **Customize payment schedule** (see [Custom payment schedules](custom-payment-schedules.md)).
   + If you entered your own installments under **Flexible payment schedule**, the card is not shown.

1. Skip the **EULA version** step. A CPPO template uses the ISV's EULA, shown under **ISV legal terms and documentation**.

1. At the last step, choose **Save Template** instead of **Create Template**.

The selling authorization sets some things for you:
+ If it already sets a payment schedule, **Flexible payment schedule** is selected, and you can't change it.
+ If it has limits (specific buyers, single use, a time limit or a usage cap), the console warns you. Every offer from the template has the same limits, so a single-use authorization gives one offer only.

## To save an offer I am building as a template
<a name="private-offer-templates-save-offer-am-building-as"></a>

1. Choose **Create** > **Offer**, go through **Contract Metadata** and **Create Private Offer** with **Self** as the ISV, and fill in the pricing step.

1. Set the offer expiry date. You can't save a template without one.

1. Choose **Save template**, enter a **Template Name**, and choose **Save**.

You see "Template saved successfully", and the button becomes **Update template**.

Everything on the pricing step is saved, including the **Offer Name**, with dates turned into day counts from today. Buyer AWS account IDs and opportunities are never stored.

This dialog does not check for duplicate names, so use a name that is not already on the **Offer Templates** tab.

Afterward, use **Edit** to fix 2 things:
+ An Amazon Machine Image (AMI) template saved this way has a **Usage duration** that already includes the contract duration. Before you attach it to an automated offer, set **Usage duration** to the number of days after the contract ends.
+ An installment dated today is saved as day 0. Change it to 1 or later.

## To create an offer from a template
<a name="private-offer-templates-create-offer-from-template"></a>

**Search Template** and **Save template** appear only on a new direct offer, not on a draft opened with **Review offer** or on a CPPO offer. For a CPPO offer, use **Use** on the tab.

### From the tab
<a name="private-offer-templates-from-tab"></a>

1. Choose **Use** on the template's row.

1. On **Contract Metadata**, fill in any metadata and choose **Next**.

1. On **Create Private Offer**, check the product and enter the buyer's AWS account IDs. Choose **Next**.

1. On the pricing step, check the pricing, terms and dates.

1. Under **Offer metadata**, replace the **Offer Name** with a name for this buyer. It is filled in with the name saved in the template, or with `offer-<product title>`.

1. Review and submit the offer as usual.

### From inside an offer
<a name="private-offer-templates-from-inside-offer"></a>

1. Choose **Create** > **Offer**. Complete **Contract Metadata**, then on **Create Private Offer** choose **Self**, the product and the buyer's AWS account IDs, and choose **Next**.

1. On the pricing step, choose the template in **Search Template**. Only **Single Product** templates for this product are listed.

1. Check the filled-in pricing step and continue as usual.

### Saving changes back to a template
<a name="private-offer-templates-saving-changes-back-template"></a>

Changes you make apply to this offer only, unless you save them back:


| You started from | **Search Template** shows | Button reads | Choosing it | 
| --- | --- | --- | --- | 
| Use on the tab | Nothing | Save template | Creates a new template. The original is unchanged. To save back to the original, pick it in Search Template first. That replaces what you entered, so make your changes after picking it, then choose Update template | 
| A template you picked in Search Template | That template | Update template | Overwrites that template, without asking you to confirm | 

## To change a template
<a name="private-offer-templates-change-template"></a>

1. On the **Offer Templates** tab, choose **Edit** on the template's row.

1. On **Update Private Offer Template**, make your changes. To replace the EULA, upload a new one. Otherwise the current one is kept. Uploaded files are checked before they're used. For more information about file checks, see [Secure file uploads](secure-file-uploads.md).

1. Choose **Update Template** (**Save Template** for a CPPO template).

You see "Offer template updated successfully". A template that an automated offer uses can still be changed, apart from its **Private Offer Template Type**, and the changes apply to every later checkout.

## To clone a template
<a name="private-offer-templates-clone-template"></a>

1. On the tab, choose **Clone** on the template's row.

1. In the **Clone "{{template name}}"** dialog, enter a **Template name**.

1. Choose **Create template**.

You see "Offer template cloned successfully". The clone is a separate template in the same account, with you as creator.

## To delete a template
<a name="private-offer-templates-delete-template"></a>

1. On the **Offer Templates** tab, open the template's row menu and choose **Delete**.

1. Enter `delete me` in the box.

1. Choose **Delete**.

You see "Offer template deleted successfully". Inside an offer, you can also choose the trash icon next to the template in **Search Template**, enter `delete`, and choose **Delete**.

Deleting is permanent. You can't delete a template that an automated offer uses. First remove it from that automated offer, choose a different template there, or delete that automated offer.

## To export my templates
<a name="private-offer-templates-export-templates"></a>

1. Search first if you want only some templates. The file holds the rows currently shown.

1. Choose **Export**, then **Excel (.xls)** or **CSV (.csv)**.

**Export** is unavailable when the list is empty. **Excel (.xls)** saves an .xlsx file. In the file, the **Type** column reads `PRODUCT` for **Single Product** and `CART` for **Multi Product**.

## To use a template in an automated offer
<a name="private-offer-templates-use-template-automated-offer"></a>

1. Open your storefront and choose **Automated Offers** in the left navigation.

1. Choose **Add**. This opens **Create Automated Offer**.

1. Enter a **Name**, and choose the products under **Select products**. Choose only the product that the template was made for. AWS Marketplace Storefront always creates the offer for the template's product, whatever is in the buyer's cart. If different products need different templates, create a separate automated offer for each product.

Choose a template for each buyer group, as follows:

1. In the first row, choose an **Offer template**. The list shows **Single Product** templates from every account in your organization, by name only. So give templates names that identify the product and account. Pick one from the account that sells the product, because AWS Marketplace Storefront creates the offer in that account.

1. In the same row, open **Buyer group** and select each group that gets this template.

1. To give other groups a different template, choose **\+** at the end of a row and fill in the new row. Every row needs a template and at least one group. Each template and each group can appear in only one row. Choose a row's trash icon to remove it.

1. Leave the switch next to the dialog title on. While it's off, AWS Marketplace Storefront creates no offers. Every field in the dialog is also unavailable, including **\+** and the trash icon.

1. Choose **Create**.

### To change or remove a template on an automated offer
<a name="private-offer-templates-change-remove-template-automated-offer"></a>

1. Open your storefront and choose **Automated Offers**.

1. Open the automated offer's row menu and choose **Edit**. This opens **Update Automated Offer**.

1. If the switch next to the dialog title is off, turn it on.

1. Make your change:
   + To give a group a different template, choose a different **Offer template** in its row, or move the group to another row's **Buyer group** list.
   + To stop a template going to one group, clear that group in the row's **Buyer group** list. The row must keep at least one group.
   + To add a template, choose **\+** at the end of a row and fill in the new row.
   + To remove a template, choose the trash icon on its row.

1. Choose **Update**. The button becomes available only after you change something.

An automated offer always has at least one template row, so the trash icon is unavailable while there is only one. To stop using that template, choose a different one in the row. To stop the automated offer instead, turn off the switch and choose **Update**. Or delete it. Open its row menu, choose **Delete**, enter `delete me`, and choose **Delete**. You see "Automated offer deleted successfully".

### To find which automated offer uses a template
<a name="private-offer-templates-find-automated-offer-uses-template"></a>

The type is locked on **Edit**, and the **Delete** dialog says the template is in use. To find the automated offer, select each one on the **Automated Offers** page. Its details show **Template Assignments**.

## Limits
<a name="private-offer-templates-limits"></a>


| What | Limit | 
| --- | --- | 
| Template Name | Up to 100 characters, different from every other template on the account, and no < > / or \\ | 
| Offer expiry days | 1 to 30 when you create the template | 
| Custom EULA files | Up to 5 files. Each is a PDF up to 10 MB or a TXT up to 256 KB | 
| Payment installments | Up to 60 | 
| Currencies | USD, AUD, EUR, GBP, and JPY | 
| Dimension lists | Up to 100 entries in each | 
| Templates shown | At most 1,000 on the Offer Templates tab and in the Automated Offers list, oldest first. Newer ones past that point are not shown, so delete templates you no longer use | 

### How dates are counted
<a name="private-offer-templates-dates-counted"></a>

A template stores days, not dates. Each time you use it, the dates are worked out again from that day. An offer made on January 1 from a 30-day template expires on January 31.


| Field | Counted from | Rule | 
| --- | --- | --- | 
| Offer expiry days | The day the offer is created | A template saved from an offer keeps the number of days to the expiry date you set | 
| Subscription end days (Subscription products) | The day the offer is created | More than the offer expiry days | 
| Usage duration, direct (AMI, no flexible payment schedule) | The end of the contract duration | More than the offer expiry days | 
| Usage duration, CPPO (AMI, no flexible payment schedule) | The day the offer expires | Longer than the contract duration | 
| Each installment (Invoice day(s)) | The day the offer is created | A whole number, 1 or more. No two on the same day, at most one before the offer expires, and none after the contract ends | 

For each installment, you enter the number of days between the offer's creation and the buyer's invoice. The smallest value is 1, the day after you create the offer. You can't enter 0, a negative number, or part of a day. For example, an installment set to 30 on an offer created on January 1 is invoiced on January 31.

For a direct AMI template, **Use** and **Search Template** ignore the template's **Usage duration**. They set the earliest usage end date allowed, so set the date that you want on the pricing step. Automated offers do use it. Usage ends at checkout, plus the contract duration, plus the **Usage duration**.

## After you attach a template to an automated offer
<a name="private-offer-templates-happens-after-attach-template-automated"></a>

Buyers in the group see the template's pricing before checkout, even if you hide prices for that group. Use dimension names and units that a buyer understands.

At checkout, AWS Marketplace Storefront creates a private offer from the template and counts its dates from checkout. The offer's name is the template name, followed by the buyer's AWS account ID and the order number. So don't put internal notes in template names.

If a template can't become a valid offer, AWS Marketplace Storefront skips that offer and doesn't tell you. The rest of the order goes through. To avoid this, fix the template problems in the following table.


| Template that is skipped | Fix before you attach it | 
| --- | --- | 
| An older template with no Offer expiry days | For more information about older templates, see [Notes](#private-offer-templates-notes). | 
| A CPPO template whose selling authorization has run out | Choose another selling authorization | 
| A software as a service (SaaS) Contract template with usage dimensions not in USD (it saves without an error) | The currency cannot be changed on a template that has usage dimensions. Remove it from the automated offer and attach a template in USD | 
| An AMI template with an Hourly contract duration | Choose a contract duration that is not Hourly | 

## Notifications when a template changes
<a name="private-offer-templates-will-told-template-changes"></a>

No. Template changes send no email or notification, and no activity history records them. The tab doesn't show who last edited a template.

## Messages you might see
<a name="private-offer-templates-messages-may-see"></a>


| What you see | What it means | What to do | 
| --- | --- | --- | 
| This feature is not available on your current plan. Please upgrade. | This feature isn't turned on for your organization. | No action on the console turns it on. | 
| You don't have access to this account | Your role does not include templates on this account | Ask for Offer Management or Account Admin on the account, or Owner or Admin on the organization | 
| You are not authorized (on Automated Offers, with an empty Offer template list) | Your role cannot list templates on this page | Ask an organization Owner or Admin to choose the template | 
| No products available in this organization to create offer | There is no product you can choose under Select Product | For Self, check that the product is Limited or Public and is not a DaaS product. For an ISV, check its selling authorizations | 
| Offer template not found | When saving an automated offer: one of its templates no longer exists, or belongs to an account that was removed | Choose a different Offer template for that row, or remove the row | 
| Still loading the selling authorization for this template, try again in a moment. | After Use or Edit on a CPPO template, you chose Next before the selling authorization finished loading | Wait a moment, then choose Next again | 
| Required field | A row on an automated offer has no template or group, or a CPPO template has no Fixed price (shown under Fixed Amount) | Fill in the field, then save again | 
| TXT EULA files must be saved as UTF-8 and use Western European (Latin-1) characters only | A TXT EULA uses characters that are not allowed | Save it as UTF-8 with Western European characters only, or upload a PDF | 
| A TXT file can be up to 256 KB. Upload a PDF for a longer document. | A TXT EULA file is larger than 256 KB | Upload it as a PDF (up to 10 MB) instead | 
| Enter at least 1 Day, or Add at least 1 Day | An installment's invoice day (or First invoice day when you generate a schedule) is 0 or less | Enter a whole number of days of 1 or more | 
| This name is already in use, please use a unique name | Another template on the account has this exact name | Choose a different name | 
| Template Name must be at most 100 characters | The name is too long | Shorten it | 
| Must not contain <, >, or / | The name has a character that is not allowed | Remove <, > and / from the name | 
| Each template can only be selected once. | The same template is in more than one row on an automated offer | Put all the groups for that template in one row | 
| Each group can only be selected once. | The same buyer group is in more than one row on an automated offer | Keep each group in one row only | 
| Set an offer expiry date before saving the template. | You chose Save template before setting an expiry date | Set the offer expiry date, then save | 
| A message starting "template details are invalid at:" followed by field names | A field is missing or out of range, or the name contains <, > or \\ | Fix the fields named, then try again | 
| The template could not be saved. Try again. / Offer template could not be saved | Saving failed for another reason | Try again | 
| Private offer template not found. / Failed to fetch private offer templates | The template was deleted, or the list could not load | Choose Refresh | 
| A message starting "Deleting private offer template failed." / The template could not be deleted. Try again. | Deleting failed, and the template is still there | Read any reason given, then try again | 
| This template is being used on Storefront Automated Offers and cannot be deleted. / This offer template is used by storefront automated offers. Remove it from those automated offers before deleting the template. | An automated offer uses the template | For more information about deleting a template, see [To delete a template](#private-offer-templates-delete-template). | 
| You cannot edit this field because this template is being used on Storefront Automated Offers. | The type is locked while an automated offer uses the template | Other fields can still be changed | 
| The selected selling authorization is no longer available. Select another selling authorization to continue. | The selling authorization a CPPO template relies on has gone | Choose another selling authorization | 
| The payment schedule saved on this template no longer matches the selling authorization's installments or pricing. The authorization's base schedule was applied instead. | The ISV's selling authorization changed since the template was saved | Check the schedule before submitting | 
| The product dimensions saved on this template no longer match the selling authorization's dimensions. Enter the quantities again to continue. | The selling authorization's dimensions changed | Enter the quantities again | 

## How your templates are protected
<a name="private-offer-templates-templates-protected"></a>
+ Nothing goes to AWS Marketplace until you or an automated offer creates an offer from a template.
+ Every template belongs to one account. Only people with access to that account see it on the **Offer Templates** tab. Other organizations can't see or use it.
+ Only organization Owners and Admins can choose a template in the **Automated Offers** form.
+ When an automated offer uses a template, your storefront shows the template's pricing to that buyer group, even if you hide prices. Pricing includes dimensions, unit prices, currency, term, and payment schedule. For the default group, this includes visitors who are not signed in.
+ Keys that you create on the organization's **API keys** tab can't see or change templates, whatever permissions they have. When you set up a connector, it makes an organization key, shown as **API key** on the connector's **Generate keys** step. That key can see, create, change, and delete your templates, so keep it private. No key can reach another organization's templates.
+ A CPPO template stores the selling authorization and your markup, not the authorization's terms. Those are read again each time you use it.
+ AWS Marketplace Storefront publishes a custom EULA at a hard-to-guess web address so that AWS Marketplace can fetch it. Anyone with that address can open it, so upload only files that you're willing to share with a buyer.
+ For automated offers from a direct template, AWS Marketplace Storefront publishes a summary of the order the same way. The summary has the order number, date, products, and quantities, but no contact details. It's added to your custom EULA if there is one.
+ Replacing the EULA or deleting the template doesn't remove copies that are already published. A clone uses the same EULA file as the original.

## Notes
<a name="private-offer-templates-notes"></a>
+ **Changing or deleting a template never changes offers already made from it.**
+ **Older templates** show `-` under **Created By** and might have no **Offer expiry days**. Before you use one or attach it to an automated offer, choose **Edit**, set **Offer expiry days**, and choose **Update Template**.
+ **Remove an account's templates from any automated offers before you remove the account.** Choose a template from another account, or delete the automated offer if the template is its only one. After that, the account's templates disappear, and you can't change or delete them. Their offers also stop at checkout without warning.

For more information about payment schedules, see [Custom payment schedules](custom-payment-schedules.md).

## Related topics
<a name="private-offer-templates-related"></a>
+ [Custom payment schedules](custom-payment-schedules.md)
+ [Offers and agreements](marketplace-offers-agreements.md)