

# Known issues for all HSM instances

The following issues impact all AWS CloudHSM users regardless of whether they use the key\_mgmt\_util command line tool, the PKCS \#11 SDK, the JCE SDK, or the OpenSSL SDK. 

**Topics**
+ [Issue: AES key wrapping uses PKCS \#5 padding instead of providing a standards-compliant implementation of key wrap with zero padding](#ki-all-1)
+ [Issue: The client daemon requires at least one valid IP address in its configuration file to successfully connect to the cluster](#ki-all-2)
+ [Issue: There was an upper limit of 16 KB on data that can be hashed and signed by AWS CloudHSM using Client SDK 3](#ki-all-3)
+ [Issue: Imported keys could not be specified as non-exportable](#ki-all-4)
+ [Issue: The default mechanism for the wrapKey and unWrapKey commands in the key\_mgmt\_util has been removed](#ki-all-5)
+ [Issue: If you have a single HSM in your cluster, HSM failover does not work correctly](#ki-all-6)
+ [Issue: If you exceed the key capacity of the HSMs in your cluster within a short period of time, the client enters an unhandled error state](#ki-all-7)
+ [Issue: Digest operations with HMAC keys of size greater than 800 bytes are not supported](#ki-all-8)
+ [Issue: The client\_info tool, distributed with Client SDK 3, deletes the contents of the path specified by the optional output argument](#ki-all-9)
+ [Issue: You receive an error when running the SDK 5 configure tool using the `--cluster-id` argument in containerized environments](#ki-all-10)
+ [Issue: You receive the error "Failed to create cert/key from provided pfx file. Error: NotPkcs8"](#ki-all-11)
+ [Issue: ECDSA signing fails with "invalid mechanism" error starting with SDK 5.16](#ki-all-12)
+ [Issue: Signing operations with prehashed data do not properly clear session tokens in interactive mode](#ki-all-13)
+ [Issue: CloudHSM client library's default client certificate expires on Jan 31, 2026](#ki-all-14)
+ [Issue: Client SDK 5 connection fails due to weak CA certificate key](#ki-all-15)
+ [Issue: Cryptographic operations fail with "Sequence number is outside of window" errors under high concurrency](#ki-all-16)
+ [Issue: ML-DSA is not supported on FIPS-mode clusters](#ki-all-17)
+ [Issue: ML-DSA key generation fails with `wrap-with-trusted` set to true](#ki-all-18)

## Issue: AES key wrapping uses PKCS \#5 padding instead of providing a standards-compliant implementation of key wrap with zero padding
<a name="ki-all-1"></a>

Additionally, key wrap with no padding and zero padding is not supported.
+ **Impact: **There is no impact if you wrap and unwrap using this algorithm within AWS CloudHSM. However, keys wrapped with AWS CloudHSM cannot be unwrapped within other HSMs or software that expects compliance to the no-padding specification. This is because eight bytes of padding data might be added to the end of your key data during a standards-compliant unwrap. Externally wrapped keys cannot be properly unwrapped into an AWS CloudHSM instance. 
+ **Workaround: **To externally unwrap a key that was wrapped with AES Key Wrap with PKCS \#5 Padding on an AWS CloudHSM instance, strip the extra padding before you attempt to use the key. You can do this by trimming the extra bytes in a file editor or copying only the key bytes into a new buffer in your code. 
+ **Resolution status: **With the 3.1.0 client and software release, AWS CloudHSM provides standards-compliant options for AES key wrapping. For more information, see [AES Key Wrapping](manage-aes-key-wrapping.md). 

## Issue: The client daemon requires at least one valid IP address in its configuration file to successfully connect to the cluster
<a name="ki-all-2"></a>
+ **Impact: **If you delete every HSM in your cluster and then add another HSM, which gets a new IP address, the client daemon continues to search for your HSMs at their original IP addresses. 
+ **Workaround: **If you run an intermittent workload, we recommend that you use the `IpAddress` argument in the [CreateHsm](https://docs.aws.amazon.com/cloudhsm/latest/APIReference/API_CreateHsm.html) function to set the elastic network interface (ENI) to its original value. Note than an ENI is specific to an Availability Zone (AZ). The alternative is to delete the `/opt/cloudhsm/daemon/1/cluster.info` file and then reset the client configuration to the IP address of your new HSM. You can use the `client -a {{<IP address>}}` command. For more information, see [Install and Configure the AWS CloudHSM Client (Linux)](cmu-install-and-configure-client-linux.md) or [Install and Configure the AWS CloudHSM Client (Windows)](cmu-install-and-configure-client-win.md).

## Issue: There was an upper limit of 16 KB on data that can be hashed and signed by AWS CloudHSM using Client SDK 3
<a name="ki-all-3"></a>
+ **Resolution status: **Data less than 16KB in size continues to be sent to the HSM for hashing. We have added capability to hash locally, in software, data between 16KB and 64KB in size. Client SDK 5 will explicitly fail if the data buffer is larger than 64KB. You must update your client and SDK(s) to a version greater than 5.0.0 or higher to benefit from the fix. 

## Issue: Imported keys could not be specified as non-exportable
<a name="ki-all-4"></a>
+ **Resolution Status: **This issue is fixed. No action is required on your part to benefit from the fix.

## Issue: The default mechanism for the wrapKey and unWrapKey commands in the key\_mgmt\_util has been removed
<a name="ki-all-5"></a>
+ **Resolution: **When using the wrapKey or unWrapKey commands, you must use the `-m` option to specify the mechanism. See the examples in the [wrapKey](key_mgmt_util-wrapKey.md) or [unWrapKey](key_mgmt_util-unwrapKey.md) articles for more information. 

## Issue: If you have a single HSM in your cluster, HSM failover does not work correctly
<a name="ki-all-6"></a>
+ **Impact: **If the single HSM instance in your cluster loses connectivity, the client will not reconnect with it even if the HSM instance is later restored.
+ **Workaround: **We recommend at least two HSM instances in any production cluster. If you use this configuration, you will not be impacted by this issue. For single-HSM clusters, bounce the client daemon to restore connectivity.
+ **Resolution status: ** This issue has been resolved in the AWS CloudHSM client 1.1.2 release. You must upgrade to this client to benefit from the fix.

## Issue: If you exceed the key capacity of the HSMs in your cluster within a short period of time, the client enters an unhandled error state
<a name="ki-all-7"></a>
+ **Impact: ** When the client encounters the unhandled error state, it freezes and must be restarted.
+ **Workaround: **Test your throughput to ensure you are not creating session keys at a rate that the client is unable to handle. You can lower your rate by adding an HSM to the cluster or slowing down the session key creation.
+ **Resolution status: ** This issue has been resolved in the AWS CloudHSM client 1.1.2 release. You must upgrade to this client to benefit from the fix.

## Issue: Digest operations with HMAC keys of size greater than 800 bytes are not supported
<a name="ki-all-8"></a>
+ **Impact: **HMAC keys larger than 800 bytes can be generated on or imported into the HSM. However, if you use this larger key in a digest operation via the JCE or key\_mgmt\_util, the operation will fail. Note that if you are using PKCS11, HMAC keys are limited to a size of 64 bytes.
+ **Workaround: **If you will be using HMAC keys for digest operations on the HSM, ensure the size is smaller than 800 bytes.
+ **Resolution status: **None at this time.

## Issue: The client\_info tool, distributed with Client SDK 3, deletes the contents of the path specified by the optional output argument
<a name="ki-all-9"></a>
+ **Impact: **All existing files and sub-directories under the specified output path may be permanently lost.
+ **Workaround: **Do not use the optional argument `-output {{path}}` when using the `client_info` tool.
+ **Resolution status: **This issue has been resolved in the [Client SDK 3.3.2 release](https://docs.aws.amazon.com/cloudhsm/latest/userguide/client-history.html#client-version-3-3-2). You must upgrade to this client to benefit from the fix.

## Issue: You receive an error when running the SDK 5 configure tool using the `--cluster-id` argument in containerized environments
<a name="ki-all-10"></a>

You receive the following error when using the --cluster-id argument with the Configure Tool:

`No credentials in the property bag`

This error is caused by an update to Instance Metadata Service Version 2 (IMDSv2). For more information, see the [IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) documentation.
+ **Impact:** This issue will impact users running the configure tool on SDK versions 5.5.0 and later in containerized environments and utilizing EC2 instance metadata to provide credentials.
+ **Workaround:** Set the PUT response hop limit to at least two. For guidance on how to do this, see [ Configure the instance metadata options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-options.html).

## Issue: You receive the error "Failed to create cert/key from provided pfx file. Error: NotPkcs8"
<a name="ki-all-11"></a>
+ **Workaround: **You can convert the custom SSL private key to PKCS8 format with openssl command: `openssl pkcs8 -topk8 -inform PEM -outform PEM -in {{ssl_private_key}} -out {{ssl_private_key_pkcs8}}`
+ **Resolution status: **This issue has been resolved in the [client SDK 5.12.0 release](client-version-previous.md#client-version-5-12-0). You must upgrade to this client version or later to benefit from the fix.

## Issue: ECDSA signing fails with "invalid mechanism" error starting with SDK 5.16
<a name="ki-all-12"></a>
+ **Impact: **ECDSA signing operations fail when using hash functions that are weaker than the key strength. This failure occurs because [FIPS 186-5](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) requires the hash function to be at least as strong as the key strength. 

  You might see an error similar to this in your client logs:

  ```
  [cloudhsm_provider::hsm1::session::ecdsa::sign::common][][] Digest security strength (80) is weaker than the key security strength (128)
  ```
+ **Workaround: **If you can't update your hash functions, you can migrate to non-FIPS clusters, which don't enforce the hash strength requirement. However, we recommend updating your hash functions to maintain FIPS compliance. 

   As an additional workaround, we have added a configuration option to bypass this requirement. Please note, this option is **not recommended**, as using ECDSA with weaker hash functions does not follow security best practices. To use this option, run the following command (replacing `configure-cli` with the configure tool for the SDK being used: [AWS CloudHSM Client SDK 5 configuration syntax](configure-tool-syntax5.md)): 

  ```
  sudo /opt/cloudhsm/bin/configure-cli --enable-ecdsa-with-weak-hash-function
  ```
+ **Resolution: **Use a hash function that is at least as strong as your ECDSA key. For information about hash function and ECDSA key strengths, see Tables 2 and 3 in [NIST SP 800-57 Part 1 Rev 5](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf). 

## Issue: Signing operations with prehashed data do not properly clear session tokens in interactive mode
<a name="ki-all-13"></a>
+ **Impact: **When using the CloudHSM CLI in interactive mode with SDK version 5.16.1, signing operations with prehashed data fail to clear session tokens properly. 
+ **Workaround: **Use single command mode instead of interactive mode when performing signing operations with prehashed data. This ensures proper token cleanup after each operation. 
+ **Resolution status: **This issue has been resolved in CloudHSM SDK 5.16.2. Upgrade to version 5.16.2 or later to benefit from the fix. 

## Issue: CloudHSM client library's default client certificate expires on Jan 31, 2026
<a name="ki-all-14"></a>
+ **Impact: **There is no impact to customers beyond Jan 31, 2026. All communications between the client and HSM are secured by client-HSM TLS as described [here](client-end-to-end-encryption.md). The client-HSM TLS uses customer owned/managed certificates which are configured by the customer during cluster initialization. 
+ **Resolution status: **Resolved. 

## Issue: Client SDK 5 connection fails due to weak CA certificate key
<a name="ki-all-15"></a>

After upgrading to Client SDK 5 version 5.17.0 or 5.17.1, your application fails to connect to the AWS CloudHSM cluster with the following error:

```
Certificate verification error with error code 67 and depth 1: CA certificate key too weak
```
+ **Impact: **Clusters that were initialized with a CA certificate using an RSA key weaker than 2048 bits will fail to connect on Client SDK 5 versions 5.17.0 and 5.17.1.
+ **Workaround: **Downgrade to a Client SDK 5 version earlier than 5.17.0 to restore connectivity to your cluster.
+ **Resolution status: **This issue has been resolved in [Client SDK 5.17.2](client-version-previous.md#client-version-5-17-2). Upgrade to version 5.17.2 or later to benefit from the fix.

## Issue: Cryptographic operations fail with "Sequence number is outside of window" errors under high concurrency
<a name="ki-all-16"></a>
+ **Impact: **Under high-concurrency workloads, Client SDK 5 can occasionally return transient operation failures. Client SDK 5 increases the volume of parallel operations to the HSM as part of its improved security posture. Under heavy load, thread scheduling delays can cause transient failures that are recoverable on retry.
+ **Workaround: **Implement application-level retry logic for transient errors. Refer to our [best practices guide](bp-application-integration.md). You may also reduce load on the client by limiting the number of parallel cryptographic operations or upgrading to an instance type with more CPU cores.
+ **Resolution status: **We have added retries in [Client SDK 5.17.2](client-version-previous.md#client-version-5-17-2). You must upgrade to this client version or later to benefit from the updates.

## Issue: ML-DSA is not supported on FIPS-mode clusters
<a name="ki-all-17"></a>
+ **Impact: **ML-DSA (Module-Lattice-Based Digital Signature Algorithm) key generation, signing, and verification are not currently supported on FIPS-mode clusters.
+ **Resolution: **This issue has been resolved. Customers can now use ML-DSA in both FIPS and non-FIPS modes in AWS CloudHSM Client SDK 5.18.

## Issue: ML-DSA key generation fails with `wrap-with-trusted` set to true
<a name="ki-all-18"></a>
+ **Impact: **In Client SDK 5.18.0 and 5.18.1, ML-DSA key pair generation fails if the private key template sets wrap-with-trusted to true. This affects `CKA_WRAP_WITH_TRUSTED` in the PKCS \#11 library, `WRAP_WITH_TRUSTED` in the JCE provider, and `wrap-with-trusted` in CloudHSM CLI.

  In CloudHSM CLI, you see the following error:

  ```
  Attribute wrap-with-trusted cannot be set to the value true by the user for this operation
  ```
+ **Workaround: **Generate the ML-DSA key pair without setting wrap-with-trusted. Then use the [key set-attribute](cloudhsm_cli-key-set-attribute.md) command from CloudHSM CLI to set `wrap-with-trusted` to true on the private key:

  ```
  aws-cloudhsm > key set-attribute --filter attr.label={{my_mldsa_private_key}} --name wrap-with-trusted --value true
  ```

  Replace {{my\_mldsa\_private\_key}} with the label of your ML-DSA private key.

  After you set `wrap-with-trusted` to true, you can't set it back to false.
+ **Resolution status: **We are working on a fix. We don't have an ETA at this time.