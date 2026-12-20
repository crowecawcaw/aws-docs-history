

# TLS support for Amazon Lightsail API endpoints

The Lightsail API endpoints use Transport Layer Security (TLS) to protect requests from the AWS CLI, the AWS SDKs, and other clients that call the Lightsail API. The following table lists the TLS versions and key exchange groups that each type of endpoint supports.


| Endpoint | TLS versions | Key exchange groups | Post-quantum key exchange | 
| --- | --- | --- | --- | 
| IPv4: lightsail.{{region}}.amazonaws.com | TLS 1.2, TLS 1.3 | TLS 1.3: `X25519MLKEM768`, `SecP256r1MLKEM768`, `x25519`, `secp256r1`, `secp384r1`, `secp521r1`<br />TLS 1.2: ECDHE | Yes, on TLS 1.3 | 
| Dual-stack: lightsail.{{region}}.api.aws | TLS 1.2, TLS 1.3 | TLS 1.3: `X25519MLKEM768`, `SecP256r1MLKEM768`, `x25519`, `secp256r1`, `secp384r1`, `secp521r1`<br />TLS 1.2: ECDHE | Yes, on TLS 1.3 | 
| Interface VPC endpoint (AWS PrivateLink), using the private DNS name or the endpoint-specific DNS name | TLS 1.2, TLS 1.3 | TLS 1.3: `X25519MLKEM768`, `SecP256r1MLKEM768`, `x25519`, `secp256r1`, `secp384r1`, `secp521r1`<br />TLS 1.2: ECDHE | Yes, on TLS 1.3 | 

The endpoints don't accept TLS 1.1 or earlier. Examples of cipher suites that the endpoints negotiate are `TLS_AES_128_GCM_SHA256` on TLS 1.3 and `ECDHE-RSA-AES128-GCM-SHA256` on TLS 1.2. The endpoints use certificates with RSA keys.

For information about the endpoints in each AWS Region, including where dual-stack endpoints are available, see [Amazon Lightsail endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/lightsail.html) in the *AWS General Reference*.

For information about interface VPC endpoints, see [Access Lightsail using an interface endpoint (AWS PrivateLink)](vpc-interface-endpoints.md).

**Topics**
+ [Use hybrid post-quantum key exchange](#security-tls-api-endpoints-pq)
+ [Verify the TLS version and key exchange group](#security-tls-api-endpoints-verify)
+ [Related information](#security-tls-api-endpoints-related)
+ [Use hybrid post-quantum key exchange](#security-tls-api-endpoints-pq)
+ [Verify the TLS version and key exchange group](#security-tls-api-endpoints-verify)
+ [Related information](#security-tls-api-endpoints-related)

## Use hybrid post-quantum key exchange
<a name="security-tls-api-endpoints-pq"></a>

Hybrid post-quantum key exchange combines a classical elliptic curve key exchange with ML-KEM. ML-KEM is a post-quantum key encapsulation mechanism standardized in FIPS 203. Hybrid post-quantum key exchange helps protect data in transit against *harvest now, decrypt later* attacks. In these attacks, someone records encrypted traffic today and tries to decrypt it later with a quantum computer. This protection applies to the key exchange, not the certificate, so you don't need a new certificate.

Hybrid post-quantum key exchange requires TLS 1.3. When your client offers a hybrid group, such as `X25519MLKEM768`, the Lightsail API endpoint uses it. You don't need to change any Lightsail setting, and clients that offer only classical groups continue to work.

To help protect your Lightsail API requests against harvest now, decrypt later attacks, use an AWS SDK, the AWS CLI, or another client whose TLS library supports hybrid post-quantum key exchange, for example OpenSSL 3.5 or later. Some AWS SDKs offer it by default, and others require you to opt in. For details, see [Enabling hybrid post-quantum TLS](https://docs.aws.amazon.com/sdkref/latest/guide/pqtls-details.html) in the *AWS SDKs and Tools Reference Guide*.

## Verify the TLS version and key exchange group
<a name="security-tls-api-endpoints-verify"></a>

To check which TLS version and key exchange group a connection to a Lightsail API endpoint uses, run the following `openssl s_client` command. The command requires OpenSSL 3.5 or later. Replace {{region}} with the code of the AWS Region that you use, such as `us-west-2`.

```
openssl s_client -connect lightsail.{{region}}.amazonaws.com:443 -tls1_3 -groups X25519MLKEM768
```

If the connection uses hybrid post-quantum key exchange, the output includes the following lines:

```
Negotiated TLS1.3 group: X25519MLKEM768
New, TLSv1.3, Cipher is TLS_AES_128_GCM_SHA256
Protocol: TLSv1.3
```

## Related information
<a name="security-tls-api-endpoints-related"></a>
+ [Infrastructure security in Amazon Lightsail](infrastructure-security.md)
+ [Post-Quantum Cryptography](https://aws.amazon.com/security/post-quantum-cryptography/) on the AWS website
+ [Enabling hybrid post-quantum TLS](https://docs.aws.amazon.com/sdkref/latest/guide/pqtls-details.html) in the *AWS SDKs and Tools Reference Guide*