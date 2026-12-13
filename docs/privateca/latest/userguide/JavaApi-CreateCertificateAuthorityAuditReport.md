

# CreateCertificateAuthorityAuditReport

The following Java sample shows how to use the [CreateCertificateAuthorityAuditReport](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthorityAuditReport.html) operation.

The operation creates an audit report that lists every time a certificate is issued or revoked. The report is saved in the Amazon S3 bucket that you specify on input. You can generate a new report once every 30 minutes. 

**Note**  
Audit report generation is not supported for certificate authorities that have issued more than 100 million certificates. If you call this operation for such a CA, the service returns a `LimitExceededException`.

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.AuditReportResponseFormat;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityAuditReportRequest;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityAuditReportResponse;

public class CreateCertificateAuthorityAuditReport {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Create a request object and set the certificate authority ARN.
         CreateCertificateAuthorityAuditReportRequest req =
             CreateCertificateAuthorityAuditReportRequest.builder()
                // Set the certificate authority ARN.
                .certificateAuthorityArn("arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}")
                // Specify the S3 bucket name for your report.
                .s3BucketName("{{amzn-s3-demo-bucket}}")
                // Specify the audit response format.
                .auditReportResponseFormat(AuditReportResponseFormat.JSON)
                .build();

         // Create a result object.
         CreateCertificateAuthorityAuditReportResponse result = client.createCertificateAuthorityAuditReport(req);

         String ID = result.auditReportId();
         String S3Key = result.s3Key();

         System.out.println(ID);
         System.out.println(S3Key);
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
{{58904752-7de3-4bdf-ba89-6953e48c3cc7}}
audit-report/{{16075838-061c-4f7a-b54b-49bbc111bcff}}/{{58904752-7de3-4bdf-ba89-6953e48c3cc7}}.json
```