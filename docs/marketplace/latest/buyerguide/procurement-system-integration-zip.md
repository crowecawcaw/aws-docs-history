

# Configuring AWS Marketplace to integrate with Zip

The topics in this section explain how to integrate AWS Marketplace with a Zip procurement system.

## Step 1. Check the prerequisites
<a name="procurement-system-zip-step1"></a>

Configuration starts in AWS Marketplace, where you create the connection, and finishes in Zip, where you set up AWS Marketplace as a punchout vendor. You use information from the AWS Marketplace connection to configure Zip, so you need access to both systems.

For the permissions and the other prerequisites, see [Prerequisites for procurement system integration](procurement-system-prerequisites.md).

In addition, Zip needs the following in place:
+ The punchouts feature turned on for your Zip organization. Zip doesn't turn it on by default, so ask your Zip point of contact to enable it.
+ A Zip user who can configure **Company settings**, including **Apps and integrations**, and who has the relevant Zip permissions to create or configure purchase request workflows.

## Step 2. Create the connection in AWS Marketplace
<a name="procurement-system-zip-step2"></a>

The connection holds the credentials that identify your Zip system and AWS Marketplace to each other.

### Credentials you choose
<a name="procurement-system-zip-credentials"></a>

The following credentials identify the two systems to each other. You enter all three in AWS Marketplace here. You enter the buyer ID and the shared secret again in Zip in step 3, and they have to match on both sides.

Buyer ID  
Your buyer identity, which you choose. It identifies your organization as the buyer in the commerce extensible markup language (cXML) exchange. In Zip it is the **Customer from identity**.

Supplier ID  
The supplier identity of the AWS Billing entity that the connection is for. Each AWS Billing entity has one supplier ID, and you select it from the dropdown list when you create the connection in AWS Marketplace. You don't enter it in Zip, because Zip identifies AWS by the billing entity itself. For information about the supplier IDs, see [Supplier IDs for each AWS Billing entity](#procurement-system-zip-supplier-ids).

Shared secret  
Your shared secret, which you choose. It authenticates the cXML messages between Zip and AWS Marketplace. In Zip it is the **Shared secret**.  
You own this credential. Rotate it on the schedule your organization applies to other shared secrets, changing it in AWS Marketplace and in Zip together so that the two stay in step.

The buyer ID isn't only a label. It's checked alongside the shared secret to authorize the exchange, so treat it as part of what protects the integration. We recommend generating it as a universally unique identifier (UUID) rather than choosing a name that someone could guess.

The shared secret is a credential, so generate it rather than choose it. We recommend a value of at least 32 characters from a cryptographically secure random generator, and a value used for this integration alone rather than one reused from another system.

Enter the buyer ID and the shared secret identically on both sides. They're compared exactly. A difference in capitalization or a trailing space stops AWS Marketplace and Zip from recognizing each other. As a result, purchase orders are rejected.

### Supplier IDs for each AWS Billing entity
<a name="procurement-system-zip-supplier-ids"></a>

Each connection to Zip uses one supplier ID, and each supplier ID belongs to one AWS Billing entity. Choose the supplier ID of the billing entity whose purchases the connection is for.


| Supplier ID | AWS Billing entity | 
| --- | --- | 
| AWSINC | Amazon Web Services, Inc. | 
| AWSEMEA | Amazon Web Services EMEA SARL | 
| AWSAUSTRALIA | Amazon Web Services Australia Pty Ltd | 
| AWSKOREA | Amazon Web Services Korea LLC | 
| AWSJAPAN | Amazon Web Services Japan G.K. | 
| AWSINDIA | Amazon Web Services India Private Limited | 

**Note**  
This list can change as AWS Marketplace adds support for more AWS Billing entities. For the current supplier IDs, see the **Supplier ID** list when you create a Zip connection in AWS Marketplace.

