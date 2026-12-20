

# Supported operations

You use a DK (ZKA) key with the following data plane operations. In each case, the attributes that select ZKA are described in the linked API reference topic.

*Encrypt and decrypt data*  
Use [EncryptData](https://docs.aws.amazon.com/payment-cryptography/latest/DataAPIReference/API_EncryptData.html) with `ZkaEncrypt` attributes and [DecryptData](https://docs.aws.amazon.com/payment-cryptography/latest/DataAPIReference/API_DecryptData.html) with `ZkaDecrypt` attributes. The block cipher mode is `CBC`. The `InitializationVector` is optional, must be 16 hexadecimal characters, and defaults to all zeros. For `EncryptData`, if you omit `RandomValue`, AWS Payment Cryptography generates one and returns it in the response. Send that value to the receiving party so it can derive the same session key. For `DecryptData`, provide the `RandomValue` that you received from the encrypting party.

*Generate and verify MAC*  
Use [GenerateMac](https://docs.aws.amazon.com/payment-cryptography/latest/DataAPIReference/API_GenerateMac.html) with `ZkaGenerate` attributes and [VerifyMac](https://docs.aws.amazon.com/payment-cryptography/latest/DataAPIReference/API_VerifyMac.html) with `ZkaVerify` attributes. The algorithm is `ISO9797_ALGORITHM3`. For `GenerateMac`, if you omit `RandomValue`, AWS Payment Cryptography generates one and returns it in the response. For `VerifyMac`, provide the `RandomValue` that the sender used.

*Translate PIN data*  
Use [TranslatePinData](https://docs.aws.amazon.com/payment-cryptography/latest/DataAPIReference/API_TranslatePinData.html) with `IncomingZkaAttributes` when the incoming PIN block is protected by a key derived from a DK (ZKA) key, or with `OutgoingZkaAttributes` when the outgoing PIN block should be. For an outgoing translation, AWS Payment Cryptography generates the random value and returns it in the response. You can't specify it. You can't use ZKA attributes with any other key type. A DK (ZKA) key can be on only one side of a single PIN translation. To translate from one DK (ZKA) key to another, chain two translations. First translate to a PEK or DUKPT key, and then translate from that key to the second DK (ZKA) key. For an example, see [Translate a PIN block](advanced.regional.zka.examples.pin.md).

**Note**  
The random values used for ZKA session key derivation are 32 hexadecimal characters (16 bytes). In each operation, the party that receives data, a MAC, or a PIN block needs the same random value to derive the matching session key.