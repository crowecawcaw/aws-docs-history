

# Create CAs and certificates with custom subject names

The [CustomAttribute](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CustomAttribute.html) object allows administrators to pass custom object identifiers (OIDs) to private CAs and certificates. Custom OIDs can be used to create specialized subject-name hierarchies that reflect the structure and needs of your organization. Customized certificates must be created using one of the `ApiPassthrough` templates. For more information about templates, see [AWS Private CA template varieties](template-varieties.md). For more information about using custom attrributes, see [Issue private end-entity certificates](PcaIssueCert.md) and [Create a private CA in AWS Private CA](create-CA.md).

You cannot use `StandardAttributes` in conjunction with `CustomAttributes`. However, you can pass standard OIDs as part of a `CustomAttributes`. The default subject name OIDs are listed in the following table:


| Subject name | Object ID | 
| --- | --- | 
| Country | 2.5.4.6 | 
| CommonName | 2.5.4.3 | 
| DistinguishedNameQualifier | 2.5.4.46 | 
| GenerationQualifier | 2.5.4.44 | 
| GivenName | 2.5.4.42 | 
| Initials | 2.5.4.43 | 
| Locality | 2.5.4.7 | 
| Organization | 2.5.4.10 | 
| OrganizationalUnit | 2.5.4.11 | 
| Pseudonym | 2.5.4.65 | 
| SerialNumber | 2.5.4.5 | 
| State | 2.5.4.8 | 
| Surname | 2.5.4.4 | 
| Title | 2.5.4.12 | 

To issue a certificate, the examples on this page call a helper class that returns the certificate in the response and retries errors. To compile those examples, add that class to your project. For more information about the class, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md).

