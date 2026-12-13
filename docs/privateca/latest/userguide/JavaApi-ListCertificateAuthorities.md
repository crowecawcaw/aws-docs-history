

# ListCertificateAuthorities

The following Java sample shows how to use the [ListCertificateAuthorities](https://docs.aws.amazon.com/privateca/latest/APIReference/API_ListCertificateAuthorities.html) operation.

This operation lists the private certificate authorities (CAs) that you created using the [CreateCertificateAuthority](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CreateCertificateAuthority.html) operation.

```java
package com.amazonaws.samples;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.ListCertificateAuthoritiesRequest;
import software.amazon.awssdk.services.acmpca.model.ListCertificateAuthoritiesResponse;

public class ListCertificateAuthorities {

   public static void main(String[] args) throws Exception {

      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {

         // Create the request object.
         ListCertificateAuthoritiesRequest req = ListCertificateAuthoritiesRequest.builder()
             // Return at most 10 CAs in each response.
             .maxResults(10)
             .build();

         // Retrieve a list of your CAs.
         ListCertificateAuthoritiesResponse result = client.listCertificateAuthorities(req);

         // Display the CA list.
         System.out.println(result.certificateAuthorities());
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

If you have any certificate authorities to list, your output should be similar to the following:

```
[CertificateAuthority(Arn=arn:aws:acm-pca:{{region}}:{{account}}:certificate-authority/{{12345678-1234-1234-1234-123456789012}}, OwnerAccount={{account}}, CreatedAt=2026-12-09T17:59:43.186Z, LastStateChangeAt=2026-12-09T17:59:46.750Z, Type=SUBORDINATE, Serial={{serial_number}}, Status=ACTIVE, NotBefore=2026-12-09T16:59:46Z, NotAfter=2028-12-08T17:59:46Z, CertificateAuthorityConfiguration=CertificateAuthorityConfiguration(KeyAlgorithm=RSA_2048, SigningAlgorithm=SHA256WITHRSA, Subject=ASN1Subject(Country=US, Organization=Example Organization, OrganizationalUnit=Example, State=Virginia, CommonName=www.example.com, Locality=Arlington)), RevocationConfiguration=RevocationConfiguration(CrlConfiguration=CrlConfiguration(Enabled=false), OcspConfiguration=OcspConfiguration(Enabled=false)), KeyStorageSecurityStandard=FIPS_140_2_LEVEL_3_OR_HIGHER, UsageMode=GENERAL_PURPOSE),
CertificateAuthority(Arn=arn:aws:acm-pca:{{region}}:{{account}}:certificate-authority/{{12345678-1234-1234-1234-123456789012}}, OwnerAccount={{account}}, CreatedAt=2026-12-09T18:00:05.995Z, LastStateChangeAt=2026-12-09T18:00:06.740Z, Type=SUBORDINATE, Status=PENDING_CERTIFICATE, CertificateAuthorityConfiguration=CertificateAuthorityConfiguration(KeyAlgorithm=RSA_2048, SigningAlgorithm=SHA256WITHRSA, Subject=ASN1Subject(Country=US, Organization=Example Organization, OrganizationalUnit=Example, State=Virginia, CommonName=www.example.com, Locality=Arlington)), RevocationConfiguration=RevocationConfiguration(CrlConfiguration=CrlConfiguration(Enabled=false), OcspConfiguration=OcspConfiguration(Enabled=false)), KeyStorageSecurityStandard=FIPS_140_2_LEVEL_3_OR_HIGHER, UsageMode=GENERAL_PURPOSE)]
```