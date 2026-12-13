

# Configuring custom domains and network access control

You can configure two network features for your Amazon Connect Decisions instance from the Amazon Connect Decisions console:
+ **Custom domains** – Make the web application available under a domain your organization controls, such as `decisions.example.com`.
+ **Network access control** – Restrict access to the web application by IP address or country.

Both settings are on your instance's **Dashboard** page in the Amazon Connect Decisions console. Each section has its own **Edit** button.

## How these features work
<a name="configuring-custom-domains-and-network-access-control-how-features-work"></a>

Amazon Connect Decisions serves the web application through Amazon CloudFront. Custom domains are added to the CloudFront configuration for your instance, and network access control is enforced through CloudFront and AWS WAF. Connect Decisions manages these resources for you. You don't need to create or configure anything in CloudFront or AWS WAF in your own account.

When you save a change in either section, Connect Decisions deploys it and shows the status in the console. When the section shows **In sync**, the change has been deployed.

## Custom domains
<a name="configuring-custom-domains-and-network-access-control-custom-domains"></a>

Every instance has a **primary domain** that Amazon Connect Decisions assigns when you create the instance. It is labeled **(primary)** in the **Custom domains** table. A custom domain is an additional domain that points to the primary domain through a DNS CNAME record. You can add more than one custom domain, and each one needs its own CNAME record.

![Custom domains section in the Amazon Connect Decisions console](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/images/configuring-custom-domains-and-network-access-control-custom-domains-overview.png)


When you register a custom domain, Connect Decisions requests a TLS certificate for it from AWS Certificate Manager (ACM). The primary domain uses a separate certificate and is not affected by custom domain changes.

### Prerequisites
<a name="configuring-custom-domains-and-network-access-control-prerequisites"></a>
+ You own the domain and can create DNS records for it. You can use any DNS provider, including Amazon Route 53, a third-party provider, or a self-hosted DNS server.
+ The domain is not already associated with another Amazon CloudFront distribution. CloudFront allows a domain to be associated with only one distribution, so Connect Decisions rejects a domain that is in use elsewhere.
+ If your domain has a CAA DNS record, it must allow the Amazon certificate authority to issue certificates for the domain. For more information, see [Certificate Authority Authorization (CAA) problems](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-caa.html) in the *AWS Certificate Manager User Guide*. Connect Decisions does not request wildcard certificates for custom domains.

### Step 1: Create a CNAME record
<a name="configuring-custom-domains-and-network-access-control-step-1-create-cname"></a>

Create the CNAME record with your DNS provider *before* you save the domain in the console.

1. Open the Amazon Connect Decisions console and go to your instance's **Dashboard**.

1. In the **Custom domains** section, choose **Edit**, and then choose **Add domain**.

1. Enter your custom domain name. The **Create CNAME records** box shows the exact record to create, in this format:

   ```
   decisions.example.com CNAME <your-primary-domain>
   ```  
![Create CNAME records box showing the record to create](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/images/configuring-custom-domains-and-network-access-control-create-cname-records.png)

1. In your DNS provider, create a CNAME record with these values:
   + **Record name** – Your custom domain, for example `decisions.example.com`.
   + **Record type** – CNAME.
   + **Value** – Your instance's primary domain.
   + **Routing policy** – Simple routing. Other routing policies, such as weighted, latency-based, or failover routing, are not supported, because a custom domain can point to only one instance.

1. Wait for the DNS record to propagate. This usually takes a few minutes.

A standard CNAME record supports both IPv4 and IPv6 clients. You don't need separate records for IPv6.

**Example: Create the record in Amazon Route 53**

If your domain is hosted in Route 53:

1. Open the Route 53 console, choose **Hosted zones**, and then choose the hosted zone for your domain.

1. Choose **Create record**.

1. For **Record name**, enter the subdomain, for example `decisions`.

1. For **Record type**, choose **CNAME – Routes traffic to another domain name and to some AWS resources**.

1. Leave **Alias** turned off.

1. For **Value**, enter your instance's primary domain.

1. Keep **TTL (seconds)** at the default of 300, and for **Routing policy**, choose **Simple routing**.

1. Choose **Create records**.

![Creating a CNAME record in the Amazon Route 53 console](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/images/configuring-custom-domains-and-network-access-control-route53-create-record.png)


For more information, see [Creating records by using the Amazon Route 53 console](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-creating.html) in the *Amazon Route 53 Developer Guide*.

### Step 2: Register the domain in the console
<a name="configuring-custom-domains-and-network-access-control-step-2-register-domain"></a>

1. After the CNAME record has propagated, return to the **Custom domains** section in the Amazon Connect Decisions console.

1. Confirm your domain is entered, and then choose **Save**.

Connect Decisions validates the domain, requests the TLS certificate, and deploys the change. The **Status** column shows progress for each domain, such as **Deploying**. This usually takes a few minutes. When the section shows **In sync**, users can open the web application on the custom domain. The primary domain keeps working.

Connect Decisions rejects a domain if its CNAME doesn't point to the instance's primary domain, if it is a reserved domain, or if it is already used with another CloudFront distribution. 

### Choose the IAM Identity Center display name
<a name="configuring-custom-domains-and-network-access-control-identity-center-display-name"></a>

Users can open Amazon Connect Decisions from the AWS access portal in IAM Identity Center, which lists the applications they have access to. By default, the portal shows your application with its primary domain.

The **IAM Identity Center display name** option sets which domain the portal shows as the application's name and links to. Use it so that users who start from the AWS access portal also see and open your custom domain.

1. In the **Custom domains** section, choose **Edit**.

1. Under **IAM Identity Center display name**, select the domain you want the portal to show. You can select only one domain.

