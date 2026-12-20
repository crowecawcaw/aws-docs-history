

# Encrypt and decrypt data

The mode is TDES `CBC`. The plain text must be hexadecimal and a multiple of 8 bytes. The `InitializationVector` is optional. It is 16 hexadecimal characters and defaults to all zeros. If you use one to encrypt, you must use the same one to decrypt.

Encrypt the data.

```
$ aws payment-cryptography-data encrypt-data \
    --key-identifier arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk \
    --plain-text 3132333435363738393031323334353637383930313233343536373839303132 \
    --encryption-attributes 'ZkaEncrypt={Mode=CBC}'
```

```
{
    "KeyArn": "arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk",
    "KeyCheckValue": "9C9657",
    "CipherText": "C5BA93FC4EB75AC991B9DB7F9E2B664965BA4218A44805A45A346202FF2B4BEC",
    "RandomValue": "60905277f0f99747414822db0ccd7956"
}
```

Decrypt the data. `RandomValue` is required.

```
$ aws payment-cryptography-data decrypt-data \
    --key-identifier arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk \
    --cipher-text C5BA93FC4EB75AC991B9DB7F9E2B664965BA4218A44805A45A346202FF2B4BEC \
    --decryption-attributes 'ZkaDecrypt={Mode=CBC,RandomValue=60905277f0f99747414822db0ccd7956}'
```

```
{
    "KeyArn": "arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk",
    "KeyCheckValue": "9C9657",
    "PlainText": "3132333435363738393031323334353637383930313233343536373839303132"
}
```