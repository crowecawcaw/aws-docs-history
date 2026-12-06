

# Custom payment schedules

When you resell the product of an independent software vendor (ISV) as a Channel Partner, the ISV's selling authorization can come with its own installment schedule. This is a fixed number of payments on fixed dates. Some messages call the selling authorization a *Resale Authorization*. Normally you can only add one markup percentage on top of that schedule. With a custom payment schedule, you set the amount that the buyer pays for each installment. This page covers creating such an offer, saving the schedule in a template, and what happens after you create it.

## Finding the page
<a name="custom-payment-schedules-finding-page"></a>

1. Go to **Offers** and open the **Offers** tab.

1. Choose **Create**, then **Offer**.

1. Pick a selling authorization that has its own installment schedule, then choose **Next**.

1. On the offer details step, find **Price adjustment method**.

**Price adjustment method** has 2 options: **Apply markup percentage** (the default, one markup on every installment) and **Customize payment schedule**. An offer uses one or the other.

**Price adjustment method** appears only when the selling authorization has its own installment schedule. Selling authorizations with flexible payments use **Add Payment** and **Remove Payment** instead. This page does not cover them.

## Required roles
<a name="custom-payment-schedules-required-roles"></a>


| Your role | What you can do | 
| --- | --- | 
| Offer Management on the account | Create offers and templates with a custom payment schedule | 
| Account Admin on the account | Create offers and templates with a custom payment schedule | 
| Owner or Admin on the organization | Create offers and templates with a custom payment schedule | 
| Reporting Management on the account | See the agreement, including its installment amounts, after a buyer accepts the offer. Cannot create these offers | 
| Organization Viewer, or Listing Management only | Cannot create these offers | 

If you don't see **Price adjustment method** on the offer details step for a selling authorization with its own installment schedule, it isn't turned on for your organization.

## To create an offer with a custom payment schedule
<a name="custom-payment-schedules-create-offer-custom-payment-schedule"></a>

1. Go to **Offers**, open the **Offers** tab, choose **Create**, then **Offer**.

1. Choose the ISV, product and selling authorization using **Select ISV**, **Select Product** and **Select Selling Authorization**.

1. Pick the **Selling Authorization Type**, and accept the reseller contract if asked.

1. Add your buyer accounts and choose **Next**.

1. Enter the **Offer Name**. If **Buyer targeted offer type** is shown, leave it on **New offer**. The offer starts when the buyer accepts, so **New offer starting at future date** has no effect.

1. If **Contract duration** or **Offer currency** is shown, leave it as it is. This method does not use either one.

Then set the payment schedule and submit the offer:

1. Under **Price adjustment method**, choose **Customize payment schedule**. The markup fields disappear and the **Payment schedule** card opens for editing.

1. In **Payment from Buyer**, enter the buyer's amount for each installment, then move out of the field. The console checks the whole schedule each time.

1. Wait for **Validating schedule…** to clear, then fix any red message under the table.

