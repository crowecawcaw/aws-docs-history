

# Auditability with IAM federation

AWS CloudTrail records the user in the `onBehalfOf` section of each relevant event. On the IAM federation path, the `onBehalfOf` section includes `subject`, `subjectType`, `federatedProviderArn`, and `issuer`. When you configure group-based access for trusted identity propagation, so that an IAM Identity Center instance is associated, the `onBehalfOf` section also includes `identityStoreArn` and `identityCenterInstanceArn`. When group-based access is not configured, those two fields are absent.

The `issuer` value differs by federation protocol:
+ For SAML federation, `issuer` is the lowercase hexadecimal SHA-384 hash (96 hexadecimal characters) of the DER-encoded public key. AWS uses this key to verify the assertion signature. The hash identifies the signing key, and it changes when your identity provider rotates its signing certificate. Update any external consumer of this value before you rotate the certificate.
+ For OIDC federation, `issuer` is the token's `iss` claim with the `https://` prefix removed. The host, path, and any trailing slash are preserved. For example, `idp.example.com`.

In IAM policies, you match the user with the `aws:OriginIdentity/Subject` condition key. AWS CloudTrail records the same value as `onBehalfOf.subject`.

The following example shows the `onBehalfOf` section for SAML federation when group-based access for trusted identity propagation is configured. Because group-based access is configured, the `onBehalfOf` section includes `identityStoreArn` and `identityCenterInstanceArn`:

```
"userIdentity": {
    "type": "AssumedRole",
    "principalId": "AROA123456789EXAMPLE:example-user-1",
    "arn": "arn:aws:sts::111122223333:assumed-role/DataAnalystRole/example-user-1",
    "accountId": "111122223333",
    "sessionContext": {
        "sessionIssuer": {
            "type": "Role",
            "principalId": "AROA123456789EXAMPLE",
            "arn": "arn:aws:iam::111122223333:role/DataAnalystRole",
            "accountId": "111122223333",
            "userName": "DataAnalystRole"
        }
    },
    "onBehalfOf": {
        "subject": "example-user-1",
        "subjectType": "user",
        "federatedProviderArn": "arn:aws:iam::111122223333:saml-provider/ExampleProvider",
        "identityStoreArn": "arn:aws:identitystore::111122223333:identitystore/d-EXAMPLE123",
        "identityCenterInstanceArn": "arn:aws:sso:::instance/ssoins-1234567890abcdef",
        "issuer": "EXAMPLE1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef123456789"
    }
}
```

For OIDC federation, the `issuer` value is the token's `iss` claim with the `https://` prefix removed, for example `idp.example.com`.