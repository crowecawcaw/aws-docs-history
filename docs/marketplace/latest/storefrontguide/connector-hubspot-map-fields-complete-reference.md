

# Mapping HubSpot fields to ACE

Field mapping tells the connector **where each ACE field gets its value in HubSpot**. Nothing changes in HubSpot until you choose **Save and apply**, and you can come back any time to change the mapping or create more fields.

## Before you map: How AWS Marketplace Storefront works with HubSpot
<a name="connector-hubspot-before-map-aws-storefront-works"></a>

At the top of the **Field mapping** step, expand **How AWS Storefront works with HubSpot**. It has 2 parts.

**Fields AWS Storefront adds to every deal.** These are created in a HubSpot group called **ACE Properties** and kept up to date by the connector. Don't delete them.


| Field | Type | What it's for | 
| --- | --- | --- | 
| ACE Submission Status | Dropdown select | Tells you where the deal is in AWS Partner Customer Engagement (ACE). You choose Create draft or Submit; AWS Marketplace Storefront then shows Draft created, Submitted, Synced, or Error. | 
| ACE Error | Multi-line text | If ACE turns the deal down, this tells you why. It's empty when everything is fine. | 
| ACE Solutions | Multiple checkboxes | A list of your solutions in ACE. Pick the ones that go with the deal. The panel shows Your solutions in ACE with each solution's name and ID. | 
| ACE Last Update | Date and time | The last time the opportunity changed in ACE. | 
| ACE Referral ID | Single-line text, read only | The deal's ID in ACE. AWS Marketplace Storefront adds it for you, and uses it to find and update the same opportunity. | 

**How to send a deal to ACE.** The panel summarizes the 4 steps covered in [Creating records and submitting an opportunity](connector-hubspot-create-records-submit-opportunity.md), [Keeping opportunities in sync](connector-hubspot-keep-opportunities-sync.md), and [Handling errors and lost deals](connector-hubspot-handle-errors-lost-deals.md):

1. **Create a draft (optional):** set **ACE Submission Status** to *Create draft* to save the deal in ACE without sending it for review. The status changes to *Draft created*, and **ACE Referral ID** is filled in.

1. **Submit to ACE:** set **ACE Submission Status** to *Submit*. The status changes to *Submitted*.

1. **Fix validation errors:** if ACE finds a problem, the status changes to *Error* and **ACE Error** explains why. Fix the deal, then choose *Submit* again (or *Create draft*, if it was the draft that failed).

1. **Stay in sync:** after ACE accepts the deal, the status changes to *Synced*. AWS Marketplace Storefront brings ACE's updates (review status, stage, and feedback) into the deal, and sends your later HubSpot edits to fields with **Auto-sync** on.

**Note**  
**No solutions in ACE?** If your account has no registered solution, map **Other solution description** (in the **Project** section) instead. It becomes required.

## Find the fields you need
<a name="connector-hubspot-find-fields-need"></a>

The toolbar at the top of the list has:
+ **Search ACE or HubSpot fields:** find a row by its ACE or HubSpot name.
+ **Filter** (for example, **All · 59** or **Needs attention · 12**): show every field, or only the ones you still need to fix.
+ **N need attention:** jump to the fields that block saving.
+ **Save draft** and **Save and apply** (see Finish the mapping).

A banner under the toolbar, for example *"2 conditionally required fields have no source. Map each one, or confirm that your deals don't need it."*, has a **Show them** link that lists those fields.

## Reading a row
<a name="connector-hubspot-reading-row"></a>

Each row shows the ACE field name, whether it's needed (**Required**, **Optional**, or a condition such as *Required when the country is United States*), its current source, and a status badge:


| Badge | Meaning | 
| --- | --- | 
| Missing | Required and not mapped yet. | 
| Fix | A source was chosen but isn't complete (for example, no HubSpot field picked). | 
| Confirm | Conditionally required. Map it, or confirm that your deals don't need it. | 
| Check | Mapped, but its values need review (for example, value mapping not applied). | 
| Mapped | Reads from an existing HubSpot field. | 
| Will be created | A new HubSpot field is created when you save. | 
| Fixed | Sends the same value on every opportunity. | 
| Acknowledged | Left unmapped on purpose, after you confirmed it. | 
| Not mapped | Optional and not sent. | 

Expand a row to see a short description of the field, when it's required, and the ACE field it maps to (for example, `ACE field: Customer.Account.CompanyName`). Then pick a **Source**:


| Source | What to do | 
| --- | --- | 
| Existing field | Read the value from a HubSpot field you already have. Choose the Object (for example, Deal or Company), then pick the property in HubSpot field (for example, Company name or Amount). | 
| New field | AWS Marketplace Storefront creates a HubSpot field for it when you save. Choose the Object. The Label and Internal name are prefilled (for example, ACE Country and ace\_country); you can change them, but the internal name can't change after you save. For ACE fields with fixed choices, the new field is a list with ACE's own values, listed under Options of the new field. HubSpot shows the label. Deals store the value, which AWS Marketplace Storefront sends to ACE as is. | 
| Fixed value | Send the same value on every opportunity. Pick or enter the value. | 
| Not mapped | Don't send this field to ACE. Offered for optional and conditionally required fields. | 

