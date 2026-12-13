

# Authenticating email with S/MIME in Amazon SES

*Secure/Multipurpose Internet Mail Extensions* (*S/MIME*) is a standard that uses a certificate-based digital signature. It proves that a message was sent by the holder of the From address and that its content was not altered in transit. For more information about the S/MIME message format, see [ RFC 8551: S/MIME Message Specification](https://www.rfc-editor.org/rfc/rfc8551) on the RFC Editor website.

S/MIME signing proves message authenticity and integrity at the individual sender level. Recipients can be confident that the message content has not been tampered with.

With Amazon SES, you can automatically apply an S/MIME signature without signing messages before submitting them. You manage the certificate in AWS Certificate Manager (ACM). Amazon SES is one of the services that integrate with ACM. For more information about services that integrate with ACM, see [Services integrated with ACM](https://docs.aws.amazon.com/acm/latest/userguide/acm-services.html).

**S/MIME and DKIM**  
S/MIME and DKIM operate at different levels and are complementary. DKIM proves that the sending domain authorized the message using keys published in DNS. S/MIME uses a certificate to assert a chain of trust back to a certificate authority. This proves that the specific email-address holder sent the message and that the content is intact. S/MIME is not a replacement for DKIM.

## Understanding the S/MIME signature
<a name="send-email-authentication-smime-signature"></a>

Amazon SES signs an outbound message when you send it through a configuration set that has S/MIME signing enabled. The resolved email identity must have an `ACTIVE` certificate for the From address. Amazon SES signs the message server-side at send time.

Amazon SES produces a detached signature using the `multipart/signed` format (clear-signing), as defined in [RFC 1847](https://www.rfc-editor.org/rfc/rfc1847) on the RFC Editor website. The original message remains readable by recipients whose mail clients do not support S/MIME. Amazon SES sends the signed content as the first MIME part. It carries the signature separately as a second part of media type `application/pkcs7-signature` (typically named `smime.p7s`). Amazon SES embeds your signing certificate and its certificate chain in the signature (a Cryptographic Message Syntax (CMS) SignedData object). Recipients can then build the chain of trust back to the issuing certificate authority and verify message integrity and origin.

The signed message uses standard S/MIME headers. These include a `Content-Type: multipart/signed` header with a `protocol` parameter of `"application/pkcs7-signature"` and a `micalg` parameter that names the digest algorithm (for example, `sha-256`). The following example shows the top-level Content-Type header of a signed message:

```
Content-Type: multipart/signed;
    protocol="application/pkcs7-signature";
    micalg=sha-256;
    boundary="----=_SmimeBoundary"
```

## S/MIME certificate considerations
<a name="send-email-authentication-smime-certificate-considerations"></a>

For a certificate to be usable for S/MIME signing in Amazon SES, it must meet all of the following requirements:
+ The certificate must be in ACM in the same AWS Region where you send email.
+ The email identity must be verified. Either domain verification (TXT record) or email-address verification is acceptable.
+ The certificate's Subject Alternative Name (SAN) must include an RFC822Name email address that matches the From address. For a domain identity, this means an address under that domain or a subdomain. For an email-address identity, this means an exact match.
+ The certificate key algorithm must use one of: RSA 2048, RSA 3072, RSA 4096, EC P-256, EC P-384, or EC P-521 (per [RFC 8550](https://www.rfc-editor.org/rfc/rfc8550) on the RFC Editor website).
+ The certificate must be currently valid (not expired).

**Certificate authority trust requirement**  
Recipients' mail clients must trust the certificate authority (CA) that issued your certificate to validate the signature. Certificates from a public CA are trusted by most mail clients and ISPs by default. If you use a private CA, recipients must have access to and trust your root CA. ISPs and mail clients do not trust private CAs by default.

For more information about certificate standards, see [RFC 5280: X.509 Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) and [RFC 8550: S/MIME Certificate Handling](https://www.rfc-editor.org/rfc/rfc8550) on the RFC Editor website.

**Topics**
+ [Understanding the S/MIME signature](#send-email-authentication-smime-signature)
+ [S/MIME certificate considerations](#send-email-authentication-smime-certificate-considerations)
+ [Attaching a certificate to an email identity](#send-email-authentication-smime-associate)
+ [Enabling S/MIME signing on a configuration set](#send-email-authentication-smime-enable)

## Attaching a certificate to an email identity
<a name="send-email-authentication-smime-associate"></a>

Before you can attach a certificate to an email identity, you must meet the following prerequisites:
+ A verified email identity.
+ An S/MIME certificate imported into ACM that meets the requirements described in [S/MIME certificate considerations](#send-email-authentication-smime-certificate-considerations).

### Importing your certificate into ACM
<a name="send-email-authentication-smime-import"></a>

You import your S/MIME certificate, private key, and certificate chain into ACM. After import, you can select the certificate in the Amazon SES console. For instructions on importing a certificate, see [Importing certificates into ACM](https://docs.aws.amazon.com/acm/latest/userguide/import-certificate.html).

### Attaching a certificate
<a name="send-email-authentication-smime-attach"></a>

When you attach a certificate, you associate an ACM certificate with a From address under an email identity. The From address must align with the Subject Alternative Name (SAN) in the certificate. This comparison is case-sensitive. The From address must also belong to the email identity.

You can attach a certificate using either the Amazon SES console or the AWS CLI.

#### Attach a certificate using the console
<a name="send-email-authentication-smime-attach-console"></a>

**To attach a certificate to an email identity**

1. Open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. In the navigation pane, under **Configuration**, choose **Identities**.

1. In the list of identities, choose the verified identity that you want to configure.

   1. If the **Status** is *Unverified*, complete the procedures in [Creating and verifying identities in Amazon SES](creating-identities.md) to verify the identity.

1. On the **Authentication** tab of the identity details page, in the **Email certificates** container, choose **Attach certificate**.

1. In the **Email certificate details** container, enter the From address that this certificate is for.

1. Select a certificate from the ACM certificate list. The list shows certificates that are compatible with this email identity and From address.

1. Choose **Save changes**.

#### Attach a certificate using the AWS CLI
<a name="send-email-authentication-smime-attach-cli"></a>

The following example attaches a certificate to a domain email identity for a specific sender address. In the AWS CLI, use the `associate-email-identity-certificate` command.

```
aws sesv2 associate-email-identity-certificate \
    --email-identity {{example.com}} \
    --from-address {{sender@example.com}} \
    --certificate-arn {{arn:aws:acm:us-east-1:111122223333:certificate/abcd1234-abcd-1234-abcd-abcd12345678}}
```

For a domain email identity, the `--from-address` parameter is required and must match an email address in the certificate SAN. For an email-address identity, you can omit `--from-address`.

To view attached certificates and their status, use the following command:

```
aws sesv2 list-email-identity-certificates \
    --email-identity {{example.com}}
```

For more information about the associate-email-identity-certificate command, see [associate-email-identity-certificate](https://docs.aws.amazon.com/cli/latest/reference/sesv2/associate-email-identity-certificate.html) in the AWS CLI Command Reference.

### Monitoring certificate status changes with Amazon EventBridge
<a name="send-email-authentication-smime-events"></a>

Amazon SES emits an event to Amazon EventBridge when a certificate association status changes to `ACTIVE`, `DEPROVISIONING`, or `FAILED`. You can use these events to automate responses, for example alerting when a certificate enters `FAILED` status.

### Removing a certificate
<a name="send-email-authentication-smime-remove"></a>

**To remove a certificate using the console**

1. Open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. Open the **Email certificates** table on the email identity's **Authentication** tab.

1. Select the certificate.

1. Choose **Delete**.

To remove a certificate using the AWS CLI, run the following command:

```
aws sesv2 disassociate-email-identity-certificate \
    --email-identity {{example.com}} \
    --from-address {{sender@example.com}}
```

Removing the certificate from the email identity does not delete it from ACM. Amazon SES stops signing messages from that From address after you remove the certificate.

**One certificate per From address**  
You cannot attach more than one certificate to a From address. To replace a certificate, you must first remove the existing one, unless it is already `DEPROVISIONING`.

**Identity deletion restriction**  
You cannot delete an email identity while it still has attached certificates.

## Enabling S/MIME signing on a configuration set
<a name="send-email-authentication-smime-enable"></a>

You control S/MIME signing per configuration set. When you enable S/MIME signing on a configuration set, Amazon SES signs messages sent with that configuration set. Amazon SES signs the message only if the resolved email identity has an `ACTIVE` certificate attached for the From address.

### Enable S/MIME signing using the console
<a name="send-email-authentication-smime-enable-console"></a>

**To enable S/MIME signing on a configuration set**

1. Open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. In the left navigation pane, under **Configuration**, choose **Configuration sets**.

1. Choose the configuration set you want to configure.

1. On the **Overview** tab, in the **General details** section, choose **Edit**.

1. Under **Secure email**, select the **Enable S/MIME signing** checkbox.

1. Choose **Save changes**.

After you enable S/MIME signing, the **Secure Email** field in **General details** displays "S/MIME Signing Enabled".

### Enable S/MIME signing using the AWS CLI
<a name="send-email-authentication-smime-enable-cli"></a>

To enable S/MIME signing on a configuration set, use the `update-configuration-set` command to set the `MessageSecurityOptions` with an S/MIME signing scheme:

```
aws sesv2 update-configuration-set \
    --configuration-set-name {{my-config-set}} \
    --message-security-options '{"SigningScheme":{"SmimeScheme":{}}}'
```

The `SignatureFormat` defaults to `DETACHED`, which is the only supported value. You can also specify it explicitly:

```
aws sesv2 update-configuration-set \
    --configuration-set-name {{my-config-set}} \
    --message-security-options '{"SigningScheme":{"SmimeScheme":{"SignatureFormat":"DETACHED"}}}'
```

To disable S/MIME signing, set the signing scheme back to the default:

```
aws sesv2 update-configuration-set \
    --configuration-set-name {{my-config-set}} \
    --message-security-options '{"SigningScheme":{"DefaultScheme":{}}}'
```

### Send-time behavior
<a name="send-email-authentication-smime-send-behavior"></a>

When you enable both S/MIME and DKIM signing, Amazon SES applies the S/MIME signature before the DKIM signature. This ordering preserves the integrity of the DKIM signature because the S/MIME signature modifies the message body.

Amazon SES applies open and click tracking, template rendering, and subscription management link insertion before it signs the message. Because Amazon SES makes these modifications before signing, open and click tracking and subscription management remain compatible with S/MIME signing.

**Active certificate required at send time**  
If you send a message with S/MIME signing enabled on the configuration set, the resolved email identity must have an `ACTIVE` certificate for the From address. If no active certificate exists, Amazon SES rejects the message and returns an error.

To verify that S/MIME signing is working, you can use the **Send test email** action on the email identity detail page. When the configuration set used has S/MIME signing enabled, the test message is S/MIME signed.