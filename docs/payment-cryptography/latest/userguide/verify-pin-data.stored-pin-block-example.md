

# Validate a PIN against a previously stored encrypted PIN block

PIN comparison checks the PIN itself, which simplifies PIN reveal, variable PIN lengths, card reissuance, and EMV offline PIN workflows. Visa PVV stores a one-way value, and IBM 3624 stores an offset that can be reversed only with the verification key. The right choice depends on each issuer's security, compliance, and operational needs. 

In this example, you validate a cardholder-provided PIN against an encrypted PIN block that you stored earlier, such as when the cardholder set the PIN. AWS Payment Cryptography decrypts both PIN blocks inside the HSM and compares the PINs. Neither PIN is exposed in clear text. If the PINs match, the API returns an HTTP/200 response. If they do not match, it returns a `VerificationFailedException` with the reason `INVALID_PIN`. 

The request uses these values:

`--encrypted-pin-block` and `--pin-block-format`  
The incoming PIN block, such as the one from the terminal, and its format.

`--encryption-key-identifier`  
The key that encrypts the incoming PIN block.

`--verification-attributes StoredPinBlock`  
The stored PIN block in `EncryptedPinBlock` and its format in `PinBlockFormat`.

`--verification-key-identifier`  
The key that encrypts the stored PIN block.

`--primary-account-number`  
The primary account number ([PAN](terminology.md#terms.pan)) that both PIN blocks are bound to. The PAN is required for this method, for every PIN block format, and must be 12 to 19 digits.

 Both keys must be PIN encryption keys (`TR31_P0_PIN_ENCRYPTION_KEY`) with the key modes of use `Decrypt` and `Unwrap`. The keys can also allow both `Encrypt` and `Wrap`. Keys with `NoRestrictions` aren't accepted for this method. You can use the same key for both PIN blocks, or two different keys. If either key has another key usage, such as a base derivation key (`TR31_B0_BASE_DERIVATION_KEY`), the API returns a `ValidationException` that says the key usage is invalid for the operation. Use a supported format for each PIN block, under a key of the matching algorithm: 
+ `ISO_FORMAT_0` and `ISO_FORMAT_3` PIN blocks must be encrypted under a TDES key (`TDES_2KEY` or `TDES_3KEY`).
+ `ISO_FORMAT_4` PIN blocks must be encrypted under an AES key (`AES_128`, `AES_192`, or `AES_256`).

 The incoming and stored PIN blocks don't need to use the same format. You can compare any pair of these formats, for example an incoming `ISO_FORMAT_0` PIN block against a stored `ISO_FORMAT_4` PIN block. `ISO_FORMAT_1` is not supported for this method, and you can't use DUKPT for either PIN block. For the keys that the other `VerifyPinData` methods accept, see [Valid keys for cryptographic operations](crypto-ops-validkeys-ops.md). 

 For format 0 and 3 PIN blocks, when the PAN is exactly 12 digits long, AWS Payment Cryptography assumes that the PAN doesn't include a check digit, and uses all 12 digits. Format 4 uses the full PAN (see [PIN Block](terminology.md#terms.pinblock)). This applies when you compare two format 0 or 3 PIN blocks. 

 When the PAN is 12 digits and you compare an `ISO_FORMAT_4` PIN block with an `ISO_FORMAT_0` or `ISO_FORMAT_3` PIN block, AWS Payment Cryptography takes the format 0 or 3 PAN digits from the full PAN as ISO 9564-1 specifies. For this comparison, specify the 12-digit PAN in the request. Build the format 0 or 3 PIN block from a 0 followed by the first 11 digits of the PAN. PANs of 13 to 19 digits aren't affected. 

 If the format 0 or 3 PIN block was built from all 12 digits instead, the result isn't reliable. The comparison usually fails, even when the PINs match, with a PIN verification failure: a `VerificationFailedException` with the reason `INVALID_PIN`. For some PANs, a PIN other than the one in the PIN block can verify. Don't compare such PIN blocks. 

 If either PIN block can't be decrypted to a valid PIN block of its format for the given PAN, the API returns the same `VerificationFailedException` with the reason `INVALID_PIN` as for PINs that don't match. Common causes are a PIN block encrypted under a different key than the one in the request, or a `PinBlockFormat` that doesn't match the PIN block. A PIN block whose length doesn't match its `PinBlockFormat` returns a `ValidationException`. 

**Example**  
In the following example, replace the values of `--verification-key-identifier`, `--encryption-key-identifier`, `--primary-account-number`, `--encrypted-pin-block`, and `EncryptedPinBlock` with your own values. The example uses the sample PAN {{9999179999900013}}.  
The following AWS CLI command compares an incoming `ISO_FORMAT_0` PIN block with a stored `ISO_FORMAT_4` PIN block. The incoming PIN block is encrypted under a TDES PIN encryption key, and the stored PIN block under an AES PIN encryption key.  

```
$ aws payment-cryptography-data verify-pin-data \
    --verification-key-identifier {{arn:aws:payment-cryptography:us-east-2:111122223333:key/c4fq2nhbyk7wmx5s}} \
    --encryption-key-identifier {{arn:aws:payment-cryptography:us-east-2:111122223333:key/ivi5ksfsuplneuyt}} \
    --primary-account-number {{9999179999900013}} \
    --pin-block-format ISO_FORMAT_0 \
    --encrypted-pin-block {{AC17DC148BDA645E}} \
    --verification-attributes StoredPinBlock="{EncryptedPinBlock={{A1B2C3D4E5F60718293A4B5C6D7E8F90}},PinBlockFormat=ISO_FORMAT_4}"
```
If the PINs match, the response contains the ARN and key check value of each key:  

```
{
    "VerificationKeyArn": "arn:aws:payment-cryptography:us-east-2:111122223333:key/c4fq2nhbyk7wmx5s",
    "VerificationKeyCheckValue": "5B8E21",
    "EncryptionKeyArn": "arn:aws:payment-cryptography:us-east-2:111122223333:key/ivi5ksfsuplneuyt",
    "EncryptionKeyCheckValue": "7CC9E2"
}
```