**Rules that involve this field** lists related fields (for example, Industry lists **Other industry** and **National security**). Choose **Open** to jump to one.

## Auto-sync
<a name="connector-hubspot-auto-sync"></a>

Some rows have an **Auto-sync** switch. It sends your HubSpot edits to ACE at these times:
+ **Deal fields** (for example, **Expected spend amount** and **Target close date**): After you submit the deal, AWS Marketplace Storefront sends your edits of these fields when ACE asks you for changes (Action Required) and after ACE approves the deal. ACE doesn't take edits while it reviews the deal, or once it's Closed Lost.
+ **Customer fields** (for example, **Country**): Your edits are sent only when ACE asks you for changes (Action Required). ACE locks the field once it approves the deal.

## Value mapping (Industry)
<a name="connector-hubspot-value-mapping-industry"></a>

When you map **Industry** to the existing HubSpot **Industry** field, a **Value mapping: HubSpot → ACE industry** panel opens. HubSpot has 148 industry values, and ACE accepts 28. So each HubSpot value needs an ACE value.

1. Choose **Apply N suggestions** (for example, *Apply 141 suggestions*). AWS Marketplace Storefront suggests an ACE industry for each value from the standard HubSpot list. Values with the same name in both (for example, *Automotive*) show **Same name** and need no mapping.

1. Review the list on **Edit values**. To override a suggestion, pick another ACE value in its list. The row then shows **Changed by you**. Choose **Reset** on a row, or **Reset all**, to undo.

1. To fill in the rest at the same time, use **Set all N values without a choice to**, pick an ACE value, and apply. Values without a choice send nothing, so ACE rejects those deals when they're submitted.

1. Choose **Review by ACE value** for a read-only view of which HubSpot values send each ACE value (for example, *Software and Internet* is sent for *Computer Software*, *Internet*, and others).

The filter shows your progress (for example, **All mapped**). If any HubSpot value maps to *Other*, the **Other industry** row becomes required.

## Leave a conditional field unmapped
<a name="connector-hubspot-leave-conditional-field-unmapped"></a>

A conditionally required field shows **Confirm** until you map it or confirm you don't need it. To leave it unmapped, choose **Not mapped** and check the confirmation. The row changes to **Acknowledged**. You can map it later.


| Field | Required when | Confirmation | 
| --- | --- | --- | 
| National security | Industry is Government | I don't submit deals for customers in the Government industry. | 
| State or region | Country is United States | I don't submit deals for customers in the United States. | 
| Postal code | Most countries | My customers are in countries where ACE doesn't need a postal code. | 
| Other industry | Any of your Industry values sends Other | Shows Not needed: Industry is never Other when none do. | 
| Other competitor names | Competitor is Other | Shows Not needed: Competitor is never Other when it isn't. | 
| Sales activities | You ask for co-selling | Shows Not needed: you never ask for co-selling when you don't. | 
| Website URL | Required unless the opportunity is national security | AWS uses it to match the customer in its own records. | 

## Fields by section
<a name="connector-hubspot-fields-section-by-section"></a>

The form lists 59 ACE fields in 10 sections. The following tables show an example mapping for each field. The example maps the required fields and some optional ones. Fields marked *not mapped in this example* are optional. Map them only if you need them.

**Customer › Account**


| ACE field | Needed | Source in this example | 
| --- | --- | --- | 
| Company name | Required | Existing field: Company · Company name | 
| Industry | Required | Existing field: Company · Industry, with value mapping | 
| Website URL | Required | Existing field: Company · Website URL | 
| Other industry | When Industry sends Other | Not mapped | 
| AWS account ID | Optional | Not mapped in this example | 
| DUNS number | Optional | Not mapped in this example | 

**Customer › Account › Address**


| ACE field | Needed | Source in this example | 
| --- | --- | --- | 
| Country | Required | New field on Company: ACE Country (ace\_country), a list with ACE's 249 country codes. HubSpot shows the country name (for example, United States) and stores the code (US). | 
| State or region | When country is United States | New field on Company: ACE State or region (ace\_state\_or\_region) | 
| Postal code | Most countries | Existing field: Company · Postal Code | 
| City | Optional | Not mapped in this example | 
| Street address | Optional | Not mapped in this example | 

**Project**


