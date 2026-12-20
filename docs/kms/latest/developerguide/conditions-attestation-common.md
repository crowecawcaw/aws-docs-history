

# Condition keys for all attestation types

The following condition key applies to all attestation types (Nitro Enclaves, Nitro Sandboxes, and NitroTPM):

## kms:RecipientAttestationDocumentAgeInSeconds
<a name="conditions-kms-recipient-attestation-document-age"></a>


| AWS KMS Condition Keys | Condition Type | Value type | API Operations | Policy Type | 
| --- | --- | --- | --- | --- | 
| `kms:RecipientAttestationDocumentAgeInSeconds` | Numeric | Single-valued | `Decrypt`<br />`DeriveSharedSecret`<br />`GenerateDataKey`<br />`GenerateDataKeyPair`<br />`GenerateRandom` | Key policies and IAM policies | 

The `kms:RecipientAttestationDocumentAgeInSeconds` condition key controls access to KMS APIs that accept a `Recipient` parameter, based on the age, in whole seconds, of the signed attestation document in the request.

AWS KMS computes the value as the age of the attestation document by subtracting the attestation document timestamp from the current time at AWS KMS and rounds the result down to the nearest whole second. If the attestation timestamp is slightly in the future due to clock skew, AWS KMS sets the value to zero. AWS KMS rejects attestation documents with a timestamp more than 150 seconds in the future with a `ValidationException`.

AWS KMS rejects attestation documents 300 seconds (5 minutes) or older with a `ValidationException`, regardless of the condition key value. Use this condition key to require a shorter maximum age. You cannot extend the limit beyond 300 seconds. A value of 300 or more adds no restriction.

Because the condition key value is an integer, `NumericLessThan` with a value of `30` admits attestation documents up to 29.999 seconds old; `NumericLessThanEquals` with a value of `30` admits attestation documents up to 30.999 seconds old.

This condition key is populated only when the `Recipient` parameter in the request specifies a valid attestation document for an AWS Nitro Enclave or NitroTPM.

This value is also included in [CloudTrail events](ct-attestation.md) for requests to AWS KMS for Nitro Enclaves and NitroTPM.

The following example key policy statement allows the `data-processing` role to use the KMS key for the [Decrypt](https://docs.aws.amazon.com/kms/latest/APIReference/API_Decrypt.html) operation only when the attestation document is less than 30 seconds old. Because this condition key is not populated unless the request includes a valid attestation document, this statement also blocks the role from calling Decrypt outside an AWS Nitro Enclave or NitroTPM instance.

```json
{
  "Sid" : "Allow Decrypt when attestation is fresh",
  "Effect" : "Allow",
  "Principal" : {
    "AWS" : "arn:aws:iam::111122223333:role/data-processing"
  },
  "Action": "kms:Decrypt",
  "Resource" : "*",
  "Condition": {
    "NumericLessThan": {
      "kms:RecipientAttestationDocumentAgeInSeconds": "30"
    }
  }
}
```

To make the attestation requirement explicit in the policy, add a `Null` check alongside the age condition:

```json
{
  "Sid" : "Require fresh attestation on every request",
  "Effect" : "Allow",
  "Principal" : {
    "AWS" : "arn:aws:iam::111122223333:role/data-processing"
  },
  "Action": "kms:Decrypt",
  "Resource" : "*",
  "Condition": {
    "Null": {
      "kms:RecipientAttestationDocumentAgeInSeconds": "false"
    },
    "NumericLessThan": {
      "kms:RecipientAttestationDocumentAgeInSeconds": "30"
    }
  }
}
```