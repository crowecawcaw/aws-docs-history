

# Use LDAPS with Active Directory

By default, your gateway communicates with your Active Directory domain controllers by using LDAP on port 389. You can configure the gateway to use LDAP over TLS (LDAPS) on TCP port 636 instead.

With LDAPS, the gateway checks that each domain controller's certificate chains to a certificate authority (CA) certificate that you provide. It also checks that the certificate contains the domain controller's fully qualified domain name (FQDN). The gateway doesn't check whether a certificate has been revoked.

You can configure LDAPS only by using the Storage Gateway API. Console support isn't available. For more information about the API operation, see [UpdateSMBLdapsSettings](https://docs.aws.amazon.com/storagegateway/latest/APIReference/API_UpdateSMBLdapsSettings.html) in the *Storage Gateway API Reference*.

**Note**  
LDAPS requires gateway software version 2.1.16 or later on Amazon Linux 2023 gateways, or version 1.28.16 or later on Amazon Linux 2 gateways.

If your AL2023 gateway runs an earlier version, update its software first. For more information about updates, see [Managing gateway updates](MaintenanceManagingUpdate-common.md).

On a gateway that doesn't support LDAPS, the API returns an error, such as `OutdatedGateway` or `NotSupported`. For more information about the changes in each version, see [Release notes](release-notes.md).

## Choosing the certificates to provide
<a name="w2ab1c31c21c27c15"></a>

Provide one bundle of CA certificates in Privacy-Enhanced Mail (PEM) format. Include one certificate for every root CA and every intermediate CA that issued your domain controllers' certificates. The bundle can contain 1 to 10 certificates and up to 32768 characters. If a CA certificate is in DER format, for example a `.cer` file from a Windows CA, convert it to PEM first, for example with `openssl x509 -inform der -in ca.cer -out ca.pem`.

Don't include a private key. Don't include a domain controller's own certificate, because it stops working when the domain controller renews its certificate. The exception is a domain controller that uses a self-signed certificate: provide that certificate, and provide it again whenever it changes.

If your domain controller certificates were issued by AWS Private Certificate Authority, use the `GetCertificateAuthorityCertificate` operation. Include the `Certificate` value that it returns in the bundle, and the `CertificateChain` value if it returns one. Don't use the `GetCertificate` operation, which returns the domain controller's own certificate.

## Turning LDAPS on or off and rotating certificates
<a name="w2ab1c31c21c27c17"></a>

Call `UpdateSMBLdapsSettings` with the following parameters:
+ `Transport` (required): `LDAPS` or `LDAP`. There is no default, so you specify it on every call.
+ `LdapsCaCertificateBundle` (optional): the PEM-encoded CA certificates.

The gateway stores one bundle, and you can replace it but not delete it:
+ If you include a bundle, it replaces the bundle stored on the gateway.
+ If you omit the bundle, the gateway keeps the stored bundle. A call with `Transport=LDAPS` and no bundle succeeds only if the gateway already has one.
+ If you switch to `Transport=LDAP`, the gateway keeps the stored bundle but doesn't use it. You can switch back to `LDAPS` later without supplying the bundle again. The gateway reuses the stored bundle as it is and doesn't check whether its certificates have expired, so check their `ExpiresAt` values in `DescribeSMBSettings` first.

You can make the call before or after the gateway joins the domain. Applying the change doesn't require you to join the gateway to the domain again. If port 389 is blocked on your network, turn on LDAPS before you join the gateway to the domain, because a join over LDAP needs port 389. On a joined gateway, each call that sets `LDAPS`, or that switches from `LDAPS` to `LDAP`, briefly restarts the gateway service that looks up Active Directory users and groups. Existing SMB connections stay open.

**Important**  
The gateway doesn't test the connection to your domain controllers when you call `UpdateSMBLdapsSettings`. If the bundle doesn't contain the CA that issued your domain controllers' certificates, the call succeeds, but the gateway can't look up Active Directory users and groups over LDAPS. The gateway still reports that it's joined to the domain. To recover, call `UpdateSMBLdapsSettings` again with the correct bundle, or with `Transport=LDAP` if port 389 is open. Correct the bundle before you join the gateway to the domain again.

**To rotate CA certificates without a gap**

1. Before the old CA certificate expires, call `UpdateSMBLdapsSettings` with `Transport=LDAPS` and a bundle that contains both the old and the new CA certificates.

1. After all your domain controllers use certificates from the new CA, call `UpdateSMBLdapsSettings` again with `Transport=LDAPS` and a bundle that contains only the new CA certificates.

Specify `Transport=LDAPS` on every rotation call. A call with `Transport=LDAP` switches the gateway back to LDAP on port 389. `UpdateSMBLdapsSettings` rejects a bundle that contains an expired certificate, so after the old CA certificate expires, provide a bundle without it.