1. In the **Offer expiration** card, set the **Offer expiry date**. Pick a date before the second invoice date (see [Limits](#custom-payment-schedules-limits)). Then choose **Review Offer**.

1. On **Review Offer**, check that the **Price adjustment method** card shows **Custom Payment Schedule**, then choose **Create Offer**.

When the schedule is valid, **Effective markup** shows your overall markup across all installments. It is hidden when it rounds to 0%.

To change your amounts from **Review Offer**, choose **Prev**. The console keeps your amounts and method. **Cancel** discards the offer.

The offer uses only your installment amounts, buyers, offer name, and offer expiry date from the form. Everything else comes from the selling authorization. The offer doesn't use any contract duration, currency, markup percentage, or extra legal documents shown on the page. It also doesn't use the usage duration for Amazon Machine Image (AMI) products.

### Switching price adjustment methods
<a name="custom-payment-schedules-happens-switch-methods"></a>


| You switch | What happens | 
| --- | --- | 
| To Customize payment schedule | Each row starts at the marked-up amount, which can have more than 2 decimals. Retype every amount: select the whole value and type over it. If an amount shows many decimals, deleting digits one at a time might not work | 
| Back to Apply markup percentage | Your typed amounts are discarded, but the table might still show them, or show amounts that don't match the offer. The offer applies your markup to the selling authorization's own amounts. To see the correct amounts, choose Cancel and start again | 

### Payment schedule card
<a name="custom-payment-schedules-payment-schedule-card-show"></a>

Each amount heading ends with the currency code, for example **Payment to ISV (USD)**. Rows are not numbered, so "Installment n" in a message means the n-th row from the top. There are no **Add Payment** or **Remove Payment** buttons in this mode.


| Column or total | What it shows | 
| --- | --- | 
| Payment to ISV | The ISV's amount for each installment. After you edit an amount, this column re-spreads the ISV's total in proportion to your amounts, so it no longer shows your minimum. Your minimum for each installment is still the ISV's original amount | 
| Payment from Buyer | The amount you type for each installment | 
| Invoice date | The date of each installment, from the selling authorization, in UTC. It cannot be changed | 
| Total due to ISV | What the ISV receives in total | 
| Total due from buyer | What the buyer pays in total | 
| Total due to CP | Your share as the Channel Partner (CP) | 

### When Review Offer does nothing
<a name="custom-payment-schedules-review-offer-nothing"></a>

**Review Offer** and **Save Template** do nothing while the schedule is being checked or has a problem. The button still looks available, but choosing it has no effect.

1. Wait for **Validating schedule…** to clear.

1. If a red message is shown under the table, fix the installment it names. For more information about these messages, see [Messages you might see](#custom-payment-schedules-messages-may-see).

1. For **Review Offer** only. If there is no message, switch to **Apply markup percentage**. If **Markup percentage (%)** is empty, enter 0. Then switch back to **Customize payment schedule**, and enter your amounts again.

1. If the button still does nothing, choose **Cancel** and start the offer again.

## To save a custom schedule in a template
<a name="custom-payment-schedules-save-custom-schedule-template"></a>

You can do this only if your organization can create templates for reseller offers. If it cannot, **Select ISV** on a new template offers only "Myself", and the **Use** and **Edit** items of a reseller template's row menu are greyed out.

1. Go to **Offers**, open the **Offer Templates** tab, choose **Create**, then **Offer Template**.

1. Enter the **Template Name** and choose **Single Product** as the **Private Offer Template Type**.

1. Choose the ISV, product and selling authorization, pick the **Selling Authorization Type**, accept the reseller contract if asked, then choose **Next**.

1. Under **Price adjustment method**, choose **Customize payment schedule**, then type each amount in **Payment from Buyer**.

1. In the **Offer expiration** card, choose the **Offer expiry days**.

1. Choose **Save Template**. You see "Offer template added successfully" (or "Offer template updated successfully" when you edit one) and return to the **Offer Templates** tab.

To use it, open the template's row menu on the **Offer Templates** tab and choose **Use**, then continue as for a new offer. To change the amounts, choose **Edit** instead.

The template keeps your method and amounts, but not the dates. When you use it, the dates come from the selling authorization at that time. If your amounts no longer fit, the console switches to **Apply markup percentage** and shows a warning. Enter your amounts again.

For more information about templates, see [Private offer templates](private-offer-templates.md).

## Limits
<a name="custom-payment-schedules-limits"></a>

The console checks your amounts as you edit, and again when you choose **Create Offer**, so an offer can still be refused at that point.


| Rule | What it means for you | 
| --- | --- | 
| Each installment must be at least the selling authorization's amount | You can raise any installment, but never set one lower than the amount the ISV set for it | 
| Amounts are 0 or more, with at most 2 decimals. There is no upper limit | You can't enter a minus sign or a third decimal, but pre-filled amounts can have more than 2 decimals. Retype them | 
| Every installment needs an amount | An empty field is flagged | 
| The installments and dates match the selling authorization | Same number of payments, same dates. You cannot change them | 
| One currency only | The selling authorization's currency is used. Supported currencies are USD, EUR, GBP, AUD and JPY | 
| At most one installment on or before the offer expiry date | Checked only when you choose Create Offer, not in the form | 
| The earliest offer expiry date is tomorrow | If 2 or more installments are dated tomorrow or earlier, you cannot use this method with that selling authorization. You need an updated selling authorization from the ISV | 

## After you create the offer
<a name="custom-payment-schedules-happens-after-create-offer"></a>

1. You see "Offer was created successfully" and return to your offers list. This means the offer was sent, not that it is live. If the console cannot send it, you stay on the review page with a message.

1. The console checks the schedule again. It sets the contract length from the selling authorization, long enough for the installments where the selling authorization allows it. You can't change it.

1. The offer is sent to AWS Marketplace from your own AWS account. Your offers list shows it as **UPDATING**.

1. AWS Marketplace makes the final check. The offer becomes **Active**, or shows **Offer Failed** if AWS Marketplace refused it.

The buyer sees your amounts and the selling authorization's dates in AWS Marketplace. Nothing is binding until the buyer accepts there, and invoicing and payment happen in AWS Marketplace.

## Notifications when the offer goes live or fails
<a name="custom-payment-schedules-will-told-offer-goes-live"></a>

Yes. People who can manage offers on the account get a notification in the notifications bell on the console header, under **Alerts**. There is no email.


| Outcome | What the notification says | 
| --- | --- | 
| Accepted | Offer offer ID ("offer name") is now active on AWS Marketplace | 
| Refused | Offer "offer name" failed to publish on AWS Marketplace | 

A refused offer has no offer ID. Find it by its name, shown as **Offer Failed** in your offers list.

## Messages you might see
<a name="custom-payment-schedules-messages-may-see"></a>

Some messages show amounts with a dollar sign, whatever the currency.

### While you edit the schedule
<a name="custom-payment-schedules-while-edit-schedule"></a>

These can also appear again when you choose **Create Offer**.


| What you see | What it means | What to do | 
| --- | --- | --- | 
| Installment n: Amount $x is below minimum $y from Resale Authorization | The n-th row from the top is lower than the ISV's amount | Raise that installment to at least y | 
| Required field | An amount is empty | Enter an amount | 
| Unable to validate payment schedule. Please try again. | The check could not run. A common cause is a pre-filled amount with more than 2 decimals. It also appears when the selling authorization's schedule cannot be read or uses an unsupported currency | Retype the amounts. If it keeps happening, use Apply markup percentage | 
| Resale Authorization does not contain payment schedule | The selling authorization has no installment schedule, or its schedule has no currency | Use Apply markup percentage | 
| Custom schedule must have same number of installments as Resale Authorization | The schedule no longer matches the selling authorization | Start the offer again so the current schedule loads | 
| Installment n: Payment date cannot be modified | The selling authorization's installment dates changed after you opened the form | Choose Cancel and start the offer again so the current dates load | 

### When you choose Create Offer
<a name="custom-payment-schedules-choose-create-offer"></a>


| What you see | What it means | What to do | 
| --- | --- | --- | 
| Validation failed. | An amount has more than 2 decimals, the selling authorization uses an unsupported currency, or another value was rejected | Choose Prev and retype the amounts. If the currency is the cause, use Apply markup percentage | 
| Only 1 payment installment is allowed on or before the Availability End Date. Adjust your payment schedule or the offer expiry date. | Two or more installments fall on or before your offer expiry date (the "Availability End Date") | Choose Prev and pick an earlier offer expiry date | 
| The Resale Authorization's payment schedule could not be read. | The selling authorization's schedule could not be read | Try again later, or use Apply markup percentage | 
| The selling authorization for this offer isn't active and usable. It may be expired, restricted, or outside its availability window. Verify the authorization in AWS Marketplace and try again. | AWS Marketplace refused the selling authorization | Check the authorization in AWS Marketplace | 
| Resale Authorization not found | The selling authorization is not available yet, or belongs to a different account | Check you picked the right account. If the selling authorization is new, try again later | 
| You don't have access to this account | You do not have a role that can manage offers on the account, or the account is not in your organization | Check you picked the right account. You need one of the roles in [Required roles](#custom-payment-schedules-required-roles). | 
| Custom payment schedules feature is not enabled | Custom payment schedules can't be used for this offer | Use Apply markup percentage | 
| This feature is not available on your current plan. Please upgrade. | This feature isn't turned on for your organization. | No action on the console turns it on. | 
| Offer could not be created | The console lost contact with the server before it got an answer | Check your offers list first. If the offer is not there (UPDATING, Active or Offer Failed), choose Create Offer again | 
| An internal error occurred. | Something unexpected went wrong, including some refusals from AWS Marketplace | Try again | 

### When an offer shows Offer Failed
<a name="custom-payment-schedules-offer-shows-offer-failed"></a>

Hover over **Offer Failed** in your offers list to see why. If there is more than one reason, they are shown one after another.


| What you see | What it means | What to do | 
| --- | --- | --- | 
| The offer's contract duration doesn't match the resale authorization. Use the duration the resale authorization specifies and create the offer again. | The contract length, which comes from the selling authorization, did not fit it | Create the offer with Apply markup percentage, or check the selling authorization's terms with the ISV | 
| The offer's contract duration is too short. Choose a longer duration that covers the payment schedule and create the offer again. | The contract length, which comes from the selling authorization, does not cover all the installments | Create the offer with Apply markup percentage, or check the selling authorization's terms with the ISV | 
| The offer's contract duration and end date can't be used together. Set only one of them and create the offer again. | AWS Marketplace refused the contract length, which comes from the selling authorization | Create the offer with Apply markup percentage, or check the selling authorization's terms with the ISV | 
| The offer's legal documents (EULA) are not valid. Review the EULA and create the offer again. | The selling authorization's legal terms were refused. You cannot fix them in the form | Check the selling authorization's terms with the ISV | 
| The resale authorization is not active or can't be used for this offer. Choose an active resale authorization and create the offer again. | AWS Marketplace didn't accept the selling authorization | Check the authorization in AWS Marketplace | 
| The payment schedule has too many payments before the offer's availability end date. Move the payments later and create the offer again. | Two or more installments fall on or before the offer expiry date. You cannot move the dates | Create a new offer with an earlier offer expiry date | 
| AWS Marketplace rejected this offer. Review the offer terms and create it again. | AWS Marketplace refused the offer for another reason, or gave a reason the console does not recognize | Check your amounts and offer expiry date, then create a new offer | 

### When you use a template
<a name="custom-payment-schedules-use-template"></a>


| What you see | What it means | What to do | 
| --- | --- | --- | 
| The payment schedule saved on this template no longer matches the selling authorization's installments or pricing. The authorization's base schedule was applied instead. | Shown after you choose Next on an offer started from the template, or when editing the template. The template's amounts no longer fit the selling authorization, or your organization can no longer use custom payment schedules. The offer then uses Apply markup percentage | Enter the amounts again, and save the template if you want to keep them | 
| The selected selling authorization is no longer available. Select another selling authorization to continue. | The template's selling authorization has expired or is no longer available | Pick another selling authorization | 
| Still loading the selling authorization for this template, try again in a moment. | The console is still loading the template's selling authorization | Wait a moment and choose Next again | 
| Offer templates are not supported for CPPO (reseller) offers yet. Select "Myself" as the ISV to create a template. | Rarely, when you choose Next on a new template: your organization cannot create templates for reseller offers, but another ISV was still selected | Create the offer without a template | 
| CPPO offer templates are not enabled for your organization yet. | Shown on the greyed-out Use and Edit items of a reseller template's row menu | Create the offer without a template | 
| Offer template could not be saved | The template was not saved | Check your amounts and try Save Template again | 

## How your offer is protected
<a name="custom-payment-schedules-offer-protected"></a>
+ To see the selling authorization's installment schedule in the offer form or create these offers, you must be able to manage offers on the account.
+ API keys issued to your organization can also create these offers. Treat them like a password: share them only with systems you trust, and keep them secret.
+ Only selling authorizations issued or shared to that account can be used. The console refuses any other one.
+ The console checks your amounts against the selling authorization, and AWS Marketplace makes the final check before the offer goes live.
+ The offer is sent from your own AWS account, and AWS Marketplace keeps the record of it. The console keeps the details you entered so it can show the offer and its status in your offers list.

## Notes
<a name="custom-payment-schedules-notes"></a>
+ **You can't change the schedule after you create the offer.** To use different amounts, create a new offer. You can still use the usual offer actions, such as changing the offer expiry date or canceling the offer.
+ **Only one installment schedule is used.** If the selling authorization lists more than one, the console uses the one shown in the **Payment schedule** card and ignores the others.
+ **Invoice dates are shown in UTC**, as the selling authorization sets them. The offer expiry date on the Review page is shown in your organization's time zone.
+ **Replacement offers.** If you start from an existing agreement to replace it, use **Apply markup percentage**. With **Customize payment schedule**, the console creates a new standalone offer, not a replacement for that agreement.

## Related topics
<a name="custom-payment-schedules-related"></a>
+ [Private offer templates](private-offer-templates.md)
+ [Co-selling and partners](marketplace-coselling-partners.md)