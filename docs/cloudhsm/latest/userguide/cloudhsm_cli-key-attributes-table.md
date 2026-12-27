

# Supported attributes for CloudHSM CLI

As a best practice, only set values for attributes you wish to make restrictive. If you don’t specify a value, CloudHSM CLI uses the default value specified in the table below.

The following table lists the key attributes, possible values, defaults, and related notes for CloudHSM CLI. An empty cell in the **Value** column indicates that there is no specific default value assigned to the attribute.



| CloudHSM CLI attribute | Value | Modifiable with [key set-attribute](cloudhsm_cli-key-set-attribute.md) | Settable at key creation | 
| --- | --- | --- | --- | 
| always-sensitive | The value is `True` if `sensitive` has always been set to `True` and has never changed. | No | No | 
| check-value | The check value of the key. For more information, see [Additional Details](chsm-cli-key-attribute-details.md). | No | No | 
| class | Possible values: `secret-key`, `public-key`, and `private-key`. | No | Yes | 
| curve | Elliptic curve used to generate the EC key pair.<br />Valid Values: `secp224r1`, `secp256r1`, `prime256v1`, `secp384r1`, `secp256k1`, `secp521r1`, and `ed25519`<br />`ed25519` is only supported on hsm2m.medium instances in non-FIPS mode. | No | Settable with EC, not settable with RSA | 
| decrypt | Default: `False` | Yes | Yes | 
| derive | Default: `False` | Derive can be set on hsm2m.medium instances. It cannot be set for RSA keys on hsm1.medium instances. | Yes | 
| destroyable | Default: `True` | Yes | Yes | 
| ec-point | For EC keys, DER-encoding of ANSI X9.62 ECPoint value "Q" in a hexadecimal format.<br />For other key types, this attribute does not exist. | No | No | 
| encrypt | Default: `False` | Yes | Yes | 
| extractable | Default: `True` | Can be changed from true to false on hsm2m.medium instances, but not from false to true. Cannot be modified on hsm1.medium instances. | Yes | 
| id | Default: Empty | id can be set on hsm2m.medium instances. It cannot be set on hsm1.medium instances. | Yes | 
| key-length-bytes | Required for generating an AES key.<br />Valid values: `16`, `24`, and `32` bytes. | No | No | 
| key-type | Possible values: `aes`, `rsa`, `ec`, and `ml-dsa` | No | Yes | 
| label | Default: Empty | Yes | Yes | 
| local | Default: `True` for keys generated in the HSM, `False` for keys imported into the HSM. | No | No | 
| modifiable | Default: `True` | Can be changed from true to false, but not from false to true. | Yes | 
| mldsa-algorithm | The ML-DSA algorithm used for ML-DSA key pair generation.<br />Valid values: `ML-DSA-44`, `ML-DSA-65`, and `ML-DSA-87` | No | Yes | 
| modulus | The modulus that was used to generate an RSA key pair. For other key types, this attribute does not exist. | No | No | 
| modulus-size-bits | Required for generating an RSA key pair.<br />Minimum value is `2048`. | No | Settable with RSA, not settable with EC | 
| never-extractable | The value is `True` if extractable has never been set to `False`.<br />The value is `False` if extractable has ever been set to `True`. | No | No | 
| private | Default: `True` | No | Yes | 
| public-exponent | Required for generating an RSA key pair.<br />Valid values: The value must be an odd number greater than or equal to `65537`. | No | Settable with RSA, not settable with EC | 
| sensitive |  + The value is `True` for AES keys and EC and RSA private keys.<br />+ The value is `False` for EC and RSA public keys.  | No | Settable with private keys, not settable with public keys. | 
| sign |  + The value is `True` for AES keys.<br />+ The value is `False` for RSA and EC keys.  | Yes | Yes | 
| token | Default: `True` | Can be changed from false to true, but not from true to false. | Yes | 
| trusted | Default: `False` | Only admin users can set this parameter. | No | 
| unwrap | Default: False | Yes | Yes, except for public keys. | 
| unwrap-template | Values should use the attribute template applied to any key unwrapped using this wrapping key. | Yes | No | 
| verify |  + The value is `True` for AES keys.<br />+ The value is `False` for RSA and EC keys.  | Yes | Yes | 
| wrap | Default: False | Yes | Yes, except for private keys. | 
| wrap-template | Values should use the attribute template to match the key wrapped using this wrapping key. | Yes | No | 
| wrap-with-trusted | Default: `False` | Yes | Yes, except for ML-DSA keys.[1](#cli-attr-note-mldsa) | 

[1] To set `wrap-with-trusted` on an ML-DSA private key, see the [known issue](ki-all.md#ki-all-18).