1. Choose **Save**, and wait for the section to show **In sync**.

After the change is deployed, the application in the AWS access portal shows the selected domain, and choosing it opens the web application on that domain.

This setting is separate from the redirect domain. It changes only what the AWS access portal shows. It doesn't redirect users who open the web application on another domain.

### Set a redirect domain
<a name="configuring-custom-domains-and-network-access-control-set-redirect-domain"></a>

You can choose one domain as the redirect domain. Requests to every other domain for the instance, including the primary domain, are then redirected to it. Use this to move all users to your preferred domain. Existing bookmarks and links shared in emails keep working, and they send users to the redirect domain.

1. In the **Custom domains** section, choose **Edit**.

1. Select **Redirect domain** for the domain you want users to use. You can select only one redirect domain.

1. Choose **Save**, and wait for the section to show **In sync**.

This setting is optional. A new domain must be saved and deployed before you can select it as the redirect domain. Until then, the option isn't available for that domain.

**Tip**  
To fully move users to a custom domain, set it as both the **IAM Identity Center display name** and the **Redirect domain**.

### Remove a custom domain
<a name="configuring-custom-domains-and-network-access-control-remove-custom-domain"></a>

You can change your list of custom domains at any time. You can't rename a registered domain. To change a domain name, remove the old domain and add a new one.

To retire a custom domain, remove it in both places:

1. In the **Custom domains** section, choose **Edit**, choose the delete icon next to the domain, and then choose **Save**.

1. In your DNS provider, delete the CNAME record for the domain.

**Important**  
Remove the domain in the console before or at the same time as you delete its CNAME record. If you delete the CNAME but leave the domain registered, Connect Decisions can't renew the TLS certificate. When the certificate expires, **all** custom domains on the instance stop working. The console shows an error when it detects a missing CNAME, but only you can remove the domain. Your primary domain is not affected.

## Network access control
<a name="configuring-custom-domains-and-network-access-control-network-access-control"></a>

Network access control restricts access to your instance by IP address or country. It applies to the primary domain and to all custom domains.

You can configure two lists, and set each one independently:


| Setting | Options | Entries | 
| --- | --- | --- | 
| IP address list type | **Allow list** – Only listed entries are allowed. **Deny list** – Listed entries are blocked. | **IP address ranges** – One IPv4 or IPv6 CIDR range per line, for example `192.0.2.0/24` or `2001:db8::/32`. Up to 200 entries. | 
| Country list type | **Allow list** – Only listed entries are allowed. **Deny list** – Listed entries are blocked. | **Countries** – Choose one or more countries. Location is based on where the request comes from. | 

![Network access control section in the Amazon Connect Decisions console](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/images/configuring-custom-domains-and-network-access-control-network-access-control.png)


Common uses:
+ Restrict access to your corporate network with an IP allow list.
+ Block access from specific countries with a country deny list.

**To configure network access control**

1. Open the Amazon Connect Decisions console and go to your instance's **Dashboard**.

1. In the **Network access control** section, choose **Edit**.

1. To restrict by IP address, choose an **IP address list type**, and then enter your ranges in **IP address ranges**.

1. To restrict by country, choose a **Country list type**, and then choose entries in **Countries**.

1. Choose **Save**, and wait for the section to show **In sync**.

To remove a restriction, clear all entries from the list and save. An empty list removes that restriction.

Keep the following in mind:
+ **The two lists are evaluated independently.** A request must pass both. For example, an IP allow list doesn't create an exception to a country deny list.
+ **Changes take time to propagate.** Changes usually take effect within a minute after the section shows **In sync**. If propagation in CloudFront or AWS WAF is delayed, it can take longer. Network access control is designed for infrequent changes.
+ **Don't lock yourself out.** Before you apply an IP allow list, make sure it includes the networks your administrators use.

### What blocked users see
<a name="configuring-custom-domains-and-network-access-control-what-blocked-users-see"></a>

A blocked request receives an **HTTP 403** error page from CloudFront with the message **The request could not be satisfied**. For a country restriction, the page says the distribution is configured to block access from the user's country. The page includes a request ID, which can help when you troubleshoot. For more information, see [HTTP 403 status code (Permission Denied)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/http-403-permission-denied.html) in the *Amazon CloudFront Developer Guide*.

![HTTP 403 error page shown to a blocked user](https://docs.aws.amazon.com/connect-decisions/latest/adminguide/images/configuring-custom-domains-and-network-access-control-blocked-403.png)


If a user who should have access gets this page, check that their IP address or country is covered by your lists, and that your latest change shows **In sync**.

## Security considerations
<a name="configuring-custom-domains-and-network-access-control-security-considerations"></a>

**Domain validation.** Connect Decisions registers a custom domain only when its CNAME points to the instance's primary domain. Reserved domains and domains already associated with another CloudFront distribution are rejected.

**Certificates.** Connect Decisions requests a TLS certificate for each custom domain from AWS Certificate Manager, using the Amazon public certificate authority. If your domain has a CAA record, it must allow the Amazon certificate authority. Wildcard certificates are not requested.

**Dangling CNAME records.** When you retire a custom domain or delete your instance, delete the CNAME records you created. A CNAME that still points to a deleted instance carries a small risk of domain takeover, where a third party associates your domain with a resource they control. You are responsible for removing both the domain in the console and the CNAME record in your DNS provider.

**Broken CNAME records.** If a CNAME is deleted while its domain is still registered, certificate renewal fails, and all custom domains on the instance stop working when the certificate expires. Remove the domain in the console to prevent this.

**Network access control.** The IP address list and the country list can each be an allow list or a deny list, and they are evaluated independently. An empty list removes that restriction. Restrictions apply to the primary domain and all custom domains, and changes take time to propagate.