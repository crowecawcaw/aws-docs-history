

# Valid keys for cryptographic operations

You can use certain keys only for certain operations. Additionally, some operations might limit the key modes of use for keys. See the following table for allowed combinations. 

**Note**  
Certain combinations, although permitted, might create unusable situations such as generating CVV codes `(generate)` but then being unable to verify them `(verify)`. 

**Topics**
+ [GenerateCardValidationData](#w2aac15c31b9)
+ [VerifyCardValidationData](#w2aac15c31c11)
+ [GeneratePinData (for VISA/ABA schemes)](#w2aac15c31c15)
+ [GeneratePinData (for `IBM3624`)](#w2aac15c31c17)
+ [VerifyPinData (for VISA/ABA schemes)](#w2aac15c31c21)
+ [VerifyPinData (for `IBM3624`)](#w2aac15c31c23)
+ [Decrypt Data](#w2aac15c31c27)
+ [Encrypt Data](#w2aac15c31c33)
+ [ReEncryptData](#w2aac15c31c39)
+ [Translate Pin Data](#w2aac15c31c45)
+ [TranslateKeyMaterial](#w2aac15c31c49)
+ [Generate/Verify MAC](#crypto-ops-validkeys.generatemac)
+ [GenerateMacEmvPinChange](#crypto-ops-validkeys.generatemacemvpinchange)
+ [GenerateAuthRequestCryptogram](#w2aac15c31c63)
+ [VerifyAuthRequestCryptogram](#w2aac15c31c67)
+ [Import/Export Key](#crypto-ops-validkeys.importexport)
+ [GenerateAs2805KekValidation](#w2aac15c31c73)
+ [Unused key types](#w2aac15c31c77)

## GenerateCardValidationData
<a name="w2aac15c31b9"></a>


| API Endpoint | Cryptographic Operation or Algorithm | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | --- | 
| GenerateCardValidationData |  +  AMEX\_CARD\_SECURITY\_CODE\_VERSION\_1 <br />+  AMEX\_CARD\_SECURITY\_CODE\_VERSION\_2   | TR31\_C0\_CARD\_VERIFICATION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY    | { Generate = true },{ Generate = true, Verify = true } | 
| GenerateCardValidationData |  +  CARD\_VERIFICATION\_VALUE\_1 <br />+  CARD\_VERIFICATION\_VALUE\_2   | TR31\_C0\_CARD\_VERIFICATION\_KEY |  +   TDES\_2KEY    | { Generate = true },{ Generate = true, Verify = true } | 
| GenerateCardValidationData |  +  CARDHOLDER\_AUTHENTICATION\_VERIFICATION\_VALUE   | TR31\_E6\_EMV\_MKEY\_OTHER |  +   TDES\_2KEY    | { DeriveKey = true } | 
| GenerateCardValidationData |  +  DYNAMIC\_CARD\_VERIFICATION\_CODE   | TR31\_E4\_EMV\_MKEY\_DYNAMIC\_NUMBERS |  +   TDES\_2KEY    | { DeriveKey = true } | 
| GenerateCardValidationData |  +  DYNAMIC\_CARD\_VERIFICATION\_VALUE   | TR31\_E6\_EMV\_MKEY\_OTHER |  +   TDES\_2KEY    | { DeriveKey = true } | 

## VerifyCardValidationData
<a name="w2aac15c31c11"></a>


| Cryptographic Operation or Algorithm | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
|  +  AMEX\_CARD\_SECURITY\_CODE\_VERSION\_1 <br />+  AMEX\_CARD\_SECURITY\_CODE\_VERSION\_2   | TR31\_C0\_CARD\_VERIFICATION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY    | { Generate = true },{ Generate = true, Verify = true } | 
|  +  CARD\_VERIFICATION\_VALUE\_1 <br />+  CARD\_VERIFICATION\_VALUE\_2   | TR31\_C0\_CARD\_VERIFICATION\_KEY |  +   TDES\_2KEY    | { Generate = true },{ Generate = true, Verify = true } | 
|  +  CARDHOLDER\_AUTHENTICATION\_VERIFICATION\_VALUE   | TR31\_E6\_EMV\_MKEY\_OTHER |  +   TDES\_2KEY    | { DeriveKey = true } | 
|  +  DYNAMIC\_CARD\_VERIFICATION\_CODE   | TR31\_E4\_EMV\_MKEY\_DYNAMIC\_NUMBERS |  +   TDES\_2KEY    | { DeriveKey = true } | 
|  +  DYNAMIC\_CARD\_VERIFICATION\_VALUE   | TR31\_E6\_EMV\_MKEY\_OTHER |  +   TDES\_2KEY    | { DeriveKey = true } | 

## GeneratePinData (for VISA/ABA schemes)
<a name="w2aac15c31c15"></a>

`VISA_PIN or VISA_PIN_VERIFICATION_VALUE`


| Key Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| PIN Encryption Key ISO\_FORMAT\_4 requires an AES PIN Encryption Key, because ISO\_FORMAT\_4 is the AES PIN block format. PIN block formats 0, 1, and 3 use a TDES PIN Encryption Key.  | TR31\_P0\_PIN\_ENCRYPTION\_KEY | For ISO\_FORMAT\_4<br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256  <br />For other PIN block formats<br />+   TDES\_2KEY  <br />+   TDES\_3KEY   |  +  { Encrypt = true, Wrap = true } <br />+  { Decrypt = true, Unwrap = true } <br />+  { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true } <br />+  { NoRestrictions = true }  | 
| ECDH key agreement key When you share the PIN block encryption key through ECDH key agreement, the key is an ECC key. The ECDH-derived key has key usage TR31\_P0\_PIN\_ENCRYPTION\_KEY, and its algorithm comes from EcdhDerivationAttributes.KeyAlgorithm, not from the ECC key.  | TR31\_K3\_ASYMMETRIC\_KEY\_FOR\_KEY\_AGREEMENT |  +  ECC\_NIST\_P256 <br />+  ECC\_NIST\_P384 <br />+  ECC\_NIST\_P521   |  +  { DeriveKey = true }  | 
| PIN Generation Key You can create an AES key for the TR31\_V2\_VISA\_PIN\_VERIFICATION\_KEY key usage, but the service cannot use an AES key for this usage at this time. Use a TDES key.  | TR31\_V2\_VISA\_PIN\_VERIFICATION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY    |  +  { Generate = true } <br />+  { Generate = true, Verify = true }  | 

## GeneratePinData (for `IBM3624`)
<a name="w2aac15c31c17"></a>

`IBM3624_PIN_OFFSET,IBM3624_NATURAL_PIN,IBM3624_RANDOM_PIN, IBM3624_PIN_FROM_OFFSET`


| Key Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| PIN Encryption Key ISO\_FORMAT\_4 requires an AES PIN Encryption Key, because ISO\_FORMAT\_4 is the AES PIN block format. PIN block formats 0, 1, and 3 use a TDES PIN Encryption Key.  | TR31\_P0\_PIN\_ENCRYPTION\_KEY | For ISO\_FORMAT\_4<br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256  <br />For other PIN block formats<br />+   TDES\_2KEY  <br />+   TDES\_3KEY   | For IBM3624\_NATURAL\_PIN, IBM3624\_RANDOM\_PIN, IBM3624\_PIN\_FROM\_OFFSET<br />+  { Encrypt = true, Wrap = true } <br />+  { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true } <br />+  { NoRestrictions = true } <br />For IBM3624\_PIN\_OFFSET<br />+  { Encrypt = true, Unwrap = true } <br />+  { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true } <br />+  { NoRestrictions = true }  | 
| ECDH key agreement key When you share the PIN block encryption key through ECDH key agreement, the key is an ECC key. The ECDH-derived key has key usage TR31\_P0\_PIN\_ENCRYPTION\_KEY, and its algorithm comes from EcdhDerivationAttributes.KeyAlgorithm, not from the ECC key.  | TR31\_K3\_ASYMMETRIC\_KEY\_FOR\_KEY\_AGREEMENT |  +  ECC\_NIST\_P256 <br />+  ECC\_NIST\_P384 <br />+  ECC\_NIST\_P521   |  +  { DeriveKey = true }  | 
| PIN Generation Key You can create an AES key for the TR31\_V1\_IBM3624\_PIN\_VERIFICATION\_KEY key usage, but the service cannot use an AES key for this usage at this time. Use a TDES key.  | TR31\_V1\_IBM3624\_PIN\_VERIFICATION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY    |  +  { Generate = true } <br />+  { Generate = true, Verify = true }  | 

## VerifyPinData (for VISA/ABA schemes)
<a name="w2aac15c31c21"></a>

`VISA_PIN`


| Key Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| PIN Encryption Key ISO\_FORMAT\_4 requires an AES PIN Encryption Key, because ISO\_FORMAT\_4 is the AES PIN block format. PIN block formats 0, 1, and 3 use a TDES PIN Encryption Key.  | TR31\_P0\_PIN\_ENCRYPTION\_KEY | For ISO\_FORMAT\_4<br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256  <br />For other PIN block formats<br />+   TDES\_2KEY  <br />+   TDES\_3KEY   |  +  { Decrypt = true, Unwrap = true } <br />+  { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true } <br />+  { NoRestrictions = true }  | 
| ECDH key agreement key When you share the PIN block encryption key through ECDH key agreement, the key is an ECC key. The ECDH-derived key has key usage TR31\_P0\_PIN\_ENCRYPTION\_KEY, and its algorithm comes from EcdhDerivationAttributes.KeyAlgorithm, not from the ECC key.  | TR31\_K3\_ASYMMETRIC\_KEY\_FOR\_KEY\_AGREEMENT |  +  ECC\_NIST\_P256 <br />+  ECC\_NIST\_P384 <br />+  ECC\_NIST\_P521   |  +  { DeriveKey = true }  | 
| PIN Verification Key You can create an AES key for the TR31\_V2\_VISA\_PIN\_VERIFICATION\_KEY key usage, but the service cannot use an AES key for this usage at this time. Use a TDES key.  | TR31\_V2\_VISA\_PIN\_VERIFICATION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY    |  +  { Verify = true } <br />+  { Generate = true, Verify = true }  | 

## VerifyPinData (for `IBM3624`)
<a name="w2aac15c31c23"></a>

`IBM3624_PIN_OFFSET,IBM3624_NATURAL_PIN,IBM3624_RANDOM_PIN, IBM3624_PIN_FROM_OFFSET`


| Key Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| PIN Encryption Key ISO\_FORMAT\_4 requires an AES PIN Encryption Key, because ISO\_FORMAT\_4 is the AES PIN block format. PIN block formats 0, 1, and 3 use a TDES PIN Encryption Key.  | TR31\_P0\_PIN\_ENCRYPTION\_KEY | For ISO\_FORMAT\_4<br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256  <br />For other PIN block formats<br />+   TDES\_2KEY  <br />+   TDES\_3KEY   | For IBM3624\_NATURAL\_PIN, IBM3624\_RANDOM\_PIN, IBM3624\_PIN\_FROM\_OFFSET<br />+  { Decrypt = true, Unwrap = true } <br />+  { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true } <br />+  { NoRestrictions = true }  | 
| ECDH key agreement key When you share the PIN block encryption key through ECDH key agreement, the key is an ECC key. The ECDH-derived key has key usage TR31\_P0\_PIN\_ENCRYPTION\_KEY, and its algorithm comes from EcdhDerivationAttributes.KeyAlgorithm, not from the ECC key.  | TR31\_K3\_ASYMMETRIC\_KEY\_FOR\_KEY\_AGREEMENT |  +  ECC\_NIST\_P256 <br />+  ECC\_NIST\_P384 <br />+  ECC\_NIST\_P521   |  +  { DeriveKey = true }  | 
| Base Derivation Key (DUKPT) Use a Base Derivation Key with DukptAttributes when the PIN block uses DUKPT encryption. A TDES\_2KEY key applies to ISO\_FORMAT\_0 and ISO\_FORMAT\_3. An AES key applies to ISO\_FORMAT\_4.  | TR31\_B0\_BASE\_DERIVATION\_KEY |  +   TDES\_2KEY  <br />+  AES\_128 <br />+  AES\_192 <br />+  AES\_256   |  +  { DeriveKey = true } <br />+  { NoRestrictions = true }  | 
| PIN Verification Key You can create an AES key for the TR31\_V1\_IBM3624\_PIN\_VERIFICATION\_KEY key usage, but the service cannot use an AES key for this usage at this time. Use a TDES key.  | TR31\_V1\_IBM3624\_PIN\_VERIFICATION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY    |  +  { Verify = true } <br />+  { Generate = true, Verify = true }  | 

## Decrypt Data
<a name="w2aac15c31c27"></a>


| Key Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| DUKPT | TR31\_B0\_BASE\_DERIVATION\_KEY |  +   TDES\_2KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  { DeriveKey = true }  <br />+  { NoRestrictions = true }  | 
| EMV | TR31\_E1\_EMV\_MKEY\_CONFIDENTIALITY<br />TR31\_E6\_EMV\_MKEY\_OTHER |  +   TDES\_2KEY    |  +  { DeriveKey = true }    | 
| DK (ZKA) | TR31\_11\_ZKA\_MASTER\_KEY |  +  TDES\_2KEY   |  +  { DeriveKey = true }  | 
| RSA | TR31\_D1\_ASYMMETRIC\_KEY\_FOR\_DATA\_ENCRYPTION |  +   RSA\_2048  <br />+   RSA\_3072  <br />+   RSA\_4096    |  +  { Decrypt = true, Unwrap=true}  <br />+  {Encrypt=true, Wrap=true,Decrypt = true, Unwrap=true}  | 
| Symmetric keys | TR31\_D0\_SYMMETRIC\_DATA\_ENCRYPTION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  {Decrypt = true, Unwrap=true} <br />+  {Encrypt=true, Wrap=true,Decrypt = true, Unwrap=true} <br />+  { NoRestrictions = true }  | 

## Encrypt Data
<a name="w2aac15c31c33"></a>


| Key Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| DUKPT | TR31\_B0\_BASE\_DERIVATION\_KEY |  +   TDES\_2KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  { DeriveKey = true } <br />+  { NoRestrictions = true }  | 
| EMV | TR31\_E1\_EMV\_MKEY\_CONFIDENTIALITY<br />TR31\_E6\_EMV\_MKEY\_OTHER |  +   TDES\_2KEY    |  +  { DeriveKey = true }    | 
| DK (ZKA) | TR31\_11\_ZKA\_MASTER\_KEY |  +  TDES\_2KEY   |  +  { DeriveKey = true }  | 
| RSA | TR31\_D1\_ASYMMETRIC\_KEY\_FOR\_DATA\_ENCRYPTION |  +   RSA\_2048  <br />+   RSA\_3072  <br />+   RSA\_4096    |  +  { Encrypt = true, Wrap=true}  <br />+  {Encrypt=true, Wrap=true,Decrypt = true, Unwrap=true}  | 
| Symmetric keys | TR31\_D0\_SYMMETRIC\_DATA\_ENCRYPTION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  {Encrypt = true, Wrap=true} <br />+  {Encrypt=true, Wrap=true,Decrypt = true, Unwrap=true} <br />+  { NoRestrictions = true }  | 

## ReEncryptData
<a name="w2aac15c31c39"></a>

The AWS Payment Cryptography ReEncryptData operation decrypts ciphertext under one key and re-encrypts it under another key.


| Direction | Incoming key | Outgoing key | 
| --- | --- | --- | 
| DUKPT to DUKPT | TR31\_B0\_BASE\_DERIVATION\_KEY<br />+ TDES\_2KEY<br />+ AES\_128<br />+ AES\_192<br />+ AES\_256<br />+ { DeriveKey = true }<br />+ { NoRestrictions = true } | Same as the incoming key: TR31\_B0\_BASE\_DERIVATION\_KEY<br />+ TDES\_2KEY<br />+ AES\_128<br />+ AES\_192<br />+ AES\_256<br />+ { DeriveKey = true }<br />+ { NoRestrictions = true } | 
| DUKPT to symmetric | TR31\_B0\_BASE\_DERIVATION\_KEY<br />+ TDES\_2KEY<br />+ AES\_128<br />+ AES\_192<br />+ AES\_256<br />+ { DeriveKey = true }<br />+ { NoRestrictions = true } | TR31\_D0\_SYMMETRIC\_DATA\_ENCRYPTION\_KEY<br />+ TDES\_2KEY<br />+ TDES\_3KEY<br />+ AES\_128<br />+ AES\_192<br />+ AES\_256<br />+ { Encrypt = true, Wrap = true }<br />+ { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true }<br />+ { NoRestrictions = true } | 
| Symmetric to DUKPT | TR31\_D0\_SYMMETRIC\_DATA\_ENCRYPTION\_KEY<br />+ TDES\_2KEY<br />+ TDES\_3KEY<br />+ AES\_128<br />+ AES\_192<br />+ AES\_256<br />+ { Decrypt = true, Unwrap = true }<br />+ { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true }<br />+ { NoRestrictions = true } | TR31\_B0\_BASE\_DERIVATION\_KEY<br />+ TDES\_2KEY<br />+ AES\_128<br />+ AES\_192<br />+ AES\_256<br />+ { DeriveKey = true }<br />+ { NoRestrictions = true } | 
| RSA to symmetric | TR31\_D1\_ASYMMETRIC\_KEY\_FOR\_DATA\_ENCRYPTION (asymmetric key pair or private key)<br />+ RSA\_2048<br />+ RSA\_3072<br />+ RSA\_4096<br />+ { Decrypt = true, Unwrap = true }<br />+ { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true }<br />+ { NoRestrictions = true } | TR31\_D0\_SYMMETRIC\_DATA\_ENCRYPTION\_KEY<br />+ TDES\_2KEY<br />+ TDES\_3KEY<br />ECB mode only | 
| Symmetric to RSA | TR31\_D0\_SYMMETRIC\_DATA\_ENCRYPTION\_KEY<br />+ TDES\_2KEY<br />+ TDES\_3KEY<br />ECB mode only | TR31\_D1\_ASYMMETRIC\_KEY\_FOR\_DATA\_ENCRYPTION The outgoing RSA key must be an imported public key (PUBLIC\_KEY class). A generated key pair is not accepted. <br />+ RSA\_2048<br />+ RSA\_3072<br />+ RSA\_4096<br />+ { Encrypt = true, Wrap = true }<br />+ { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true }<br />+ { NoRestrictions = true } | 

**Note**  
ReEncryptData does not support symmetric-to-symmetric. To re-encrypt between two symmetric keys, use DecryptData and then EncryptData, or route through a DUKPT key.

**Note**  
The incoming key must allow Decrypt and the outgoing key must allow Encrypt.

**Note**  
The RSA directions use ECB mode only. For the Symmetric-to-RSA direction, the outgoing RSA key must be an imported public key (PUBLIC\_KEY class); a generated key pair is not accepted.

## Translate Pin Data
<a name="w2aac15c31c45"></a>


| Direction | Key Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | --- | 
| Inbound Data Source | DUKPT | TR31\_B0\_BASE\_DERIVATION\_KEY |  +   TDES\_2KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  { DeriveKey = true }  <br />+  { NoRestrictions = true }  | 
| Inbound Data Source | DK (ZKA) | TR31\_11\_ZKA\_MASTER\_KEY |  +  TDES\_2KEY   |  +  { DeriveKey = true }  | 
| Inbound Data Source | non-DUKPT (PEK, AWK, IWK, and so on) | TR31\_P0\_PIN\_ENCRYPTION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  { Decrypt = true, Unwrap = true }  <br />+  { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true } <br />+  { NoRestrictions = true }  | 
| Outbound Data Target | DUKPT | TR31\_B0\_BASE\_DERIVATION\_KEY |  +   TDES\_2KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  { DeriveKey = true }  <br />+  { NoRestrictions = true }  | 
| Outbound Data Target | DK (ZKA) | TR31\_11\_ZKA\_MASTER\_KEY |  +  TDES\_2KEY   |  +  { DeriveKey = true }  | 
| Outbound Data Target | non-DUKPT (PEK, IWK, AWK, and so on) | TR31\_P0\_PIN\_ENCRYPTION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  { Encrypt = true, Wrap = true }  <br />+  { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true } <br />+  { NoRestrictions = true }  | 

**Note**  
A DK (ZKA) key can be on only one side of a single PIN translation. To translate between two DK (ZKA) keys, chain two translations through a PEK or DUKPT key. For more information about DK (ZKA) keys, see [ZKA](advanced.regional.zka.md).

## TranslateKeyMaterial
<a name="w2aac15c31c49"></a>

The AWS Payment Cryptography TranslateKeyMaterial operation unwraps an incoming transaction key with an ECDH-derived key and re-wraps it under a user-provided key encryption key (KEK).


| Key Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| ECDH key agreement key | TR31\_K3\_ASYMMETRIC\_KEY\_FOR\_KEY\_AGREEMENT |  + ECC\_NIST\_P256<br />+ ECC\_NIST\_P384<br />+ ECC\_NIST\_P521  |  + { DeriveKey = true } | 
| Key encryption key (KEK) | TR31\_K0\_KEY\_ENCRYPTION\_KEY<br />TR31\_K1\_KEY\_BLOCK\_PROTECTION\_KEY |  + TDES\_2KEY<br />+ TDES\_3KEY<br />+ AES\_128<br />+ AES\_192<br />+ AES\_256  |  + { Encrypt = true, Wrap = true } (export only)<br />+ { Decrypt = true, Unwrap = true } (import only)<br />+ { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true } | 

**Note**  
The outgoing key encryption key can be either TR31\_K0\_KEY\_ENCRYPTION\_KEY or TR31\_K1\_KEY\_BLOCK\_PROTECTION\_KEY.

## Generate/Verify MAC
<a name="crypto-ops-validkeys.generatemac"></a>

 You use MAC keys to create cryptographic hashes of a message or body of data. We don't recommend creating a key with limited key modes of use, because you then cannot perform the matching operation. However, you can import or export a key with only one operation if the other system is intended to perform the other half of the operation pair. 


| Key Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| MAC Key (Wholesale MAC)  | TR31\_M1\_ISO\_9797\_1\_MAC\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY    |  +  { Generate = true }  <br />+  { Generate = true, Verify = true }  <br />+  { Verify = true }   | 
| MAC Key (Retail MAC)  | TR31\_M3\_ISO\_9797\_3\_MAC\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY    |  +  { Generate = true }  <br />+  { Generate = true, Verify = true }  <br />+  { Verify = true }   | 
| MAC Key (CMAC)  | TR31\_M6\_ISO\_9797\_5\_CMAC\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  { Generate = true }  <br />+  { Generate = true, Verify = true }  <br />+  { Verify = true }   | 
| MAC Key (HMAC)  | TR31\_M7\_HMAC\_KEY |  +  HMAC\_SHA224 <br />+  HMAC\_SHA256 <br />+  HMAC\_SHA384 <br />+  HMAC\_SHA512   |  +  { Generate = true }  <br />+  { Generate = true, Verify = true }  <br />+  { Verify = true }   | 
| MAC Key (EMV MAC)  Used for EmvMac.  | TR31\_E2\_EMV\_MKEY\_INTEGRITY |  +  TDES\_2KEY   |  +  { DeriveKey = true }   | 
| DUKPT (BDK)  DukptCmac supports TDES and AES Base Derivation Keys.  DukptIso9797Algorithm1 and DukptIso9797Algorithm3 require a TDES working key. With an AES Base Derivation Key, set DukptDerivationType to TDES\_2KEY.  TDES Base Derivation Keys require DukptKeyVariant REQUEST or RESPONSE. BIDIRECTIONAL works only with AES Base Derivation Keys.  | TR31\_B0\_BASE\_DERIVATION\_KEY |  +  TDES\_2KEY <br />+  AES\_128 <br />+  AES\_192 <br />+  AES\_256   |  +  { DeriveKey = true } <br />+  { NoRestrictions = true }  | 
| MAC Key (AS2805)  | TR31\_M0\_ISO\_16609\_MAC\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY    |  +  { Generate = true }  <br />+  { Generate = true, Verify = true }  <br />+  { Verify = true }   | 
| MAC Key (DK (ZKA))<br />Used for `ZkaGenerate` and `ZkaVerify` with the `ISO9797_ALGORITHM3` algorithm. | TR31\_11\_ZKA\_MASTER\_KEY |  +  TDES\_2KEY   |  +  { DeriveKey = true }  | 

## GenerateMacEmvPinChange
<a name="crypto-ops-validkeys.generatemacemvpinchange"></a>

 GenerateMacEmvPinChange combines MAC generation and PIN encryption for EMV offline PIN change operations. This operation requires two different key types: an integrity key for MAC generation and a confidentiality key for PIN encryption. 


| Key Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| Secure Messaging Integrity Key  | TR31\_E2\_EMV\_MKEY\_INTEGRITY |  +   TDES\_2KEY    |  +  { NoRestrictions = true }   | 
| Secure Messaging Confidentiality Key  | TR31\_E1\_EMV\_MKEY\_CONFIDENTIALITY |  +   TDES\_2KEY    |  +  { DeriveKey = true }   | 
| Current PIN PEK (PIN Encryption Key)  | TR31\_P0\_PIN\_ENCRYPTION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  { Decrypt = true, Unwrap = true }  <br />+  { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true }  <br />+  { NoRestrictions = true }   | 
| New PIN PEK (PIN Encryption Key)  | TR31\_P0\_PIN\_ENCRYPTION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  { Decrypt = true, Unwrap = true }  <br />+  { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true }  <br />+  { NoRestrictions = true }   | 
| ARQC Key  Only applies for Visa and Amex derivation schemes.  | TR31\_E0\_EMV\_MKEY\_APP\_CRYPTOGRAMS |  +   TDES\_2KEY    |  +  { DeriveKey = true }   | 

## GenerateAuthRequestCryptogram
<a name="w2aac15c31c63"></a>

**Note**  
This operation is intended for development and testing purposes only.


| Allowed Key Usage | EMV Option | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| TR31\_E0\_EMV\_MKEY\_APP\_CRYPTOGRAMS |  +  EMV\_OPTION\_A <br />+  EMV\_OPTION\_B   |  +  TDES\_2KEY <br />+  TDES\_3KEY   |  +  { DeriveKey = true }  | 

## VerifyAuthRequestCryptogram
<a name="w2aac15c31c67"></a>


| Allowed Key Usage | EMV Option | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| TR31\_E0\_EMV\_MKEY\_APP\_CRYPTOGRAMS |  +  EMV\_OPTION\_A <br />+  EMV\_OPTION\_B   |  +   TDES\_2KEY  <br />+   TDES\_3KEY    |  +  { DeriveKey = true }   | 

## Import/Export Key
<a name="crypto-ops-validkeys.importexport"></a>


| Operation Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| TR-31 Wrapping Key | TR31\_K1\_KEY\_BLOCK\_PROTECTION\_KEY<br />TR31\_K0\_KEY\_ENCRYPTION\_KEY |  +   TDES\_2KEY  <br />+   TDES\_3KEY  <br />+   AES\_128  <br />+   AES\_192  <br />+   AES\_256    |  +  { Encrypt = true, Wrap = true } (export only)  <br />+  { Decrypt = true, Unwrap = true } (import only)  <br />+  { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true }  | 
| Import of trusted CA | TR31\_S0\_ASYMMETRIC\_KEY\_FOR\_DIGITAL\_SIGNATURE |  +   RSA\_2048  <br />+   RSA\_3072  <br />+   RSA\_4096    |  +  { Verify = true }   | 
| Import of public key certificate for asymmetric encryption | TR31\_D1\_ASYMMETRIC\_KEY\_FOR\_DATA\_ENCRYPTION |  +   RSA\_2048  <br />+   RSA\_3072  <br />+   RSA\_4096    |  +  { Encrypt=true,Wrap=true }   | 
| Key used to key agreement algorithms such as ECDH | TR31\_K3\_ASYMMETRIC\_KEY\_FOR\_KEY\_AGREEMENT |  +   ECC\_NIST\_P256  <br />+   ECC\_NIST\_P384  <br />+   ECC\_NIST\_P521    |  +  { DeriveKey = true }   | 

## GenerateAs2805KekValidation
<a name="w2aac15c31c73"></a>


| Key Type | Allowed Key Usage | Allowed Key Algorithm | Allowed combination of key modes of use | 
| --- | --- | --- | --- | 
| Sending key encryption key (KEK) | TR31\_K0\_KEY\_ENCRYPTION\_KEY |  +  TDES\_2KEY <br />+  TDES\_3KEY   |  +  { Encrypt = true, Decrypt = true, Wrap = true, Unwrap = true } <br />+  { NoRestrictions = true }  | 

**Note**  
You can use VARIANT\_MASK\_82C0 only with a TDES\_2KEY key; a TDES\_3KEY key must use VARIANT\_MASK\_82.

## Unused key types
<a name="w2aac15c31c77"></a>

The following key types are not currently used by AWS Payment Cryptography
+  TR31\_P1\_PIN\_GENERATION\_KEY 