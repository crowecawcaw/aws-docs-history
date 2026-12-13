

# IssueCertificate with retries

The following Java sample shows how to use the `IssueCertificate` operation to issue an end-entity certificate, return it in the response, and retry errors. For more information about the operation, see [IssueCertificate in the AWS Private Certificate Authority API Reference](https://docs.aws.amazon.com/privateca/latest/APIReference/API_IssueCertificate.html).

The `IssueCertificateWithRetry` class is both a sample that you can run and a helper. Every other Java example in this guide that issues a certificate as part of a larger task calls its `issueCertificate(client, request)` helper, so you need this class to compile those examples.

The `issueCertificate` helper does the following:
+ Sets `ReturnValues` to `CERTIFICATE`, so the response contains the Amazon Resource Name (ARN) of the certificate, the certificate, and the certificate chain. To use `CERTIFICATE`, you need the `acm-pca:GetCertificate` permission on the certificate authority (CA) in addition to `acm-pca:IssueCertificate`. Without it, the request is denied.
+ Sets an idempotency token. If the request has no token, the helper generates a UUID. Use one token for each certificate that you intend to issue.
+ If the call throws `RequestInProgressException`, repeats the request with the same token up to five times, and waits longer before each attempt.
+ If the call throws `RequestFailedException`, checks the error message. The message can indicate a failure on the service side, or that the signing key of the CA is not yet available. In both cases, the helper starts over with a new token up to two times. A new token issues a new certificate. After the helper starts over, it can again repeat the request with the new token up to five times. For any other failure, the helper throws the exception again so that you can correct the certificate signing request (CSR), the template, or the CA.
+ If the response contains only the certificate ARN, calls `GetCertificate` to retrieve the certificate and the certificate chain. If the certificate is still pending, `GetCertificate` throws `RequestInProgressException`. If issuance failed, it throws `RequestFailedException`. The helper applies the same retry rules to both.

The helper decides from the error message whether a failed issuance is worth a new attempt. The message text is not part of the API contract and can change, so treat that check as an example. For more information about these errors, see [Errors and retries](PcaIssueCert.md#IssueCertErrorsRetries).

The example uses the `EndEntityCertificate/V1` template. The `ReturnValues` parameter requires version 2.59.15 or later of the AWS SDK for Java 2.x.

```java
package com.amazonaws.samples;

import java.util.UUID;

import software.amazon.awssdk.core.SdkBytes;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.GetCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.GetCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateReturnValue;
import software.amazon.awssdk.services.acmpca.model.RequestFailedException;
import software.amazon.awssdk.services.acmpca.model.RequestInProgressException;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

/**
 * Issues a certificate, returns it in the IssueCertificate response, and retries safely.
 * The other samples that issue certificates call the issueCertificate method of this class.
 */
public class IssueCertificateWithRetry {

    // How many times to repeat a request that is still in progress, with the same idempotency token.
    private static final int MAX_IN_PROGRESS_ATTEMPTS = 5;

    // How many times to start over with a new idempotency token after a failure that is worth retrying.
    private static final int MAX_NEW_TOKEN_ATTEMPTS = 2;

    public static void main(String[] args) throws Exception {

        // Create a client that you can use to make requests. The client uses the default
        // credential provider chain and the default Region provider chain.
        try (AcmPcaClient client = AcmPcaClient.builder().build()) {

            // Specify the certificate signing request (CSR) for the certificate to be signed and issued.
            String strCSR =
            "{{-----BEGIN CERTIFICATE REQUEST-----\n}}" +
            "{{base64-encoded certificate\n}}" +
            "{{-----END CERTIFICATE REQUEST-----\n}}";

            // Set the validity period for the certificate to be issued.
            Validity validity = Validity.builder()
                .value(365L)
                .type(ValidityPeriodType.DAYS)
                .build();

            // Create a certificate request:
            IssueCertificateRequest request = IssueCertificateRequest.builder()
                // Set the CA ARN.
                .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
                .csr(SdkBytes.fromUtf8String(strCSR))
                // Specify the template for the issued certificate.
                .templateArn("arn:aws:acm-pca:::template/{{EndEntityCertificate/V1}}")
                // Set the signing algorithm.
                .signingAlgorithm(SigningAlgorithm.SHA256_WITHRSA)
                .validity(validity)
                .build();

            // Issue the certificate.
            IssueCertificateResponse result = issueCertificate(client, request);

            // Display the certificate ARN, the certificate, and the certificate chain.
            System.out.println(result.certificateArn());
            System.out.println(result.certificate());
            System.out.println(result.certificateChain());
        } catch (AcmPcaException e) {
            // Display the error message and the request ID. Include the request ID
            // when you contact AWS Support.
            System.err.println(e.awsErrorDetails().errorMessage());
            System.err.println("Request ID: " + e.requestId());
            throw e;
        }
    }

    /**
     * Issues a certificate and returns its ARN, the certificate, and the certificate chain.
     *
     * The request sets ReturnValues to CERTIFICATE, so the response contains the certificate
     * and you don't need to call GetCertificate. This requires the acm-pca:GetCertificate
     * permission on the CA in addition to acm-pca:IssueCertificate. Without it, the request
     * is denied.
     */
    public static IssueCertificateResponse issueCertificate(AcmPcaClient client, IssueCertificateRequest request)
            throws InterruptedException {

        // Use one idempotency token for each certificate that you intend to issue. A repeated
        // request with the same token within five minutes returns the same certificate
        // instead of issuing a second one.
        String token = request.idempotencyToken() != null
            ? request.idempotencyToken()
            : UUID.randomUUID().toString();

        int inProgressAttempts = 0;
        int newTokenAttempts = 0;

        while (true) {
            IssueCertificateRequest attempt = request.toBuilder()
                .idempotencyToken(token)
                .returnValues(IssueCertificateReturnValue.CERTIFICATE)
                .build();
            try {
                IssueCertificateResponse result = client.issueCertificate(attempt);
                if (result.certificate() != null) {
                    return result;
                }

                // The response contains only the certificate ARN. Retrieve the certificate. If
                // the certificate is still pending or issuance failed, GetCertificate throws the
                // same exceptions as IssueCertificate, and the handlers below apply.
                return getCertificate(client, attempt.certificateAuthorityArn(), result.certificateArn());
            } catch (RequestInProgressException e) {
                // The certificate is still pending, or another request with this token is
                // in progress. Repeat the request with the same token. The SDK doesn't
                // retry this error by default.
                if (++inProgressAttempts > MAX_IN_PROGRESS_ATTEMPTS) {
                    throw e;
                }
                // Wait 500 milliseconds before the first repeat, and twice as long before each one after.
                Thread.sleep(500L << (inProgressAttempts - 1));
            } catch (RequestFailedException e) {
                // Issuance failed. The same token returns this failure for five minutes,
                // so a new attempt needs a new token, which issues a new certificate.
                if (!isRetryableIssuanceFailure(e) || ++newTokenAttempts > MAX_NEW_TOKEN_ATTEMPTS) {
                    // Correct the CSR, the template, or the CA before you try again.
                    throw e;
                }
                token = UUID.randomUUID().toString();
                // A new token is a new issuance, so it gets the full number of in-progress repeats.
                inProgressAttempts = 0;
                Thread.sleep(2000L * newTokenAttempts);
            }
        }
    }

    // Retrieves a certificate that IssueCertificate returned only the ARN of. IssueCertificate
    // signs the certificate during the call, so this method calls GetCertificate without a waiter.
    private static IssueCertificateResponse getCertificate(AcmPcaClient client, String certificateAuthorityArn,
            String certificateArn) {

        GetCertificateRequest getRequest = GetCertificateRequest.builder()
            .certificateAuthorityArn(certificateAuthorityArn)
            .certificateArn(certificateArn)
            .build();

        GetCertificateResponse getResult = client.getCertificate(getRequest);

        return IssueCertificateResponse.builder()
            .certificateArn(certificateArn)
            .certificate(getResult.certificate())
            .certificateChain(getResult.certificateChain())
            .build();
    }

    // Decides from the error message whether a failed issuance is worth a new attempt. A failure
    // on the service side has a generic message. A failure that you can correct has a message
    // that states the reason. The message text can change, so treat this check as an example.
    static boolean isRetryableIssuanceFailure(RequestFailedException e) {
        String message = String.valueOf(e.awsErrorDetails().errorMessage());
        boolean serviceSide = message.matches("Certificate .* is in a failed state\\.");
        boolean keyNotReady = message.contains("signing key is not yet available");
        return serviceSide || keyNotReady;
    }
}
```

Your output should be the certificate ARN, the certificate, and the certificate chain, similar to the following:

```
arn:aws:acm-pca:{{region}}:{{account}}:certificate-authority/{{CA_ID}}/certificate/{{certificate_ID}}
-----BEGIN CERTIFICATE----- {{base64-encoded certificate}} -----END CERTIFICATE-----
-----BEGIN CERTIFICATE----- {{base64-encoded certificate}} -----END CERTIFICATE-----
```