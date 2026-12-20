

# What agents see in the sample account and case guide

The Salesforce template creates a sample account and case guide. It is a starting point, built from customer-managed views and the guide's flow modules, that you change to fit how your agents work; see [Customize the guide](real-time-data-integration-adapt.md). The guide reads and writes Salesforce as the integration user, so agents see only the records that user can see. In the sample, an agent meets the screens in this order:

1. The guide finds the customer's account from the contact, or offers searches.

1. The account view shows the customer, the recent cases, and the contacts.

1. The agent edits the account and its contacts, updates or creates cases, and adds a contact, or adds a customer when a search finds none.

1. The case view shows one case with its comments, emails, and files. Any case the guide or the agent finds opens there.

1. If you deploy with **Wrap-up flow and form** set to `Enabled`, the wrap-up asks for a disposition code and notes when the contact ends.

Each form marks the boxes it needs with \*, and isn't sent until they are filled in. For each screen's boxes and limits, the lines it shows, and when it calls Salesforce, see [Reference: the sample guide's screens](real-time-data-integration-agent-reference.md). For each message and what to check, see [Messages agents might see](real-time-data-integration-troubleshoot.md#real-time-data-integration-messages).

## Find the customer
<a name="real-time-data-integration-agent-find"></a>

The guide starts when the contact is offered to an agent. The Find the record module looks up the record from the contact attributes your inbound flow sets, `accountId`, `caseId`, `contactEmail`, or `customerPhone`; see [How the guide finds the record](real-time-data-integration-start.md#real-time-data-integration-find-record). A case opens the case view, one account opens the account view, and two to five accounts open **Which record is this?**

When nothing matches, the screen is titled **Customer not found** on a chat and **Unknown caller** on a call or any other channel, with the warning **No record matches this contact.** and empty **Customer information** and **Recent cases** cards. When the guide looked up an attribute your inbound flow set, such as an email address or a phone number, and found no account, the warning reads **No account matched. Check the value, or search by something else.** instead. When the lookup itself fails, it is titled **We couldn't look up this contact's record**. On these screens, the agent can:
+ Search with **Search accounts and cases**, by **Name, phone, email or case subject**, **Account number**, **Contact email**, or **Case number**
+ Choose **Search for the caller's number**, on a call whose number your inbound flow saved in `customerPhone`
+ Choose **Try again**, after a failed lookup
+ Add the customer with **New customer**, after a search finds nothing

![The Customer not found screen on the Guide tab, with the warning, the Search accounts and cases card, and empty cards.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-customer-not-found.png)


On a call, the screen is titled **Unknown caller** and shows the caller's number.

![The Unknown caller screen on the Guide tab, with the warning and the Search for the caller's number card.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-unknown-caller-search.png)


When the lookup fails, the warning reads **This contact's record could not be looked up. Search for the customer.** with **Try again**, and the **Search accounts and cases** card follows it.

![The lookup error screen on the Guide tab, with its warning, Try again, and the Search accounts and cases card.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-lookup-error.png)


When a search matches more than one record, **Which record is this?** lists the matches, with the number of matches. The agent can:
+ Choose an account row to open its account view
+ Choose a Salesforce Contact row to open that Contact's account, with that Contact as the caller
+ Choose a case row to open the case view
+ Choose **Search again** to return to the searches

![The Which record is this? screen, listing two Salesforce Contacts with the same name on different accounts.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-possible-matches.png)


After a search, a banner at the top of the account view names the account and how the guide found it. When the search matched more than one record, the banner has **Pick a different one**. The guide saves the chosen account on the contact, so a transferred contact opens the same account.

![The account view under the banner that says the account was picked from the search results.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-picked-account-banner.png)


Any case match opens the case view, which says how the case was found. **Back to the account** then opens the account view with that case in a card of its own.

## The account view
<a name="real-time-data-integration-agent-account"></a>

The account view shows these cards, in this order:
+ **Customer information**: the account's name, phone, billing city, account number, type, and created date. A **Contact:** row under the account name shows the name, email, and phone of the Salesforce Contact the guide found. When there is none, the row says why and what to do next.
+ **Search accounts and cases**, collapsed, for a contact about another customer or case.
+ The named case, when the contact arrived with a case or a search found one.
+ **Create case**, collapsed.
+ **Recent cases**: up to five cases, open cases first, then the newest closed ones. Expanding a row shows its Origin, Type, Reason, and dates under the case's title, with its status and **View case** on the right.
+ **Contacts**: the Salesforce Contact the guide found first, tagged **This contact**, with **Edit**. Then the account's five newest other contacts, each with **Select** and **Edit**. When the account has more contacts than the card shows, a line under the rows says so and offers **See all contacts**. **Add a contact** follows, collapsed, or open with the email filled in when no contact on the account has the email the guide looked up.

The guide finds the Salesforce Contact in these ways:
+ The contact arrives with `contactEmail`: the account's Salesforce Contact with that address, or the first by name if several have it. This applies to the account the contact arrived with, whether `accountId`, `caseId`, or `contactEmail` found it. It also applies to an account the agent picks from **Which record is this?**.
+ The contact's `customerPhone` found the account: the account's Salesforce Contact with that number, or the first by name if several have it. An account the agent picks from **Which record is this?** after a phone search shows the Contact by `contactEmail` only, so with no email the row shows **None selected.**
+ A **Contact email** search: the opened account's Salesforce Contact with the searched address, or the first by name if several have it.
+ A **Name, phone, email or case subject** search: the Salesforce Contact the search found, or the one the agent picks.
+ **New customer** and **Add a contact**: the Salesforce Contact the agent creates.
+ **Select** on a **Contacts** row or in **All contacts**: the Salesforce Contact the agent selects.

When several Salesforce Contacts on the account have the email, the row adds **Another contact on this account has this email.**, and when several have the number the account view searched, **Another contact on this account has this phone number.** When the guide has no Contact, the row says why:
+ **No contact on this account has** the email: the agent selects or adds a contact. **Add a contact** opens with the email filled in.
+ **Couldn't look up** the email: the address has no @, or holds a character the guide doesn't send to Salesforce. Examples are an apostrophe and a dollar sign. The agent selects or adds a contact. When the lookup itself failed, the text also offers **Refresh**, which looks the email up again. A lookup that took longer than 4 seconds can succeed on **Refresh**. An address that the gateway refuses, such as one with a space or a character outside ASCII, fails again the same way.
+ **None selected.**: the guide had no email to look up, or the contact it held is no longer on the account.
+ **Couldn't load the contact.**: Salesforce's read of the Contact failed. **Refresh** reads it again.

Each time the guide draws the account view, including after **Create case** and each **Save**, it reads that Salesforce Contact again on the account. **Create case** names the Salesforce Contact the guide holds as the new case's contact, or none when it holds none. The guide lets go of a Contact that is no longer on the account only when it reads the account, as on **Refresh**. So after **Create case** or a **Save**, the row can already show no contact while the next case still names that Contact. This lasts until the agent chooses **Refresh**. If the row shows the wrong Salesforce Contact, the agent chooses **Select** on the right one.

The agent can:
+ Choose **Refresh** on **Customer information**, which reads the account from Salesforce again, for example after agent assist updates it
+ Choose **Edit** on **Customer information** or on a **Contacts** row; see [Edit the account and its contacts](#real-time-data-integration-agent-edit)
+ Choose **View case** on any case
+ Choose **See all cases**, which lists the account's cases ten at a time, with **Previous**, **Next**, and **Back to the account**
+ Choose **See all contacts**, which lists the account's 2,010 newest contacts, newest first, in pages of up to ten. Each contact but the Salesforce Contact the guide found has **Select**. The pages have **Previous**, **Next**, and **Back to the account**.
+ Open **Create case** or **Add a contact**, or search again

The guide also reads the account again when the agent returns from a case or from **All cases**, and when the view is left for 10 minutes with no action.

![The account view on the Guide tab, with Customer information, Recent cases, and the top of the Contacts card.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-account-view-priority.png)


## Edit the account and its contacts
<a name="real-time-data-integration-agent-edit"></a>

**Edit** opens a screen of its own, which names the account or contact it edits and is filled in from the account view's last read:
+ **Edit customer**, from **Customer information**: **Account name** \*, **Account phone**, and **Billing city**.
+ **Edit contact**, from a **Contacts** row: **First name**, **Last name** \*, **Email**, and **Phone**. Only the contacts the card lists can be edited: the Salesforce Contact the guide found and up to five others.

The agent can:
+ Choose **Save**, which writes every box to Salesforce as the integration user, so a box left empty clears that detail
+ Choose **Cancel**, which shows the account view again

Before it writes, the guide compares the record's last modified date with the one it last read. If someone changed the record meanwhile, the guide saves nothing, and the agent opens **Edit** again to see the latest details. If Salesforce refuses the save, the form shows again with Salesforce's message and the values the agent typed.

The guide writes only the account on the contact and that account's contacts. Your Salesforce administrator decides which fields the integration user may edit. Salesforce records these changes as the integration user; to keep track of which agent made a change, see [Record the agent in your system](real-time-data-integration-automation.md#real-time-data-integration-run-automation-agent).

## Update and create cases
<a name="real-time-data-integration-agent-cases"></a>

Agents work on cases with two forms. Each writes to Salesforce as the integration user when the agent chooses **Save** or **Create case**.
+ **Update case**, in the case view: the status, **Priority**, **Subject**, **What the customer asked for**, and a **Comment** box that adds a case comment. The status list holds your org's first 10 case statuses, closed ones included, so an agent can close a case. Salesforce settings decide whether the integration user may close a case. After **Save**, a line under the case says what Salesforce saved. The guide reads the case right after the write, and the line comes from that read.
+ **Create case**, in the account view: **Subject** \*, **What the customer asked for**, **Priority**, the name, email, phone, and company the customer gave, which the guide saves on the case, and a comment. The new case is on the account, with the caller's Salesforce Contact when the guide has one, and the account view shows it first.

In both forms, a box the agent leaves empty changes nothing on the case.

![The Create case card open on the account view and filled in for a replacement rain fly at High priority.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-create-case-in-guide.png)


## Add a customer or a contact
<a name="real-time-data-integration-agent-new-customer"></a>

After a search finds nothing, the not-found screen offers a collapsed **New customer** card. It asks for the account name \*, the contact's first name \* and last name \*, an email address, a phone number or both, and optionally a first case's subject and description.

Before it creates anything, it looks for an existing customer with the same email address or phone number. If it finds one, it creates nothing and opens the matching account, with **A matching customer already exists, and nothing was created. This is the matching account.** Otherwise, it creates the account and the contact together, so that either both are saved or neither is. If the agent entered a subject, it then creates the first case. It opens the new account.

![The Customer not found screen after a search that matched nothing, with the New customer card open and filled in.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-new-customer-form.png)


**Add a contact**, at the foot of the **Contacts** card, creates a contact on the account with a first name \*, a last name \*, and optionally an email address and a phone number. The guide then reads the account again, and the next case the agent creates during this contact gets the new contact.

![The lower part of the account view, with Recent cases and the Contacts card, which lists three contacts.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-contacts-card.png)


## The case view
<a name="real-time-data-integration-agent-case-view"></a>

**View case**, or any case match, opens the case view. It shows:
+ The case's number, subject, status, priority, owner, and created date
+ **Customer information**, with the case's contact
+ **Update case**, collapsed, for a case whose Status is New, Working, or Escalated
+ **Description** and **Case details**
+ **Comments** and **Emails**, collapsed, with the newest three
+ **Notes and attachments**, collapsed, with the newest five, and on each file row **Open**, which opens the file in a new tab

The agent can:
+ Update the case with **Update case**
+ Choose **Back to the account**
+ Choose **Refresh** when part of the case isn't shown or the case couldn't be loaded

A case in any other status shows **This case is closed, so it can't be updated here.** To offer **Update case** for other statuses, change the guide's status check.

![The case view of a Working case beside the chat and the Connect assistant, with every case card expanded.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-case-view.png)


When a case is too large to show whole, or the integration user can't read one of its related lists, the case view shows **Some of this case is not shown**, without the description and the related lists. The integration user needs read access to the case, its comments, emails, and files, and the **Access Activities** permission, which the permission set from Step 2 grants and its setup script checks.

![The case view of a Working case with the alert Some of this case is not shown, which has a Refresh button.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-case-view-trimmed.png)


While the case view is open, the guide puts that case on the customer's contact, so agent assist answers about it and a transferred contact opens it again; see [Reference: the sample guide's screens](real-time-data-integration-agent-reference.md).

## Agent assist next to the guide
<a name="real-time-data-integration-agent-assist-panel"></a>

On a contact that came through the stack's AI self-service flow, the Connect assistant panel answers the agent's questions from your knowledge base, and reads and writes Salesforce through the guide's flow modules. The agent can ask it to:
+ Summarize the account or the case open in the guide
+ List older cases
+ Find another customer
+ Create a case or a customer
+ Update the account or a contact

It asks the agent to confirm each create and update before it runs it. Update a record writes every field it gets, and an empty value clears a field. So before an update, its proposal lists every field with the value it will send: the current value for each field the agent didn't ask to change, and the new value for the one that changes. The agent checks the whole list before confirming. For its tools and the security profiles that allow them, see [Give agents agent assist in the agent workspace](real-time-data-integration-ai-assist.md). For the AI self-service flow, see [Use the Connect assistant with real-time data integration](real-time-data-integration-ai-agents.md).

What agents need to know when they use it:
+ After agent assist updates the account or a contact, the account view shows the earlier details until the agent chooses **Refresh** on **Customer information**. Its instructions tell it to say so after each update.
+ It answers about the case open in the guide. If an answer is about a case the agent no longer has open, the agent asks it to read the open case again.
+ A case it creates gets your org's default priority, if it has one. The agent sets another priority with **Update case** after opening the case in the guide, for example by searching its case number.

The following screenshot shows the Connect assistant panel asking the agent to confirm before it creates a customer.

![The Connect assistant panel, where the agent declines a proposed case and then has the assistant create a customer.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-agent-assist-answer.png)


## When the guide can't load the customer
<a name="real-time-data-integration-agent-errors"></a>

If the guide can't load the customer's details, or one of its steps or screens fails, it shows **The customer's details could not be loaded.**, with **Refresh**. While it shows:
+ The agent can't update cases or the account
+ The agent works from what the customer says, and doesn't treat the empty screen as a clear record, because warnings on the account aren't shown either

**Refresh** clears the open case and looks up the contact's record again. For each message and its usual cause, see [Messages agents might see](real-time-data-integration-troubleshoot.md#real-time-data-integration-messages).

## The wrap-up
<a name="real-time-data-integration-agent-wrap-up"></a>

If you deploy with **Wrap-up flow and form** set to `Enabled`, **After contact work** opens on the Guide tab when the contact ends. **Wrap up this contact** asks for a **Disposition code** \* (**Resolved**, **Follow-up needed**, **Escalated**, or **Information only**) and optional **Notes**. **Save** saves them on the customer's contact in Connect Customer. Nothing is sent to Salesforce.

![The After contact work screen on the Guide tab, with Disposition code set to Resolved, Notes filled in, and Save.](https://docs.aws.amazon.com/connect/latest/adminguide/images/ldi-wrap-up-form.png)
