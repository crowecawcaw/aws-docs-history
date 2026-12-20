

# DK (ZKA) keys

When you create or import a DK (ZKA) key, set the following attributes:
+ **KeyUsage** – `TR31_11_ZKA_MASTER_KEY`. This key usage identifies the key as a DK (ZKA) key.
+ **KeyAlgorithm** – `TDES_2KEY`. Session key derivation supports only double-length TDES, so AWS Payment Cryptography rejects other algorithms, including `TDES_3KEY` and AES.
+ **KeyModesOfUse** – `DeriveKey`. AWS Payment Cryptography rejects any other mode of use, including `NoRestrictions`.

You can create a DK (ZKA) key with [CreateKey](https://docs.aws.amazon.com/payment-cryptography/latest/APIReference/API_CreateKey.html) or bring your own with [ImportKey](https://docs.aws.amazon.com/payment-cryptography/latest/APIReference/API_ImportKey.html). When importing, use the same attributes.