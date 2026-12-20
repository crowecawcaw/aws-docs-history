

# Translate a PIN block

First, create a sample ISO format 0 PIN block that is encrypted under the PEK. The `EncryptedPinBlock` in the response (`8705897FB2A3DAB6` in this example) is the input to the next command.

```
$ aws payment-cryptography-data generate-pin-data \
    --generation-key-identifier arn:aws:payment-cryptography:us-east-2:111122223333:key/37y2tsl45p5zjbh2 \
    --encryption-key-identifier arn:aws:payment-cryptography:us-east-2:111122223333:key/ivi5ksfsuplneuyt \
    --primary-account-number 9999179999900013 \
    --pin-block-format ISO_FORMAT_0 \
    --generation-attributes 'VisaPin={PinVerificationKeyIndex=1}'
```

Translate the PIN block from the PEK to the DK (ZKA) key. The `--outgoing-zka-attributes` parameter is optional. If you omit it, AWS Payment Cryptography generates the random value and returns it.

```
$ aws payment-cryptography-data translate-pin-data \
    --incoming-key-identifier arn:aws:payment-cryptography:us-east-2:111122223333:key/ivi5ksfsuplneuyt \
    --outgoing-key-identifier arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk \
    --incoming-translation-attributes 'IsoFormat0={PrimaryAccountNumber=9999179999900013}' \
    --outgoing-translation-attributes 'IsoFormat0={PrimaryAccountNumber=9999179999900013}' \
    --encrypted-pin-block 8705897FB2A3DAB6
```

```
{
    "PinBlock": "7431110B8B152644",
    "KeyArn": "arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk",
    "KeyCheckValue": "9C9657",
    "RandomValue": "494097B812855CC9B8563588BD4A1382"
}
```

Translate the PIN block from the DK (ZKA) key back to the PEK. The `--incoming-zka-attributes` parameter is required when the incoming key is a DK (ZKA) key.

```
$ aws payment-cryptography-data translate-pin-data \
    --incoming-key-identifier arn:aws:payment-cryptography:us-east-2:111122223333:key/zka4mx7qvpd3hnbk \
    --outgoing-key-identifier arn:aws:payment-cryptography:us-east-2:111122223333:key/ivi5ksfsuplneuyt \
    --incoming-translation-attributes 'IsoFormat0={PrimaryAccountNumber=9999179999900013}' \
    --outgoing-translation-attributes 'IsoFormat0={PrimaryAccountNumber=9999179999900013}' \
    --incoming-zka-attributes RandomValue=494097B812855CC9B8563588BD4A1382 \
    --encrypted-pin-block 7431110B8B152644
```

```
{
    "PinBlock": "8705897FB2A3DAB6",
    "KeyArn": "arn:aws:payment-cryptography:us-east-2:111122223333:key/ivi5ksfsuplneuyt",
    "KeyCheckValue": "7CC9E2"
}
```

The returned PIN block matches the original input, which confirms the round trip.

**Note**  
You can't translate from one DK (ZKA) key to another in a single request. If you supply both `--incoming-zka-attributes` and `--outgoing-zka-attributes`, AWS Payment Cryptography returns a `ValidationException`. The error states that the two attributes are mutually exclusive. To work around this, translate from the first DK (ZKA) key to a DUKPT or PEK key. Then translate from that key to the second DK (ZKA) key.