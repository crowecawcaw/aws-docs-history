

# Creating records and submitting an opportunity

To send a deal to AWS Partner Customer Engagement (ACE), create the customer company, its contacts, and the deal in HubSpot, and then submit the opportunity.

## Step 1: Create the customer company
<a name="connector-hubspot-1-create-customer-company"></a>

1. In HubSpot, create the **Company**: enter the **Company domain name**, **Company name**, **City**, and **Postal code**, then choose **Create**.

1. On the new company record, use the property search box to find each of the following properties and set its value:
   + **ACE Country** (for example, *United States*)
   + **ACE State or region** (for example, *Washington*)
   + **Street Address**
   + **Industry** (the HubSpot industry; the connector sends its mapped ACE value, for example *Computer Software* sends *Software and Internet*)
   + **Website URL**

The company name appears on the AWS opportunity.

## Step 2: Create the contacts
<a name="connector-hubspot-2-create-contact-s"></a>

Create each **Contact**, entering email, first name, last name, job title, and phone number. These supply the AWS customer contact.

## Step 3: Create the deal
<a name="connector-hubspot-3-create-deal"></a>

1. Create the **Deal**. In the form, set:
   + **Deal name** (becomes the project title), **Pipeline**, and **Deal stage** (for example, *Appointment Scheduled*, which maps to *Prospect*)
   + **Amount** (for example, USD $2,500) and **Close date**
   + **Deal owner** (supplies the partner account manager)
   + Under **Associate Deal with**, select the customer **Contact(s)** and **Company**

   Then choose **Create**.

1. On the new deal record, use the property search box to find each of the following properties and set its value:
   + **ACE Delivery Models** (for example, *SaaS*)
   + **ACE Opportunity Type** (for example, *Net New Business*)
   + **ACE Primary Needs** (for example, *Technical Consultation*)
   + **ACE Sales Activities** (for example, *proof of concept or demonstration*)
   + **ACE Use Case** (for example, *Analytics*)
   + **Deal Description** (the customer business problem)
   + **Next step** (the initial next step)

## Step 4: Submit the opportunity
<a name="connector-hubspot-4-submit"></a>

On the deal's **About this deal** card:

1. In **ACE Solutions**, select your registered solution (for example, *Test Solution 1 - S-0059690*).

1. (Optional) To check the opportunity in ACE before sending it for review, set **ACE Submission Status = Create draft**. AWS Marketplace Storefront saves it in ACE as a draft, fills in **ACE Referral ID**, and changes the status to *Draft created*.

1. When the deal is ready, set **ACE Submission Status = Submit**.

AWS Marketplace Storefront sends the deal to ACE for review. The opportunity ID is written back onto the same deal: **ACE Referral ID** shows the ID, and **ACE Submission Status** changes to *Submitted*.

## Step 5: Verify the submission
<a name="connector-hubspot-5-verify"></a>

In Storefront, open **Co-Selling** in the left navigation and search for the opportunity ID. The row shows Source *HubSpot*, Status *Submitted*, Stage *Prospect*, and the amount.

Select the row to open **Details**. It shows the Status, Stage, Project Title, Opportunity ID, Customer Company Name, the customer contact's name and email, and **Associated Solution IDs**, all drawn from HubSpot.

**Note**  
If the deal has 2 contacts, the AWS opportunity contains one customer contact.

To see the write-back, open the connector's **Activity Log** and choose **\+** on the **ACE status updated** entry. Its response data shows the ACE status, referral ID, last update, and error.