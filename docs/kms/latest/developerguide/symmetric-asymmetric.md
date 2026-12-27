

# Asymmetric keys in AWS KMS

An *asymmetric KMS key* represents a mathematically related public key and private key pair. You can give the public key to anyone, even if they're not trusted, but the private key must be kept secret. 

In an asymmetric KMS key, the private key is created in AWS KMS and never leaves AWS KMS unencrypted. To use the private key, you must call AWS KMS. You can use the public key within AWS KMS by calling the AWS KMS API operations. Or, you can [download the public key](download-public-key.md) and use it outside of AWS KMS.

If your use case requires encryption outside of AWS by users who cannot call AWS KMS, asymmetric KMS keys are a good choice. However, if you are creating a KMS key to encrypt the data that you store or manage in an AWS service, use a symmetric encryption KMS key. [AWS services that are integrated with AWS KMS](https://aws.amazon.com/kms/features/#AWS_Service_Integration) use only symmetric encryption KMS keys to encrypt your data. These services do not support encryption with asymmetric KMS keys.

When you sign or verify with AWS KMS, you can choose from four `MessageType` options for the message input:
+ `RAW` for a plaintext message. AWS KMS performs the hashing.
+ `DIGEST` for a message digest. AWS KMS skips the hashing step, except with the ED25519\_PH\_SHA\_512 signing algorithm, which hashes the digest again.
+ `EXTERNAL_MU` for ML-DSA KMS key specs. The input is a 64-byte representative μ value.
+ `PRE_HASH` for the ED25519\_PH\_SHA\_512 signing algorithm. The input is the 64-byte SHA-512 digest of the message. `PRE_HASH` is not available in the China Regions.

For large messages exceeding the 4 KB limit, hash the message externally and use [`MessageType:DIGEST`](https://docs.aws.amazon.com/kms/latest/APIReference/API_Sign.html#KMS-Sign-request-MessageType) (or [`MessageType:EXTERNAL_MU`](https://docs.aws.amazon.com/kms/latest/APIReference/API_Sign.html#KMS-Sign-request-MessageType) for ML-DSA KMS keys, or `MessageType:PRE_HASH` for ED25519\_PH\_SHA\_512) when calling AWS KMS [Sign](https://docs.aws.amazon.com/kms/latest/APIReference/API_Sign.html) and AWS KMS [Verify](https://docs.aws.amazon.com/kms/latest/APIReference/API_Verify.html) operations.

AWS KMS supports several types of asymmetric KMS keys. 

**RSA KMS keys**  
A KMS key with an RSA key pair for encryption and decryption or signing and verification (but not both). AWS KMS supports several key lengths for different security requirements.  
For technical details about the encryption and signing algorithms that AWS KMS supports for RSA KMS keys, see [RSA key specs](symm-asymm-choose-key-spec.md#key-spec-rsa).

**Elliptic Curve (ECC) KMS keys**  
A KMS key with an elliptic curve key pair for signing and verification or deriving shared secrets (but not both). AWS KMS supports several commonly-used curves.  
For technical details about the signing algorithms that AWS KMS supports for ECC KMS keys, see [Elliptic curve key specs](symm-asymm-choose-key-spec.md#key-spec-ecc).

**ML-DSA KMS keys**  
A KMS key with an ML-DSA key pair for signing and verification. ML-DSA is a post-quantum cryptography standard developed by the US National Institute of Standards and Technology (NIST) to protect against the security threats posed by quantum computing. We recommend ML-DSA as the digital signature algorithm for organizations transitioning from RSA or Elliptic Curve digital signature algorithms to post-quantum cryptography.  
AWS KMS supports several key lengths for different security requirements. For technical details about the signing algorithms that AWS KMS supports for ML-DSA KMS keys, see [ML-DSA key spec](symm-asymm-choose-key-spec.md#key-spec-mldsa).

**ML-KEM KMS keys**  
A KMS key with an ML-KEM key pair for encapsulating and decapsulating shared secrets. ML-KEM is a post-quantum key establishment standard developed by the US National Institute of Standards and Technology (NIST) to protect against the security threats posed by quantum computing. We recommend ML-KEM for organizations transitioning from classical key establishment methods, like RSA or Elliptic Curve Diffie-Hellman, to post-quantum cryptography.  
AWS KMS supports several key lengths for different security requirements. For technical details about the encapsulation algorithm that AWS KMS supports for ML-KEM KMS keys, see [ML-KEM key specs](symm-asymm-choose-key-spec.md#key-spec-mlkem).  
ML-KEM KMS keys are not available in the China Regions.

**SM2 KMS keys (China Regions only)**  
A KMS key with an SM2 key pair for encryption and decryption, signing and verification, or deriving shared secrets (you must choose one [Key usage](create-keys.md#key-usage) type).  
For technical details about the encryption and signing algorithms that AWS KMS supports for SM2 KMS keys (China Regions only), see [SM2 key spec](symm-asymm-choose-key-spec.md#key-spec-sm).

For help choosing your asymmetric key configuration, see [Choosing what type of KMS key to create](create-keys.md#symm-asymm-choose). 

**Regions**

Asymmetric KMS keys and asymmetric data key pairs are supported in all AWS Regions that AWS KMS supports.

ML-KEM KMS keys are not available in the China Regions.

**Learn more**
+ To create asymmetric KMS keys, see [Create an asymmetric KMS key](asymm-create-key.md). 
+ To create multi-Region asymmetric KMS keys, see [Create multi-Region primary keys](create-primary-keys.md).
+ To learn how to sign messages and verify signatures with asymmetric KMS keys, see [Digital signing with the new asymmetric keys feature of AWS KMS](https://aws.amazon.com/blogs/security/digital-signing-asymmetric-keys-aws-kms/) in the *AWS Security Blog*.
+ To learn about special considerations for deleting asymmetric KMS keys, see [Deleting asymmetric KMS keys](deleting-keys.md#deleting-asymmetric-cmks).
+ To identify and view asymmetric KMS keys, see [Identify asymmetric KMS keys](identify-key-types.md#identify-asymm-keys).