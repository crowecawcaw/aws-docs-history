

# Generate and verify a MAC

The algorithm is ISO 9797-1 algorithm 3 (`ISO9797_ALGORITHM3`). Message data is hexadecimal. In this example, `31323334353637383930` is the string "1234567890".

Generate the MAC.

```
$ aws payment-cryptography-data generate-mac \
    --key-identifier arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk \
    --message-data 31323334353637383930 \
    --mac-length 8 \
    --generation-attributes 'ZkaGenerate={Algorithm=ISO9797_ALGORITHM3}'
```

```
{
    "KeyArn": "arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk",
    "KeyCheckValue": "9C9657",
    "Mac": "8FE033D0",
    "RandomValue": "73e44aa42c6d41e7f7b5b3256b245847"
}
```

To supply your own random value, add `RandomValue={{32-hex-characters}}` inside `ZkaGenerate`.

Verify the MAC. `RandomValue` is required.

```
$ aws payment-cryptography-data verify-mac \
    --key-identifier arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk \
    --message-data 31323334353637383930 \
    --mac 8FE033D0 \
    --mac-length 8 \
    --verification-attributes 'ZkaVerify={Algorithm=ISO9797_ALGORITHM3,RandomValue=73e44aa42c6d41e7f7b5b3256b245847}'
```

```
{
    "KeyArn": "arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk",
    "KeyCheckValue": "9C9657"
}
```

If you run the same command with `--mac 00000000`, verification fails.

```
An error occurred (VerificationFailedException) when calling the VerifyMac operation: Mac verification failed.
Additional error details:
Reason: INVALID_MAC
```