**Topics**
+ [Create CA with CustomAttribute](#CA_CustomAttribute)
+ [Issue a certificate with CustomAttribute](#Certificate_CustomAttribute)

## Create CA with CustomAttribute
<a name="CA_CustomAttribute"></a>

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.ASN1Subject;
import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityConfiguration;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityType;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityResponse;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityRequest;
import software.amazon.awssdk.services.acmpca.model.CrlConfiguration;
import software.amazon.awssdk.services.acmpca.model.CustomAttribute;
import software.amazon.awssdk.services.acmpca.model.KeyAlgorithm;
import software.amazon.awssdk.services.acmpca.model.RevocationConfiguration;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;
import software.amazon.awssdk.services.acmpca.model.Tag;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;


public class CreateCertificateAuthorityWithCustomAttributes {

    public static void main(String[] args) throws Exception {

        // Create a client that you can use to make requests. The client uses the default
        // credential provider chain and the default Region provider chain.
        try (AcmPcaClient client = AcmPcaClient.builder().build()) {

            // Define custom attributes
            List<CustomAttribute> customAttributes = Arrays.asList(
                CustomAttribute.builder()
                    .objectIdentifier("2.5.4.6") // Country
                    .value("US")
                    .build(),
                CustomAttribute.builder()
                    .objectIdentifier("2.5.4.3") // CommonName
                    .value("CommonName")
                    .build(),
                CustomAttribute.builder()
                    .objectIdentifier("1.3.6.1.4.1") // CustomOID
                    .value("ABCDEFG")
                    .build(),
                CustomAttribute.builder()
                    .objectIdentifier("1.3.6.1.4.1") // CustomOID
                    .value("BCDEFGH")
                    .build()
            );

            // Define a CA subject.
            ASN1Subject subject = ASN1Subject.builder()
                .customAttributes(customAttributes)
                .build();

            // Define the CA configuration.
            CertificateAuthorityConfiguration configCA = CertificateAuthorityConfiguration.builder()
                .keyAlgorithm(KeyAlgorithm.RSA_2048)
                .signingAlgorithm(SigningAlgorithm.SHA256_WITHRSA)
                .subject(subject)
                .build();

            // Define a certificate revocation list configuration.
            CrlConfiguration crlConfigure = CrlConfiguration.builder()
                .enabled(true)
                .expirationInDays(365)
                .customCname(null)
                .s3BucketName("amzn-s3-demo-bucket")
                .build();

            RevocationConfiguration revokeConfig = RevocationConfiguration.builder()
                .crlConfiguration(crlConfigure)
                .build();

            // Define a certificate authority type: ROOT or SUBORDINATE
            CertificateAuthorityType caType = CertificateAuthorityType.SUBORDINATE;

            // Create a tag - method 1
            Tag.Builder tagBuilder = Tag.builder();
            tagBuilder.key("PrivateCA");
            tagBuilder.value("Sample");
            Tag tag1 = tagBuilder.build();

            // Create a tag - method 2
            Tag tag2 = Tag.builder()
                .key("Purpose")
                .value("WebServices")
                .build();

            // Add the tags to a collection.
            ArrayList<Tag> tags = new ArrayList<Tag>();
            tags.add(tag1);
            tags.add(tag2);

            // Create the request object.
            CreateCertificateAuthorityRequest req = CreateCertificateAuthorityRequest.builder()
                .certificateAuthorityConfiguration(configCA)
                .revocationConfiguration(revokeConfig)
                .idempotencyToken("123987")
                .certificateAuthorityType(caType)
                .tags(tags)
                .build();


            // Create the private CA.
            CreateCertificateAuthorityResponse result = client.createCertificateAuthority(req);

            // Retrieve the ARN of the private CA.
            String arn = result.certificateAuthorityArn();
            System.out.println(arn);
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

## Issue a certificate with CustomAttribute
<a name="Certificate_CustomAttribute"></a>

```java
package com.amazonaws.samples;

import software.amazon.awssdk.core.SdkBytes;

import java.util.Arrays;
import java.util.List;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;
import software.amazon.awssdk.services.acmpca.model.ASN1Subject;
import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.ApiPassthrough;
import software.amazon.awssdk.services.acmpca.model.CustomAttribute;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

public class IssueCertificateWithCustomAttributes {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Specify the certificate signing request (CSR) for the certificate to be signed and issued.
         String strCSR =
         "-----BEGIN CERTIFICATE REQUEST-----\n" +
         "base64-encoded CSR\n" +
         "-----END CERTIFICATE REQUEST-----\n";

         // Set the validity period for the certificate to be issued.
         Validity validity = Validity.builder()
             .value(100L)
             .type(ValidityPeriodType.DAYS)
             .build();

         // Define custom attributes
         List<CustomAttribute> customAttributes = Arrays.asList(
            CustomAttribute.builder()
                  .objectIdentifier("2.5.4.6") // Country
                  .value("US")
                  .build(),
            CustomAttribute.builder()
                  .objectIdentifier("2.5.4.3") // CommonName
                  .value("CommonName")
                  .build(),
            CustomAttribute.builder()
                  .objectIdentifier("1.3.6.1.4.1") // CustomOID
                  .value("ABCDEFG")
                  .build(),
            CustomAttribute.builder()
                  .objectIdentifier("1.3.6.1.4.1") // CustomOID
                  .value("BCDEFGH")
                  .build()
         );

         // Define certificate subject.
         ASN1Subject subject = ASN1Subject.builder()
             .customAttributes(customAttributes)
             .build();

         // Add subject to api-passthrough
         ApiPassthrough apiPassthrough = ApiPassthrough.builder()
             .subject(subject)
             .build();

         // Create a certificate request:
         IssueCertificateRequest req = IssueCertificateRequest.builder()
             // Set the CA ARN.
             .certificateAuthorityArn("arn:aws:acm-pca:region:account:" +
               "certificate-authority/12345678-1234-1234-1234-123456789012")
             .csr(SdkBytes.fromUtf8String(strCSR))
             // Specify the template for the issued certificate.
             .templateArn("arn:aws:acm-pca:::template/EndEntityCertificate_APIPassthrough/V1")
             // Set the signing algorithm.
             .signingAlgorithm(SigningAlgorithm.SHA256_WITHRSA)
             .validity(validity)
             .apiPassthrough(apiPassthrough)
             .build();

         // Issue the certificate. The IssueCertificateWithRetry sample sets ReturnValues to
         // CERTIFICATE, so the response contains the certificate and you don't need to call
         // GetCertificate. It also sets the idempotency token and retries the request.
         IssueCertificateResponse result = IssueCertificateWithRetry.issueCertificate(client, req);

         // Retrieve and display the certificate ARN.
         String arn = result.certificateArn();
         System.out.println(arn);

         // Retrieve and display the certificate and the certificate chain.
         String certificate = result.certificate();
         System.out.println(certificate);

         String certificateChain = result.certificateChain();
         System.out.println(certificateChain);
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