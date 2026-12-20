

# Use audit reports with your private CA

You can create an audit report to list all of the certificates that your private CA has issued or revoked. The report is saved in a new or existing S3 bucket that you specify on input. 

**Audit reports vs. CloudTrail logging**  
AWS Private CA provides two complementary auditing mechanisms:
+ **CloudTrail logging** — Records each API call and signing operation as it occurs. Use CloudTrail for security monitoring, real-time alerting, and investigating specific events. See [Logging AWS Private Certificate Authority API calls using AWS CloudTrail](logging-using-cloudtrail-pca.md).
+ **Audit reports** — Generates a point-in-time snapshot of every certificate your CA has issued or revoked, including validity dates and revocation status. Use audit reports for periodic compliance reviews and certificate inventory.

Both mechanisms are independent. You can use either or both depending on your audit requirements.

**Note**  
Audit report generation is not supported for certificate authorities that have issued more than 100 million certificates.

For information about adding encryption protection to your audit reports, see [Encrypting your audit reports](#audit-report-encryption).

The audit report file has the following path and file name. `amzn-s3-demo-bucket` is the name of your Amazon S3 bucket. `CA_ID` is the unique identifier of an issuing CA. `UUID` is the unique identifier of an audit report. 

```
{{amzn-s3-demo-bucket}}/audit-report/{{CA_ID}}/{{UUID}}.[json|csv]
```

You can generate a new report every 30 minutes and download it from your bucket. The following example shows a report in comma-separated values (CSV) format.

```
awsAccountId,requestedByServicePrincipal,certificateArn,serial,subject,notBefore,notAfter,issuedAt,revokedAt,revocationReason,templateArn
123456789012,,arn:aws:acm-pca:{{region}}:{{account}}:certificate-authority/{{CA_ID}}/certificate/{{certificate_ID}},00:11:22:33:44:55:66:77:88:99:aa:bb:cc:dd:ee:ff,"2.5.4.5=#012345678901,2.5.4.44=#0a1b3c4d,2.5.4.65=#0a1b3c4e5f6a,2.5.4.43=#0a1b3c4d5e,2.5.4.42=#0123456789abcdef0123456789abcdef0123,2.5.4.4=#0123456789abcdef01234567,2.5.4.12=#0a1b3c4d5e,2.5.4.46=#0123456789ab,CN=www.example1.com,OU=Sales,O=Example Company,L=Seattle,ST=Washington,C=US",2020-03-02T21:43:57+0000,2020-04-07T22:43:57+0000,2020-03-02T22:43:58+0000,,UNSPECIFIED,arn:aws:acm-pca:::template/EndEntityCertificate/V1
123456789012,acm.amazonaws.com,arn:aws:acm-pca:{{region}}:{{account}}:certificate-authority/{{CA_ID}}/certificate/{{certificate_ID}},ff:ee:dd:cc:bb:aa:99:88:77:66:55:44:33:22:11:00,"2.5.4.5=#012345678901,2.5.4.44=#0a1b3c4d,2.5.4.65=#0a1b3c4d5e6f,2.5.4.43=#0a1b3c4d5e,2.5.4.42=#0123456789abcdef0123456789abcdef0123,2.5.4.4=#0123456789abcdef01234567,2.5.4.12=#0a1b3c4d5e,2.5.4.46=#0123456789ab,CN=www.example1.com,OU=Sales,O=Example Company,L=Seattle,ST=Washington,C=US",2020-03-02T20:53:39+0000,2020-04-07T21:53:39+0000,2020-03-02T21:53:40+0000,,,arn:aws:acm-pca:::template/EndEntityCertificate/V1
```

The following example shows a JSON-formatted report. 

```json
[
   {
      "awsAccountId":"123456789012",
      "certificateArn":"arn:aws:acm-pca:{{region}}:{{account}}:certificate-authority/{{CA_ID}}/certificate/{{certificate_ID}}",
      "serial":"00:11:22:33:44:55:66:77:88:99:aa:bb:cc:dd:ee:ff",
      "subject":"2.5.4.5=#012345678901,2.5.4.44=#0a1b3c4d,2.5.4.65=#0a1b3c4d5e6f,2.5.4.43=#0a1b3c4d5e,2.5.4.42=#0123456789abcdef0123456789abcdef0123,2.5.4.4=#0123456789abcdef01234567,2.5.4.12=#0a1b3c4d5e,2.5.4.46=#0123456789ab,CN=www.example1.com,OU=Sales,O=Example Company,L=Seattle,ST=Washington,C=US",
      "notBefore":"2020-02-26T18:39:57+0000",
      "notAfter":"2021-02-26T19:39:57+0000",
      "issuedAt":"2020-02-26T19:39:58+0000",
      "revokedAt":"2020-02-26T20:00:36+0000",
      "revocationReason":"UNSPECIFIED",
      "templateArn":"arn:aws:acm-pca:::template/EndEntityCertificate/V1"
   },
   {
      "awsAccountId":"123456789012",
      "requestedByServicePrincipal":"acm.amazonaws.com",
      "certificateArn":"arn:aws:acm-pca:{{region}}:{{account}}:certificate-authority/{{CA_ID}}/certificate/{{certificate_ID}}",
      "serial":"ff:ee:dd:cc:bb:aa:99:88:77:66:55:44:33:22:11:00",
      "subject":"2.5.4.5=#012345678901,2.5.4.44=#0a1b3c4d,2.5.4.65=#0a1b3c4d5e6f,2.5.4.43=#0a1b3c4d5e,2.5.4.42=#0123456789abcdef0123456789abcdef0123,2.5.4.4=#0123456789abcdef01234567,2.5.4.12=#0a1b3c4d5e,2.5.4.46=#0123456789ab,CN=www.example1.com,OU=Sales,O=Example Company,L=Seattle,ST=Washington,C=US",
      "notBefore":"2020-01-22T20:10:49+0000",
      "notAfter":"2021-01-17T21:10:49+0000",
      "issuedAt":"2020-01-22T21:10:49+0000",
      "templateArn":"arn:aws:acm-pca:::template/EndEntityCertificate/V1"
   }
]
```

**Note**  
When AWS Certificate Manager renews a certificate, the private CA audit report populates the `requestedByServicePrincipal` field with `acm.amazonaws.com`. This indicates that the AWS Certificate Manager service called the `IssueCertificate` action of the AWS Private CA API on behalf of a customer to renew the certificate.

## Prepare an Amazon S3 bucket for audit reports
<a name="s3-access"></a>

**Important**  
AWS Private CA doesn't support the use of [Amazon S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html). If you enable Object Lock on your bucket, AWS Private CA isn't able to write audit reports to the bucket.

To store your audit reports, you need to prepare an Amazon S3 bucket. For more information, see [How Do I Create an S3 bucket?](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket.html) 

Your S3 bucket must be secured by a permissions policy that allows AWS Private CA to access and write to the S3 bucket that you specify. Authorized users and service principals require `Put` permission to allow AWS Private CA to place objects in the bucket, and `Get` permission to retrieve them. We recommend that you apply the following policy, which restricts access to both an AWS account and the ARN of a private CA. Alternatively, you can use the [aws:SourceOrgID](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-sourceorgid) condition key to constrain access to a specific organization in AWS Organizations. For more information about bucket policies, see [Bucket policies for Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html).

------
#### [ JSON ]

****  

```json
{
   "Version":"2012-10-17",		 	 	 
   "Statement":[
      {
         "Effect":"Allow",
         "Principal":{
            "Service":"acm-pca.amazonaws.com"
         },
         "Action":[
            "s3:PutObject",
            "s3:PutObjectAcl",
            "s3:GetBucketAcl",
            "s3:GetBucketLocation"
         ],
         "Resource":[
            "arn:aws:s3:::{{amzn-s3-demo-bucket}}/*",
            "arn:aws:s3:::{{amzn-s3-demo-bucket}}"
         ],
         "Condition":{
            "StringEquals":{
               "aws:SourceAccount":"{{111122223333}}",
               "aws:SourceArn":"arn:aws:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{CA_ID}}"
            }
         }
      }
   ]
}
```

------

## Create an audit report
<a name="create-the-report"></a>

You can create an audit report from either the console or the AWS CLI.

**To create an audit report (console)**

1. Sign in to your AWS account and open the AWS Private CA console at [https://console.aws.amazon.com/acm-pca/home](https://console.aws.amazon.com/acm-pca/home).

1. On the **Private certificate authorities** page, choose your private CA from the list.

1. From the **Actions** menu, choose **Generate audit report**.

1. Under **Audit report destination**, for **Create a new S3 bucket?**, choose **Yes** and type a unique bucket name, or choose **No** and choose an existing bucket from the list. 

   If you choose **Yes**, AWS Private CA creates and attaches the default policy to your bucket. The default policy includes an `aws:SourceAccount` condition key, which limits access to a specific AWS account. If you wish to further constrain access, you can add other condition keys to the policy such as in the [preceding example](#s3-access).

   If you choose **No**, you must attach a policy to your bucket before you can generate an audit report. Use the policy pattern described in [Prepare an Amazon S3 bucket for audit reports](#s3-access). For information about attaching a policy, see [Adding a bucket policy using the Amazon S3 console](https://docs.aws.amazon.com/AmazonS3/latest/userguide/add-bucket-policy.html).

1. Under **Output format**, choose **JSON** for JavaScript Object Notation or **CSV** for comma-separated values. 

1. Choose **Generate audit report**.

**To create an audit report (AWS CLI)**

1. If you do not already have an S3 bucket to use, [create one](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket.html).

1. Attach a policy to your bucket. Use the policy pattern described in [Prepare an Amazon S3 bucket for audit reports](#s3-access). For information about attaching a policy, see [Adding a bucket policy using the Amazon S3 console](https://docs.aws.amazon.com/AmazonS3/latest/userguide/add-bucket-policy.html).

1. Use the [create-certificate-authority-audit-report](https://docs.aws.amazon.com/cli/latest/reference/acm-pca/create-certificate-authority-audit-report.html) command to create the audit report and to place it in the prepared S3 bucket.

   ```
   $ aws acm-pca create-certificate-authority-audit-report \
   --certificate-authority-arn arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}} \
   --s3-bucket-name {{amzn-s3-demo-bucket}} \
   --audit-report-response-format JSON
   ```

## Retrieve an audit report
<a name="audit-report-retrieving"></a>

To retrieve an audit report for inspection, use the Amazon S3 console, API, CLI, or SDK. For more information, see [Downloading an object](https://docs.aws.amazon.com/AmazonS3/latest/userguide/download-objects.html) in the *Amazon Simple Storage Service User Guide*.

## Retrieving full certificate details
<a name="audit-report-full-cert-details"></a>

The audit report provides certificate metadata including the serial number, subject distinguished name (DN), validity dates, and revocation status. It does not include the full certificate content such as Subject Alternative Names (SANs), X.509 extensions, or the TBS (to-be-signed) certificate structure.

To retrieve full certificate details, use the [GetCertificate](https://docs.aws.amazon.com/privateca/latest/APIReference/API_GetCertificate.html) API with the certificate ARN from the audit report. You can then parse the returned PEM-encoded certificate to extract any field.

**Example: Retrieve and inspect a certificate from an audit report entry**  


```
aws acm-pca get-certificate \
  --certificate-authority-arn arn:{{aws}}:acm-pca:{{us-east-1}}:{{111122223333}}:certificate-authority/{{11223344-1234-1122-2233-112233445566}} \
  --certificate-arn arn:aws:acm-pca:{{region}}:{{account}}:certificate-authority/{{CA_ID}}/certificate/{{certificate_ID}} \
  --output text --query Certificate | openssl x509 -text -noout
```

This pattern is useful when your audit requires details beyond what the report provides — for example, verifying which SANs or DNS names were issued, or confirming the key algorithm used.

**Important**  
`GetCertificate` requires that the issuing CA still exists. If the CA has been deleted, certificates cannot be retrieved.
For CAs that issue a high volume of short-lived certificates, consider capturing full certificate details at issuance time rather than retrieving them retrospectively.

## Encrypting your audit reports
<a name="audit-report-encryption"></a>

You can optionally configure encryption on the Amazon S3 bucket containing your audit reports. AWS Private CA supports two encryption modes for assets in S3:
+ Automatic server-side encryption with Amazon S3-managed AES-256 keys.
+ Customer managed encryption using AWS Key Management Service and an AWS KMS key configured to your specifications.

**Note**  
AWS Private CA does not support using default KMS keys generated automatically by S3.

The following procedures describe how to set up each of the encryption options.

**To configure automatic encryption**

Complete the following steps to enable S3 server-side encryption.

1. Open the Amazon S3 console at [https://console.aws.amazon.com/s3/](https://console.aws.amazon.com/s3/).

1. In the **Buckets** table, choose the bucket that will hold your AWS Private CA assets.

1. On the page for your bucket, choose the **Properties** tab.

1. Choose the **Default encryption** card.

1. Choose **Enable**.

1. Choose **Amazon S3 key (SSE-S3)**.

1. Choose **Save Changes**.

**To configure custom encryption**

Complete the following steps to enable encryption using a custom key.

1. Open the Amazon S3 console at [https://console.aws.amazon.com/s3/](https://console.aws.amazon.com/s3/).

1. In the **Buckets** table, choose the bucket that will hold your AWS Private CA assets.

1. On the page for your bucket, choose the **Properties** tab.

1. Choose the **Default encryption** card.

1. Choose **Enable**.

1. Choose **AWS Key Management Service key (SSE-KMS)**.

1. Choose either **Choose from your AWS KMS keys** or **Enter AWS KMS key ARN**.

1. Choose **Save Changes**.

1. (Optional) If you do not have a KMS key already, create one using the following AWS CLI [create-key](https://docs.aws.amazon.com/cli/latest/reference/kms/create-key.html) command:

   ```
   $ aws kms create-key
   ```

   The output contains the key ID and Amazon Resource Name (ARN) of the KMS key. The following is an example output:

   ```
   {
       "KeyMetadata": {
           "KeyId": "01234567-89ab-cdef-0123-456789abcdef",
           "Description": "",
           "Enabled": true,
           "KeyUsage": "ENCRYPT_DECRYPT",
           "KeyState": "Enabled",
           "CreationDate": 1478910250.94,
           "Arn": "arn:aws:kms:us-west-2:123456789012:key/01234567-89ab-cdef-0123-456789abcdef",
           "AWSAccountId": "123456789012"
       }
   }
   ```

1. Using the following steps, you give the AWS Private CA service principal permission to use the KMS key. By default, all KMS keys are private; only the resource owner can use a KMS key to encrypt and decrypt data. However, the resource owner can grant permissions to access the KMS key to other users and resources. The service principal must be in the same Region where the KMS key is stored.

   1. First, save the default policy for your KMS key as `policy.json` using the following [get-key-policy](https://docs.aws.amazon.com/cli/latest/reference/kms/get-key-policy.html) command:

      ```
      $ aws kms get-key-policy --key-id {{key-id}} --policy-name default --output text > ./policy.json
      ```

   1. Open the `policy.json` file in a text editor. Select one of the following policy statements and add it to the existing policy.

      If your Amazon S3 bucket key is *enabled*, use the following statement:

      ```json
      {
         "Sid":"Allow ACM-PCA use of the key",
         "Effect":"Allow",
         "Principal":{
            "Service":"acm-pca.amazonaws.com"
         },
         "Action":[
            "kms:GenerateDataKey",
            "kms:Decrypt"
         ],
         "Resource":"*",
         "Condition":{
            "StringLike":{
               "kms:EncryptionContext:aws:s3:arn":"arn:aws:s3:::{{bucket-name}}"
            }
         }
      }
      ```

      If your Amazon S3 bucket key is *disabled*, use the following statement:

      ```json
      {
         "Sid":"Allow ACM-PCA use of the key",
         "Effect":"Allow",
         "Principal":{
            "Service":"acm-pca.amazonaws.com"
         },
         "Action":[
            "kms:GenerateDataKey",
            "kms:Decrypt"
         ],
         "Resource":"*",
         "Condition":{
            "StringLike":{
               "kms:EncryptionContext:aws:s3:arn":[
                  "arn:aws:s3:::{{bucket-name}}/acm-pca-permission-test-key",
                  "arn:aws:s3:::{{bucket-name}}/acm-pca-permission-test-key-private",
                  "arn:aws:s3:::{{bucket-name}}/audit-report/*",
                  "arn:aws:s3:::{{bucket-name}}/crl/*"
               ]
            }
         }
      }
      ```

   1. Finally, apply the updated policy using the following [put-key-policy](https://docs.aws.amazon.com/cli/latest/reference/kms/put-key-policy.html) command:

      ```
      $ aws kms put-key-policy --key-id {{key-id}} --policy-name default --policy file://policy.json
      ```