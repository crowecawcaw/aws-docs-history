

# Data protection in AWS Marketplace Storefront

Data protection covers how AWS Marketplace Storefront keeps your data safe when it moves and when it's stored. Your data includes your team, your marketplace accounts, and your storefronts and their catalogs. It also includes buyer orders and requests, and the files that you upload.

Don't put confidential or sensitive data, such as your customers' email addresses, in tags or free-form fields. Names and descriptions are free-form fields. Other people who can open your accounts or storefronts can see these fields.

**Topics**
+ [Encryption in transit](#security-data-protection-in-transit)
+ [Encryption at rest](#security-data-protection-at-rest)
+ [Key management](#security-data-protection-keys)
+ [Data in your AWS Marketplace accounts](#security-data-protection-marketplace-data)
+ [Uploaded files](#security-data-protection-files)
+ [Secure file uploads](secure-file-uploads.md)
+ [Verifying webhook signatures](webhook-signatures.md)

## Encryption in transit
<a name="security-data-protection-in-transit"></a>

The AWS Marketplace Storefront console uses HTTPS on port 443. Addresses that you add to a storefront for a logo or a privacy policy must use HTTPS.

You can have AWS Marketplace Storefront sign its webhook deliveries. Your endpoint can then check that each delivery came from AWS Marketplace Storefront. It can also check that no one changed it on the way. For more information, see [Verifying webhook signatures](webhook-signatures.md).

## Encryption at rest
<a name="security-data-protection-at-rest"></a>

AWS Marketplace Storefront stores the credentials and secrets that you give it in AWS Secrets Manager. These include connector credentials, such as HubSpot tokens and Amazon Business API credentials. They also include webhook signing secrets. Secrets Manager encrypts them at rest with AWS Key Management Service (AWS KMS) keys.

## Key management
<a name="security-data-protection-keys"></a>

AWS Marketplace Storefront manages the KMS keys that protect these secrets. You manage your own secrets. These are the client secret of each API key and the notification secret of each webhook URL. Treat them like passwords.

AWS Marketplace Storefront shows the client secret of an API key only once. To replace a secret that might be exposed, rotate the key. For more information, see [To rotate, revoke, or delete a key](api-keys.md#api-keys-rotate-revoke-delete-key).

## Data in your AWS Marketplace accounts
<a name="security-data-protection-marketplace-data"></a>

Your listings, private offers, and agreements belong to your AWS Marketplace accounts. AWS Marketplace Storefront syncs them through the access that you grant when you connect an account. For more information, see [Connecting your AWS Marketplace accounts](connecting-your-account.md).

AWS Marketplace Storefront doesn't store your listing fee invoices. The console reads them from AWS each time you open them. For more information, see [Listing fee invoices](listing-fee-invoices.md).

## Uploaded files
<a name="security-data-protection-files"></a>

AWS Marketplace Storefront scans each file that you upload for malware before it's used. Examples are logos, end user license agreements (EULAs), and CSV imports. It refuses a file that has a threat or that it can't scan. For more information about file types, limits, and storage, see [Secure file uploads](secure-file-uploads.md).