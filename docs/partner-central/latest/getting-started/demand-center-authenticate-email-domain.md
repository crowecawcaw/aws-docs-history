

# Authenticating your campaign sender email

Demand Center sends campaign emails from your campaign sender email, which is the address that you enter for **Sender email** when you set up delivery, such as `mary_major@example.com`.

To send from your domain, you add three Domain Name System (DNS) records to it: a Sender Policy Framework (SPF) record, a DomainKeys Identified Mail (DKIM) record, and a Domain-based Message Authentication, Reporting, and Conformance (DMARC) record. These records authorize the email delivery service that Demand Center uses to send email for AWS partners. That is why their values reference the `md02.com` domain.

Gmail and Yahoo require SPF, DKIM, and DMARC for bulk marketing email. To send campaign email with Demand Center, you provide a verified and authenticated email address, so you must authenticate your email domain before you launch a campaign that sends email.

The domain that you authenticate must be the domain of your campaign sender email. That sender must be an address on your alliance lead's email domain in AWS Partner Central, not a subdomain of it. For more information about setting the sender when you launch a campaign, see [Setting up delivery and launching a campaign](demand-center-launch-campaign.md).

## Before you begin
<a name="demand-center-email-before-you-begin"></a>

Before you add the records, complete the following:
+ Choose the campaign sender email that you use for campaigns. Use an address that recipients recognize, and keep it the same across campaigns.
+ Get access to your domain's DNS settings at your DNS provider, such as Amazon Route 53, GoDaddy, or Cloudflare. If you don't manage DNS, send these steps to your IT team or website administrator.
+ Replace `{{example.com}}` with your email domain in the following steps.

## Adding an SPF record
<a name="demand-center-email-spf"></a>

An SPF record lists the servers that can send email for your domain. Add this record before you launch a campaign that sends email, so that the email delivery service that Demand Center uses is authorized to send email for your domain. A domain can have only one SPF record, so update the existing record if you already have one. To add the SPF value, do the following.

1. Open your DNS provider's console.

1. Find the TXT record for your domain that starts with `v=spf1`.

1. Do one of the following:
   + In the existing SPF record, add `include:md02.com` before the final `~all` or `-all`. Don't create a second SPF record. For example, change `v=spf1 include:spf.protection.outlook.com ~all` to `v=spf1 include:spf.protection.outlook.com include:md02.com ~all`.
   + If no SPF record exists, create a TXT record with the following values.


<table>
<thead>
  <tr><th>Type</th><th>Host or name</th><th>Value</th></tr>
</thead>
<tbody>
  <tr><td>TXT</td><td><code>@</code> (or <code>example.com</code>)</td><td><code>v=spf1 include:md02.com ~all</code></td></tr>
</tbody>
</table>


1. Save the record.

## Adding a DKIM record
<a name="demand-center-email-dkim"></a>

A DKIM record adds a digital signature to your emails so that email providers can confirm the emails weren't forged. To add the DKIM record, do the following.

Some DNS providers expect the full host name, `dkim._domainkey.example.com`, and others add your domain automatically. Follow your provider's convention so that the domain doesn't appear twice. If your provider rejects the value `dkim._domainkey.md02.com`, enter `dkim.md02.com` as the value instead. Use only one of the two values, not both.

1. Open your DNS provider's console.

1. Create a CNAME record. The following table lists the values for the record.


<table>
<thead>
  <tr><th>Type</th><th>Host or name</th><th>Value</th></tr>
</thead>
<tbody>
  <tr><td>CNAME</td><td><code>dkim._domainkey</code></td><td><code>dkim._domainkey.md02.com</code></td></tr>
</tbody>
</table>


1. Save the record.

## Adding a DMARC record
<a name="demand-center-email-dmarc"></a>

A DMARC record tells email providers what to do with messages that fail SPF or DKIM. Add it after SPF and DKIM, because DMARC depends on both. This record completes the authentication of your domain, so that email providers can trust campaign email sent from it. To add the DMARC record, do the following.

1. Open your DNS provider's console.

1. Check whether your domain has a TXT record at `_dmarc`. If a record exists, leave it in place.

1. Create a TXT record if no DMARC record exists. The following table lists the values for the record.


<table>
<thead>
  <tr><th>Type</th><th>Host or name</th><th>Value</th></tr>
</thead>
<tbody>
  <tr><td>TXT</td><td><code>_dmarc</code></td><td><code>v=DMARC1; p=none;</code></td></tr>
</tbody>
</table>


1. Save the record.

`p=none` is the minimum policy. Your IT team can later change it to `p=quarantine` or `p=reject` for stricter protection.

## Verifying your DNS records
<a name="demand-center-email-verify"></a>

DNS changes can take up to 48 hours to take effect, depending on the Time to live (TTL) of your records. After the records propagate, look them up with any DNS lookup tool to confirm that they resolve. The following steps use the `dig` DNS lookup command. In each command, replace `{{example.com}}` with your email domain.

1. Look up your SPF record.

   ```
   PROMPT> dig TXT example.com +short
   ```

   The result includes `include:md02.com`.

1. Look up your DKIM record.

   ```
   PROMPT> dig CNAME dkim._domainkey.example.com +short
   ```

   The result returns the value that you set, either `dkim._domainkey.md02.com` or `dkim.md02.com`.

1. Look up your DMARC record.

   ```
   PROMPT> dig TXT _dmarc.example.com +short
   ```

   The result starts with `v=DMARC1`.

## Troubleshooting
<a name="demand-center-email-troubleshooting"></a>

Use the following tips if a record doesn't work as expected:
+ **A record doesn't appear after 48 hours.** Check the host name for a duplicated domain, such as `dkim._domainkey.example.com.example.com`, and confirm that the value has no extra spaces or quotation marks. Record syntax varies by provider, so contact your DNS provider if the record still doesn't resolve.
+ **SPF fails with a "too many DNS lookups" error.** SPF allows at most 10 lookups. Ask your IT team to remove unused `include:` entries.
+ **You have two SPF records.** Merge them into one record that contains every `include:` entry.

When the records resolve, you can send your campaign emails from your campaign sender email.