If you purchase through more than one AWS Billing entity, create one connection for each, each with its own supplier ID. For more information, see [Create one connection per seller of record](procurement-system-best-practices.md#procurement-system-best-practices-connections).

### Creating the connection
<a name="procurement-system-zip-connection"></a>

**To create the connection in AWS Marketplace**

1. Open [Approvers and routing](https://console.aws.amazon.com/marketplace/buying-policies/approvers-and-routing?tab=external-system) in the AWS Marketplace console. It's under **Buying policies** in the left navigation pane. On the **External system** tab, choose **Connect**.

1. For **Procurement system**, choose **Zip**.

1. Complete the following fields in the form:
   + **Buyer ID** – Your buyer identity.
   + **Shared secret** – Your shared secret.
   + **Supplier ID** – Select the AWS Billing entity that the connection is for. The list shows each entity's supplier ID.
   + **Sellers of Record** – Select the AWS Billing entity that matches the supplier ID you selected. If you don't select any, the connection accepts purchases from all AWS Billing entities. Select specific entities if you plan to use different supplier configurations for different AWS Billing entities.

1. To add a connection for another AWS Billing entity, choose **Add new Zip connection** and complete the same fields.

1. Choose **Connect system** to complete the integration on the AWS Marketplace side.

The connection now appears in your list of procurement connections. Saving it also generates the cXML address that Zip will send purchase orders to, the **Purchase order endpoint**, which looks like this:

```
https://example12345.procurement-portal-cxml.us-east-1.on.aws/purchase-order
```

Copy that address from the connection, because you enter it in Zip in step 3. The punchout setup request URL is the same for every connection, and step 3 gives it.

There is no approval request redirect address for Zip. Your buyers always begin their purchases in Zip.

**Note**  
Creating a connection doesn't send purchases to Zip. Write approval rules to decide which purchases go there. For more information about approval rules, see [Routing purchases to your procurement system](procurement-system-routing.md).

### Managing your connections
<a name="procurement-system-zip-managing-connections"></a>

You can add and manage additional connections for other billing entities from the same page. Each connection uses its own buyer ID and shared secret, its own supplier ID, and can be scoped to different AWS Billing entities.

If you previously onboarded to electronic invoice delivery to Zip, you already have a connection to Zip and might not need a new one. Edit the existing connection instead, and select **Enable AWS Marketplace PunchOut for this connection**, which makes that connection apply to AWS Marketplace as well.

**To manage your Zip connections**

1. On the [External system](https://console.aws.amazon.com/marketplace/buying-policies/approvers-and-routing?region=us-east-1&tab=external-system) tab of the **Approvers and routing** page, review your existing connections in the **Zip portal connections** table. Each row lists the connection's **Buyer ID**, **Supplier ID**, **Seller of Record**, and **AWS Marketplace PunchOut status**.

1. To turn AWS Marketplace PunchOut on or off for a connection, select the connection. An edit section appears, where you enable or disable it.
**Note**  
Disabling a connection is reversible. The connection remains in your account, and you can enable it again later.

1. To edit more of a connection's configuration than this page carries, including electronic invoicing, use the [AWS Billing and Cost Management console](https://console.aws.amazon.com/costmanagement/home#/e-invoicing-preference/procurement-portal-preference/).

## Step 3. Set up AWS Marketplace as a punchout vendor in Zip
<a name="procurement-system-zip-step3"></a>

Zip needs a punchout connection that reaches the AWS Marketplace catalog and sends approved purchase orders back to AWS Marketplace. You create it in Zip, using the buyer ID and shared secret from step 2 and the **Purchase order endpoint** the connection gave you.

**To set up AWS Marketplace in Zip**

1. Create a vendor record in Zip for each AWS Billing entity that you plan to purchase through.

1. In Zip, open **Company settings**, choose **Apps and integrations**, and then on the **Native integrations** tab, in the **Punchout** section, choose the AWS Marketplace tile that matches the connection's AWS Billing entity. For example, for a connection with supplier ID `AWSINC`, choose **AWS Inc**.

1. In the connection dialog, enter the settings in the following table.

1. Leave the **OC, ASN, and E-invoicing** section empty. AWS Marketplace doesn't send order confirmations or shipping notices. For e-invoicing, see [Step 4. Set up electronic invoice delivery (optional)](#procurement-system-zip-step4).

1. Choose **Connect**.

### Punchout settings
<a name="procurement-system-zip-punchout-settings"></a>


| Setting | Value | 
| --- | --- | 
| Punchout setup request URL | https://eprocurement.marketplace.us-east-1.amazonaws.com/v1/punchout/setup?start\_url= | 
| Purchase order request URL | The Purchase order endpoint you copied from the connection in step 2. | 
| Customer from identity | Your buyer identity, the Buyer ID on the connection. | 
| Shared secret | Your shared secret. | 
| Zip vendor for POs, invoices, and ERP sync | Vendor you created for the AWS Billing entity that the connection is for. Zip associates the punchout purchase orders and invoices with this vendor. | 
| Punchout purchase order transmission method | Choose cXML. | 

There is no supplier ID to enter in Zip. Zip identifies AWS by the billing entity of the tile you chose.

**Note**  
The punchout address ends with the `start_url` query parameter, which is part of the address and is the same for everyone. Its value is optional: leave it empty to send your buyers to the default AWS Marketplace landing page, or set it to the page you want them to land on when the punchout session starts. For more information about using it for single sign-on, see [Configuring single sign-on for procurement system integration](procurement-system-sso.md).

If you purchase through more than one AWS Billing entity, repeat this step for each connection, with that billing entity's tile and that connection's buyer ID, shared secret, and vendor.

### Adding the punchout to a purchase request workflow
<a name="procurement-system-zip-workflow"></a>

Your buyers reach AWS Marketplace from a Zip purchase request, so the punchout has to be available in the purchase request workflow they use. Zip recommends a dedicated purchase request workflow for punchouts. Creating or configuring a workflow needs the relevant Zip permissions.

**To add AWS Marketplace to a punchout purchase request workflow**

1. In Zip, open **Company settings**, and then choose **Workflows**.

1. Edit your punchout purchase request workflow. If you don't have one yet, create a workflow from Zip's punchout template.

1. On the **Forms** tab, open the **Requester form**, and then choose the **Which store would you like to purchase from?** question.

1. In the **Supplier** list, add the vendor you created for the AWS Billing entity of each AWS Marketplace tile you connected.

1. Save the workflow.

The approvals you configure in that workflow are the approvals the purchase goes through. For Zip's own instructions on purchase request workflows, see [Zip documentation](#procurement-system-zip-resources).

## Step 4. Set up electronic invoice delivery (optional)
<a name="procurement-system-zip-step4"></a>

The punchout carries purchases to Zip. Invoices travel the other way, and they're configured separately. You set up their delivery in the AWS Billing and Cost Management console, on the connection you created in step 2. For Zip, you enter the intake email address that Zip uses to receive your invoices.

For more information, see [Setting up electronic invoice delivery](procurement-system-invoicing.md).

If you set it up now, you can check invoice delivery when you test the integration in step 5.

## Step 5. Test the integration
<a name="procurement-system-zip-step5"></a>

Zip connects a new punchout vendor in testing mode. Test the whole path before your buyers use it: punch out from a Zip purchase request, return the cart to Zip, approve the request, and confirm that the purchase order reaches AWS Marketplace.

**Warning**  
AWS Marketplace has no separate test connection for Zip. A purchase order that Zip sends in testing mode is processed like any other, and can create an agreement and charges. To test without completing a purchase, follow the approach in [Testing without completing a purchase](procurement-system-testing.md#procurement-system-testing-no-agreement).

## Zip documentation
<a name="procurement-system-zip-resources"></a>

For Zip's own instructions on the Zip side of the setup, see [Punchouts Setup](https://docs.ziphq.com/hc/en-us/articles/23219259394971-Punchouts-Setup) on the Zip Help Center website.