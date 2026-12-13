

# CreateCertificateAuthority

The following Java sample shows how to use the [CreateCerticateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthority.html) operation.

The operation creates a private subordinate certificate authority (CA). You must specify the CA configuration, the revocation configuration, the CA type, and an optional idempotency token.

The CA configuration specifies the following:
+ The name of the algorithm and key size to be used to create the CA private key
+ The type of signing algorithm that the CA uses to sign its own Certificate Signing Request, CRLs, and OCSP responses
+ X.500 subject information

The CRL configuration specifies the following:
+ The CRL expiration period in days (the validity period of the CRL)
+ The Amazon S3 bucket that will contain the CRL
+ A CNAME alias for the S3 bucket that is included in certificates issued by the CA

If successful, this function returns the Amazon Resource Name (ARN) of the CA. 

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
import software.amazon.awssdk.services.acmpca.model.KeyAlgorithm;
import software.amazon.awssdk.services.acmpca.model.RevocationConfiguration;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;
import software.amazon.awssdk.services.acmpca.model.Tag;

import java.util.ArrayList;


public class CreateCertificateAuthority {

    public static void main(String[] args) throws Exception {

        // Create a client that you can use to make requests. The client uses the default
        // credential provider chain and the default Region provider chain.
        try (AcmPcaClient client = AcmPcaClient.builder().build()) {

            // Define a CA subject.
            ASN1Subject subject = ASN1Subject.builder()
                .organization("{{Example Organization}}")
                .organizationalUnit("{{Example}}")
                .country("{{US}}")
                .state("{{Virginia}}")
                .locality("{{Arlington}}")
                .commonName("{{www.example.com}}")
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
                .s3BucketName("{{amzn-s3-demo-bucket}}")
                .build();

            RevocationConfiguration revokeConfig = RevocationConfiguration.builder()
                .crlConfiguration(crlConfigure)
                .build();

            // Define a certificate authority type: ROOT or SUBORDINATE
            CertificateAuthorityType CAtype = CertificateAuthorityType.SUBORDINATE;

            // Create a tag - method 1
            Tag.Builder tagBuilder = Tag.builder();
            tagBuilder.key("{{PrivateCA}}");
            tagBuilder.value("{{Sample}}");
            Tag tag1 = tagBuilder.build();

            // Create a tag - method 2
            Tag tag2 = Tag.builder()
                .key("{{Purpose}}")
                .value("{{WebServices}}")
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
                .certificateAuthorityType(CAtype)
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

Your output should be similar to the following:

```
arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}
```