The following AWS CLI command turns on LDAPS and stores a CA bundle. Before you run it, replace the gateway ARN with the ARN of your gateway, and replace {{ca-bundle.pem}} with the path to your bundle file. The list after the command describes both values.

```bash
aws storagegateway update-smb-ldaps-settings \
    --gateway-arn {{arn:aws:storagegateway:us-east-1:111122223333:gateway/sgw-12A3456B}} \
    --transport LDAPS \
    --ldaps-ca-certificate-bundle file://{{ca-bundle.pem}}
```
+ {{arn:aws:storagegateway:us-east-1:111122223333:gateway/sgw-12A3456B}} – the Amazon Resource Name (ARN) of your gateway.
+ {{ca-bundle.pem}} – the path to the file that contains your CA certificate bundle.

## Checking the current settings
<a name="w2ab1c31c21c27c19"></a>

To check the current settings, call the `DescribeSMBSettings` API operation. Its response includes an `SMBLdapsSettings` object with the following fields:
+ `Transport`: `LDAP` or `LDAPS`, as set by your last successful `UpdateSMBLdapsSettings` call. It's `LDAP` if you have never set it.
+ `Certificates`: one entry for each certificate in the stored bundle. The list is absent if no bundle is stored or the gateway can't be reached. The certificate contents are never returned. Each entry has the following fields:
  + `CommonName`: the common name (CN) of the certificate subject, or the full subject distinguished name if it has no CN.
  + `Issuer`: the common name (CN) of the certificate issuer, or the full issuer distinguished name if it has no CN.
  + `ExpiresAt`: when the certificate expires.
  + `ImportedAt`: when the gateway accepted the bundle. All certificates in one bundle have the same value.

For more information about the response, see [DescribeSMBSettings](https://docs.aws.amazon.com/storagegateway/latest/APIReference/API_DescribeSMBSettings.html) in the *Storage Gateway API Reference*.

## Error codes
<a name="w2ab1c31c21c27c21"></a>

`UpdateSMBLdapsSettings` can return the following LDAPS error codes. When it returns one of these codes, the gateway's settings don't change. Validation and version errors also leave the settings unchanged. If the call fails with an internal error (`InternalServerError`), the change might be partly applied. Call `UpdateSMBLdapsSettings` again with the same parameters.

`LdapsCertificateInvalid`  
The gateway can't use the bundle, for one of these reasons:  
+ The bundle isn't in PEM format.
+ A certificate in the bundle can't be parsed.
+ The bundle contains no certificate, or more than 10 certificates.
+ The bundle contains a private key or another block that isn't a certificate.
Check that the file contains only 1 to 10 `BEGIN CERTIFICATE` and `END CERTIFICATE` blocks.

`LdapsCertificateExpired`  
At least one certificate in the bundle has expired. Provide a bundle with current CA certificates.

`LdapsCertificateNotFound`  
You requested `LDAPS`, but the request has no bundle and the gateway has none stored. Include `LdapsCaCertificateBundle` in the request.

## Certificate expiry notifications
<a name="w2ab1c31c21c27c23"></a>

When the gateway uses LDAPS, it checks the stored bundle once a day. For each certificate that expires within 30 days or has already expired, it writes an `LdapsCertificateExpiring` notification to your CloudWatch log group, about once a day per certificate. You receive these notifications only if you configured a log group for the gateway. For more information about log groups, see [Getting S3 File Gateway health logs with CloudWatch log groups](monitoring-file-gateway.md#cw-log-groups). Without a log group, check the `ExpiresAt` values that `DescribeSMBSettings` returns. For what to do when you get the notification, see [Notification: LdapsCertificateExpiring](troubleshooting-file-gateway-issues.md#troubleshoot-ldapscertificateexpiring-notification).

## Firewall rules
<a name="w2ab1c31c21c27c25"></a>

When the gateway uses LDAPS, it needs TCP port 636 to your domain controllers. It no longer needs port 389, so you can block it. Keep the other Active Directory ports open. The following table lists the ports that the gateway uses to reach your domain controllers when it uses LDAPS.


| Port | Protocol | Status with LDAPS | 
| --- | --- | --- | 
| 636 | TCP | Required (LDAPS) | 
| 389 | TCP, UDP | Not required. This port can be blocked. | 
| 53 | TCP, UDP | Required (DNS) | 
| 88 | TCP, UDP | Required (Kerberos) | 
| 445 | TCP, UDP | Required (SMB) | 
| 135 | TCP | Required (RPC endpoint mapper) | 
| 49152–65535 | TCP | Required (RPC dynamic ports). If your domain controller uses dedicated RPC ports, open those instead. | 

For more information about all the ports that the gateway uses, see [Port requirements](Requirements.md#requirements-network).