| ACE field | Needed | Source in this example | 
| --- | --- | --- | 
| Project title | Required | Existing field: Deal · Deal Name | 
| Customer business problem | Required | Existing field: Deal · Deal Description | 
| Use case | Required | New field on Deal (a list with ACE's 39 use cases) | 
| Delivery models | Required | New field on Deal | 
| Sales activities | When you ask for co-selling | Not mapped in this example | 
| Additional comments | Optional | Not mapped in this example | 
| APN programs | Optional | Not mapped in this example | 
| Competitor name | Optional | Not mapped in this example | 
| Other competitor names | When Competitor is Other | Not mapped in this example | 
| Other solution description | When your ACE account has no solutions | Not mapped in this example (the account has solutions) | 
| Related opportunity ID | Optional | Not mapped in this example | 

**Project › Expected Customer Spend**


| ACE field | Needed | Source in this example | 
| --- | --- | --- | 
| Expected spend amount | Required | Existing field: Deal · Amount, with Auto-sync available. Estimated monthly AWS spend. | 
| Expected spend currency | Set by AWS Marketplace Storefront | Fixed value: US Dollar (USD). ACE only supports USD for now. Enter amounts in US dollars. | 
| Expected spend frequency | Set by AWS Marketplace Storefront | Fixed value: Monthly | 
| Spend target company | Set by AWS Marketplace Storefront | Fixed value: AWS | 
| Spend estimation URL | Optional | Not mapped in this example | 

The three **Set by AWS Storefront** values are the only ones ACE supports today, and you can't change them.

**Lifecycle**


| ACE field | Needed | Source in this example | 
| --- | --- | --- | 
| Target close date | Required | Existing field: Deal · Close Date (closedate), Auto-sync on | 
| Closed lost reason | Sent only when the stage is Closed Lost | Not mapped in this example | 
| Stage | Recommended: keeps the stage in ACE up to date | Not mapped in this example | 
| Next steps | Optional | Not mapped in this example | 
| Next steps history time | Optional | Not mapped in this example | 
| Next steps history value | Optional | Not mapped in this example | 
| Review comments | Optional | Not mapped in this example | 
| Review status | Optional | Not mapped in this example | 
| Review status reason | Optional | Not mapped in this example | 

**Stage values mapping.** If you map **Stage** to the HubSpot deal stage, translate each HubSpot stage into its ACE stage. The mapping used in this example:


| HubSpot deal stage | ACE stage | 
| --- | --- | 
| Appointment Scheduled | Prospect | 
| Qualified To Buy | Qualified | 
| Presentation Scheduled | Technical Validation | 
| Decision Maker Bought-In | Business Validation | 
| Contract Sent | Committed | 
| Closed Won | Launched | 
| Closed Lost | Closed Lost | 

**General**


| ACE field | Needed | Source in this example | 
| --- | --- | --- | 
| National security | When Industry is Government | Not mapped, Acknowledged (see [Leave a conditional field unmapped](#connector-hubspot-leave-conditional-field-unmapped)) | 
| Primary needs from AWS | Optional: empty means you don't need help from AWS | Not mapped in this example | 
| Opportunity type | Optional: ACE uses Net New Business when it's empty | Not mapped in this example | 

**Customer › Contacts**

All optional: **Contact first name**, **Contact last name**, **Contact business title**, **Contact email**, **Contact phone**. To send the customer contact, map each to the matching property on the **Contact** object (from the contacts associated with the deal).

**Opportunity Team**

All optional: **Team member first name**, **Team member last name**, **Team member business title**, **Team member email**, **Team member phone**. The HubSpot deal **owner** is the partner account manager. AWS keeps its own registered opportunity owner.

**Marketing**

All optional: **Marketing use cases** (sent only when **AWS funding used** is *Yes*), **AWS funding used** (whether the opportunity comes from an activity paid for with AWS marketing funds, MDF), **Campaign name**, **Marketing channels**, **Marketing source**.

**Software Revenue**

**Software delivery model**, **Software effective date**, **Software expiration date**, **Software value amount**, and **Software value currency** (fixed: *US Dollar (USD)*). These are only for **ISV Accelerate** and **SaaS Revenue Recognition** partners. ACE requires them when the opportunity is launched, for partners enrolled in both programs. Most customers leave them unmapped.

## Finish the mapping
<a name="connector-hubspot-finish-mapping"></a>
+ **Save draft:** saves your progress without changing anything in HubSpot. The message *"Draft saved. Nothing changed in HubSpot. Come back any time to finish it."* appears, and the form shows *"You're working on a draft saved [date]. It isn't applied to HubSpot yet."* with a **Discard draft** option. Use it when you can't finish the mapping in one sitting.
+ **Save and apply:** saves the mapping and creates any new fields in HubSpot. If anything still needs attention, the footer shows, for example, *"1 field needs attention before saving"*. When everything is complete, the filter shows **All set**.

After you save and apply, **Configure** shows *Successful* and the **Activity Log** records **Field mapping saved**. In HubSpot (**Settings → Properties**, search *ACE*), the new properties appear in the **ACE Properties** group. For example, **ACE Solutions** options read *solution name - solution ID*, and **ACE Country** options show country names.

To reopen the connector later, go to the **Connectors** tab and choose **⋮ → Edit** on the **HubSpot Native** row. All 4 steps show green, and Edit opens on **Configure**.