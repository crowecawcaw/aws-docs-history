

# DescribeCertificateAuthorityAuditReport

The following Java sample shows how to use the [DescribeCertificateAuthorityAuditReport](https://docs.aws.amazon.com/privateca/latest/APIReference/API_DescribeCertificateAuthorityAuditReport.html) operation.

The operation lists information about a specific audit report that you created by calling the [CreateCertificateAuthorityAuditReport](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthorityAuditReport.html) operation. Audit information is created every time the certificate authority (CA) private key is used. The private key is used when you issue a certificate, sign a CRL, or revoke a certificate. 

```java
package com.amazonaws.samples;

import java.time.Instant;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.DescribeCertificateAuthorityAuditReportRequest;
import software.amazon.awssdk.services.acmpca.model.DescribeCertificateAuthorityAuditReportResponse;

public class DescribeCertificateAuthorityAuditReport {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Create a request object.
         DescribeCertificateAuthorityAuditReportRequest req =
               DescribeCertificateAuthorityAuditReportRequest.builder()
                  // Set the certificate authority ARN.
                  .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
                  // Set the audit report ID.
                  .auditReportId("{{a1b2c3d4-5678-90ab-cdef-EXAMPLE11111}}")
                  .build();

         // Wait until the audit report is created. If the waiter fails or times out,
         // it throws an SdkClientException.
         client.waiter().waitUntilAuditReportCreated(req);

         // Create a result object.
         DescribeCertificateAuthorityAuditReportResponse result = client.describeCertificateAuthorityAuditReport(req);

         String status = result.auditReportStatusAsString();
         String S3Bucket = result.s3BucketName();
         String S3Key = result.s3Key();
         Instant createdAt = result.createdAt();

         System.out.println(status);
         System.out.println(S3Bucket);
         System.out.println(S3Key);
         System.out.println(createdAt);
      } catch (AcmPcaException e) {
         // Display the error message and the request ID. Include the request ID
         // when you contact AWS Support.
         System.err.println(e.awsErrorDetails().errorMessage());
         System.err.println("Request ID: " + e.requestId());
         throw e;
      }
   }
}
```

Your output should be similar to the following:

```
SUCCESS
{{your-audit-report-bucket-name}}
audit-report/{{a4119411-8153-498a-a607-2cb77b858043}}/{{25211c3d-f2fe-479f-b437-fe2b3612bc45}}.json
2026-12-09T18:03:24.077Z
```