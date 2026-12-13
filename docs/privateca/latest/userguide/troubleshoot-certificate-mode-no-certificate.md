

# CERTIFICATE mode returned no certificate

When you set `ReturnValues` to `CERTIFICATE`, the `IssueCertificate` response can contain only the certificate Amazon Resource Name (ARN). For example, this happens in an AWS Region that doesn't return the certificate yet.

1. Wait until the certificate is issued. Use the `CertificateIssued` waiter in an AWS SDK, or the **aws acm-pca wait certificate-issued** command.

1. Call `GetCertificate` with the certificate ARN to retrieve the certificate and its chain.

For a Java example whose helper makes this fallback call, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md).