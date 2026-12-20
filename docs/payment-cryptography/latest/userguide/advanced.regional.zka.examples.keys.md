

# Create keys

Create a DK (ZKA) key. The response is abridged.

```
$ aws payment-cryptography create-key --no-exportable \
    --key-attributes 'KeyAlgorithm=TDES_2KEY,KeyUsage=TR31_11_ZKA_MASTER_KEY,KeyClass=SYMMETRIC_KEY,KeyModesOfUse={DeriveKey=true}'
```

```
{
    "Key": {
        "KeyArn": "arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk",
        "KeyAttributes": {
            "KeyUsage": "TR31_11_ZKA_MASTER_KEY",
            "KeyClass": "SYMMETRIC_KEY",
            "KeyAlgorithm": "TDES_2KEY",
            "KeyModesOfUse": {
                "DeriveKey": true
            }
        },
        "KeyCheckValue": "9C9657",
        "KeyState": "CREATE_COMPLETE"
    }
}
```

The PIN translation example uses a PIN encryption key (PEK) on the side of the translation that isn't a DK (ZKA) key. It also uses a PIN verification key (PVK) to produce a sample PIN block.

```
$ aws payment-cryptography create-key --no-exportable \
    --key-attributes 'KeyAlgorithm=TDES_3KEY,KeyUsage=TR31_P0_PIN_ENCRYPTION_KEY,KeyClass=SYMMETRIC_KEY,KeyModesOfUse={Encrypt=true,Decrypt=true,Wrap=true,Unwrap=true}'
```

```
$ aws payment-cryptography create-key --no-exportable \
    --key-attributes 'KeyAlgorithm=TDES_2KEY,KeyUsage=TR31_V2_VISA_PIN_VERIFICATION_KEY,KeyClass=SYMMETRIC_KEY,KeyModesOfUse={Generate=true,Verify=true}'
```