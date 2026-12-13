

# Verifying your domain for Amazon SES email receiving

As with any domain you want to use for sending or receiving email with Amazon SES, you must first prove that you own it. The verification procedure includes initiating domain verification with SES and then publishing the DNS records to your DNS provider: CNAME records if you use Easy DKIM, or a TXT record if you use Bring Your Own DKIM (BYODKIM).

Through the console, you can verify your domains with either [Easy DKIM](send-email-authentication-dkim-easy.md) or [Bring Your Own DKIM (BYODKIM)](send-email-authentication-dkim-bring-your-own.md) and easily copy their DNS records to publish to your DNS provider - how to do this is explained in [Creating a domain identity](creating-identities.md#verify-domain-procedure). Optionally, you can use the SES API v2 [CreateEmailIdentity](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_CreateEmailIdentity.html) operation, which sets up Easy DKIM for the domain, or BYODKIM if you include your own signing key.

You can easily confirm that your domain or email address is verified by looking at its status in the [Verified identities](view-verified-domains.md) table in the SES console or by using the SES API v2 [GetEmailIdentity](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_GetEmailIdentity.html) operation.