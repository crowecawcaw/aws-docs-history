

# Create certificates with custom extensions

The [CustomExtension](https://docs.aws.amazon.com/privateca/latest/APIReference/API_CustomExtension.html) object allows administrators to set custom X.509 extensions in private certificates. Customized certificates must be created using one of the ApiPassthrough templates. For more information about templates, see [AWS Private CA template varieties](template-varieties.md). For more information about using custom extensions, see [Issue private end-entity certificates](PcaIssueCert.md).

To issue a certificate, the examples on this page call a helper class that returns the certificate in the response and retries errors. To compile those examples, add that class to your project. For more information about the class, see [IssueCertificate with retries](JavaApi-IssueCertificateWithRetry.md).

**Topics**
+ [Activate a subordinate CA with the NameConstraints extension](#Sub_CA_NameConstraints)
+ [Issue a certificate with the QC statement extension](#Certificate_QC_statement)

## Activate a subordinate CA with the NameConstraints extension
<a name="Sub_CA_NameConstraints"></a>

```java
package com.amazonaws.samples;

import software.amazon.awssdk.core.SdkBytes;

import java.util.Arrays;
import java.util.Base64;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;

import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.KeyAlgorithm;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;
import software.amazon.awssdk.services.acmpca.model.RevocationConfiguration;
import software.amazon.awssdk.services.acmpca.model.ASN1Subject;
import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.ApiPassthrough;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityConfiguration;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityType;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityRequest;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityResponse;
import software.amazon.awssdk.services.acmpca.model.CrlConfiguration;
import software.amazon.awssdk.services.acmpca.model.CustomExtension;
import software.amazon.awssdk.services.acmpca.model.Extensions;
import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrRequest;
import software.amazon.awssdk.services.acmpca.model.GetCertificateAuthorityCsrResponse;
import software.amazon.awssdk.services.acmpca.model.ImportCertificateAuthorityCertificateRequest;

import org.bouncycastle.asn1.x509.GeneralName;
import org.bouncycastle.asn1.x509.GeneralSubtree;
import org.bouncycastle.asn1.x509.NameConstraints;

import lombok.SneakyThrows;

public class SubordinateCAActivationWithNameConstraints {
   public static void main(String[] args) throws Exception {
      // Place your own Root CA ARN here.
      String rootCAArn = "arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}}";

      // Define a CA subject.
      ASN1Subject subject = ASN1Subject.builder()
          .organization("Example Organization")
          .organizationalUnit("Example")
          .country("US")
          .state("Virginia")
          .locality("Arlington")
          .commonName("SubordinateCA")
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

      // Define a certificate authority type
      CertificateAuthorityType caType = CertificateAuthorityType.SUBORDINATE;

      // ** Execute core code samples for Subordinate CA activation in sequence **
      // Create a client that you can use to make requests. The client uses the default
      // credential provider chain and the default Region provider chain.
      try (AcmPcaClient client = AcmPcaClient.builder().build()) {
         String subordinateCAArn = CreateCertificateAuthority(configCA, crlConfigure, caType, client);
         String csr = GetCertificateAuthorityCsr(subordinateCAArn, client);
         IssueCertificateResponse issueResult = IssueCertificate(rootCAArn, csr, client);
         String subordinateCertificate = issueResult.certificate();
         String certificateChain = issueResult.certificateChain();
         ImportCertificateAuthorityCertificate(subordinateCertificate, certificateChain, subordinateCAArn, client);
      } catch (AcmPcaException e) {
         // Display the error message and the request ID. Include the request ID
         // when you contact AWS Support.
         System.err.println(e.awsErrorDetails().errorMessage());
         System.err.println("Request ID: " + e.requestId());
         throw e;
      }
   }

   private static String CreateCertificateAuthority(CertificateAuthorityConfiguration configCA, CrlConfiguration crlConfigure, CertificateAuthorityType caType, AcmPcaClient client) {
       RevocationConfiguration revokeConfig = RevocationConfiguration.builder()
           .crlConfiguration(crlConfigure)
           .build();

       // Create the request object.
       CreateCertificateAuthorityRequest createCARequest = CreateCertificateAuthorityRequest.builder()
           .certificateAuthorityConfiguration(configCA)
           .revocationConfiguration(revokeConfig)
           .idempotencyToken("123987")
           .certificateAuthorityType(caType)
           .build();

       // Create the private CA.
       CreateCertificateAuthorityResponse createCAResult = client.createCertificateAuthority(createCARequest);

       // Retrieve the ARN of the private CA.
       String subordinateCAArn = createCAResult.certificateAuthorityArn();
       System.out.println("Subordinate CA Arn: " + subordinateCAArn);

       return subordinateCAArn;
   }

   private static String GetCertificateAuthorityCsr(String subordinateCAArn, AcmPcaClient client) {

       // Create the CSR request object and set the CA ARN.
       GetCertificateAuthorityCsrRequest csrRequest = GetCertificateAuthorityCsrRequest.builder()
           .certificateAuthorityArn(subordinateCAArn)
           .build();

       // Wait until the CSR is created. If the waiter fails or times out,
       // it throws an SdkClientException.
       client.waiter().waitUntilCertificateAuthorityCSRCreated(csrRequest);

       // Retrieve the CSR.
       GetCertificateAuthorityCsrResponse csrResult = client.getCertificateAuthorityCsr(csrRequest);

       // Retrieve and display the CSR.
       String csr = csrResult.csr();
       System.out.println("Subordinate CSR:");
       System.out.println(csr);

       return csr;
   }

   private static IssueCertificateResponse IssueCertificate(String rootCAArn, String csr, AcmPcaClient client) throws InterruptedException {

       // Set the validity period for the certificate to be issued.
       Validity validity = Validity.builder()
           .value(100L)
           .type(ValidityPeriodType.DAYS)
           .build();

       // Generate Base64 encoded Nameconstraints extension value
       String base64EncodedExtValue = getNameConstraintExtensionValue();

       // Generate custom extension
       CustomExtension customExtension = CustomExtension.builder()
           .critical(true)
           .objectIdentifier("2.5.29.30") // NameConstraints Extension OID
           .value(base64EncodedExtValue)
           .build();

       // Add custom extension to api-passthrough
       Extensions extensions = Extensions.builder()
           .customExtensions(Arrays.asList(customExtension))
           .build();
       ApiPassthrough apiPassthrough = ApiPassthrough.builder()
           .extensions(extensions)
           .build();

       // Create a certificate request:
       IssueCertificateRequest issueRequest = IssueCertificateRequest.builder()
           // Set the issuing CA ARN.
           .certificateAuthorityArn(rootCAArn)
           // Set the template ARN.
           .templateArn("arn:aws:acm-pca:::template/SubordinateCACertificate_PathLen0_APIPassthrough/V1")
           .csr(SdkBytes.fromUtf8String(csr))
           // Set the signing algorithm.
           .signingAlgorithm(SigningAlgorithm.SHA256_WITHRSA)
           .validity(validity)
           .apiPassthrough(apiPassthrough)
           .build();

       // Issue the certificate. The IssueCertificateWithRetry sample sets ReturnValues to
       // CERTIFICATE, so the response contains the certificate and you don't need to call
       // GetCertificate. It also sets the idempotency token and retries the request.
       IssueCertificateResponse issueResult = IssueCertificateWithRetry.issueCertificate(client, issueRequest);

       // Retrieve and display the certificate ARN.
       String subordinateCertificateArn = issueResult.certificateArn();
       System.out.println("Subordinate Certificate Arn: " + subordinateCertificateArn);

       // Retrieve and display the certificate.
       String subordinateCertificate = issueResult.certificate();
       System.out.println("Subordinate CA Certificate:");
       System.out.println(subordinateCertificate);

       // Retrieve and display the certificate chain. The certificate chain is the
       // issuing CA's certificate and its chain up to the root CA certificate.
       String certificateChain = issueResult.certificateChain();
       System.out.println("Certificate Chain:");
       System.out.println(certificateChain);

       return issueResult;
   }

   @SneakyThrows
   private static String getNameConstraintExtensionValue() {
      // Generate Base64 encoded Nameconstraints extension value
      GeneralSubtree dnsPrivate = new GeneralSubtree(new GeneralName(GeneralName.dNSName, ".private"));
      GeneralSubtree dnsLocal = new GeneralSubtree(new GeneralName(GeneralName.dNSName, ".local"));
      GeneralSubtree dnsCorp = new GeneralSubtree(new GeneralName(GeneralName.dNSName, ".corp"));
      GeneralSubtree dnsSecretCorp = new GeneralSubtree(new GeneralName(GeneralName.dNSName, ".secret.corp"));
      GeneralSubtree dnsExample = new GeneralSubtree(new GeneralName(GeneralName.dNSName, ".example.com"));
      GeneralSubtree[] permittedSubTree = new GeneralSubtree[] { dnsPrivate, dnsLocal, dnsCorp };
      GeneralSubtree[] excludedSubTree = new GeneralSubtree[] { dnsSecretCorp, dnsExample };
      NameConstraints nameConstraints = new NameConstraints(permittedSubTree, excludedSubTree);

      return new String(Base64.getEncoder().encode(nameConstraints.getEncoded()));
   }

   private static void ImportCertificateAuthorityCertificate(String subordinateCertificate, String certificateChain, String subordinateCAArn, AcmPcaClient client) {

       // Create the request object and set the signed certificate, chain and CA ARN.
       ImportCertificateAuthorityCertificateRequest importRequest =
           ImportCertificateAuthorityCertificateRequest.builder()
               .certificate(SdkBytes.fromUtf8String(subordinateCertificate))
               .certificateChain(SdkBytes.fromUtf8String(certificateChain))
               // Set the certificate authority ARN.
               .certificateAuthorityArn(subordinateCAArn)
               .build();

       // Import the certificate.
       client.importCertificateAuthorityCertificate(importRequest);
       System.out.println("Subordinate CA certificate successfully imported.");
       System.out.println("Subordinate CA activated successfully.");
   }
}
```

## Issue a certificate with the QC statement extension
<a name="Certificate_QC_statement"></a>

```java
package com.amazonaws.samples;

import software.amazon.awssdk.core.SdkBytes;

import java.util.Arrays;
import java.util.Base64;

import software.amazon.awssdk.services.acmpca.AcmPcaClient;
import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.ApiPassthrough;
import software.amazon.awssdk.services.acmpca.model.CustomExtension;
import software.amazon.awssdk.services.acmpca.model.Extensions;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateRequest;
import software.amazon.awssdk.services.acmpca.model.IssueCertificateResponse;
import software.amazon.awssdk.services.acmpca.model.SigningAlgorithm;
import software.amazon.awssdk.services.acmpca.model.Validity;
import software.amazon.awssdk.services.acmpca.model.ValidityPeriodType;

import org.bouncycastle.asn1.ASN1EncodableVector;
import org.bouncycastle.asn1.ASN1ObjectIdentifier;
import org.bouncycastle.asn1.DERSequence;
import org.bouncycastle.asn1.DERUTF8String;
import org.bouncycastle.asn1.x509.qualified.ETSIQCObjectIdentifiers;
import org.bouncycastle.asn1.x509.qualified.QCStatement;

import lombok.SneakyThrows;

public class IssueCertificateWithQCStatement {

   @SneakyThrows
   private static String generateQCStatementBase64ExtValue() {
      DERSequence qcTypeSeq = new DERSequence(ETSIQCObjectIdentifiers.id_etsi_qct_web);
      QCStatement qcType = new QCStatement(ETSIQCObjectIdentifiers.id_etsi_qcs_QcType, qcTypeSeq);

      ASN1EncodableVector pspAIVector = new ASN1EncodableVector(2);
      pspAIVector.add(new ASN1ObjectIdentifier("0.4.0.19495.1.3"));
      pspAIVector.add(new DERUTF8String("PSP_AI"));
      DERSequence pspAISeq = new DERSequence(pspAIVector);

      ASN1EncodableVector pspASVector = new ASN1EncodableVector(2);
      pspASVector.add(new ASN1ObjectIdentifier("0.4.0.19495.1.1"));
      pspASVector.add(new DERUTF8String("PSP_AS"));
      DERSequence pspASSeq = new DERSequence(pspASVector);

      ASN1EncodableVector pspPIVector = new ASN1EncodableVector(2);
      pspPIVector.add(new ASN1ObjectIdentifier("0.4.0.19495.1.2"));
      pspPIVector.add(new DERUTF8String("PSP_PI"));
      DERSequence pspPISeq = new DERSequence(pspPIVector);

      ASN1EncodableVector pspICVector = new ASN1EncodableVector(2);
      pspICVector.add(new ASN1ObjectIdentifier("0.4.0.19495.1.4"));
      pspICVector.add(new DERUTF8String("PSP_IC"));
      DERSequence pspICSeq = new DERSequence(pspICVector);

      ASN1EncodableVector pspSeqVector = new ASN1EncodableVector(4);
      pspSeqVector.add(pspPISeq);
      pspSeqVector.add(pspICSeq);
      pspSeqVector.add(pspASSeq);
      pspSeqVector.add(pspAISeq);
      DERSequence pspSeq = new DERSequence(pspSeqVector);

      ASN1EncodableVector pspVector = new ASN1EncodableVector(3);
      pspVector.add(pspSeq);
      pspVector.add(new DERUTF8String("Your Financial Authority"));
      pspVector.add(new DERUTF8String("AB-CD"));
      DERSequence psp = new DERSequence(pspVector);
      QCStatement qcPSP = new QCStatement(new ASN1ObjectIdentifier("0.4.0.19495.2"), psp);

      DERSequence qcSeq = new DERSequence(new QCStatement[] { qcType, qcPSP });

      byte[] qcExtValueInBytes = qcSeq.getEncoded();
      return Base64.getEncoder().encodeToString(qcExtValueInBytes);
   }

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
             .value(30L)
             .type(ValidityPeriodType.DAYS)
             .build();

         // Generate Base64 encoded extension value for QC Statement
         String base64EncodedExtValue = generateQCStatementBase64ExtValue();

         // Generate custom extension
         CustomExtension customExtension = CustomExtension.builder()
             .objectIdentifier("1.3.6.1.5.5.7.1.3") // QC Statement Extension OID
             .value(base64EncodedExtValue)
             .build();

         // Add custom extension to api-passthrough
         Extensions extensions = Extensions.builder()
             .customExtensions(Arrays.asList(customExtension))
             .build();
         ApiPassthrough apiPassthrough = ApiPassthrough.builder()
             .extensions(extensions)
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