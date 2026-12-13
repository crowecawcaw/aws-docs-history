

# Security policies for AWS Transfer Family SFTP connectors

SFTP connector security policies in AWS Transfer Family allow you to limit the set of cryptographic algorithms (message authentication codes (MACs), key exchanges (KEXs), and cipher suites) associated with your SFTP connector. The following is a list of supported cryptographic algorithms for each SFTP connector security policy.

**Note**  
`TransferSFTPConnectorSecurityPolicy-2024-03` is the default security policy that is applied to SFTP connectors.

You can change the security policy for your connector. Select **Connectors** from the Transfer Family left navigation pane, and select your connector. Then select **Edit** in the **Sftp configuration** section. In the **Cryptographic algorithm options** section, choose any available security policy from the dropdown list in the **Security Policy** field.

## Cryptographic algorithms
<a name="connector-cryptographic-algorithms"></a>

For host keys, SFTP connectors support all the algorithms that are supported for Transfer Family servers, except for ed25519:
+ `rsa-sha2-256`
+ `rsa-sha2-512`
+ `ecdsa-sha2-nistp256`
+ `ecdsa-sha2-nistp384`
+ `ecdsa-sha2-nistp521`

Additionally, for host keys, we support `ssh-rsa`, but only for `TransferSFTPConnectorSecurityPolicy-2023-07`.

For authentication, SFTP connectors support the following key types:
+ `ssh-rsa`
+ `ecdsa`

## SFTP connector security policy details
<a name="connector-policy-details"></a>

The following table shows the specific cryptographic algorithms supported by each SFTP connector security policy.


<table>
<thead>
  <tr><th>Security policy</th><th>TransferSFTPConnectorSecurityPolicy-FIPS-2024-10</th><th>TransferSFTPConnectorSecurityPolicy-2024-03</th><th>TransferSFTPConnectorSecurityPolicy-2023-07 </th></tr>
</thead>
<tbody>
  <tr><th colspan="4"><b>Ciphers</b></th></tr>
  <tr><td>aes128-ctr</td><td></td><td></td><td>♦</td></tr>
  <tr><td>aes128-gcm@openssh.com</td><td>♦</td><td>♦</td><td>♦</td></tr>
  <tr><td>aes192-ctr</td><td></td><td>♦</td><td>♦</td></tr>
  <tr><td>aes256-ctr</td><td></td><td>♦</td><td>♦</td></tr>
  <tr><td>aes256-gcm@openssh.com</td><td>♦</td><td>♦</td><td>♦</td></tr>
  <tr><th colspan="4"><b>Kexs</b></th></tr>
  <tr><td>curve25519-sha256</td><td></td><td>♦</td><td>♦</td></tr>
  <tr><td>curve25519-sha256@libssh.org</td><td></td><td>♦</td><td>♦</td></tr>
  <tr><td>diffie-hellman-group14-sha1</td><td></td><td></td><td>♦</td></tr>
  <tr><td>diffie-hellman-group16-sha512</td><td></td><td>♦</td><td>♦</td></tr>
  <tr><td>diffie-hellman-group18-sha512</td><td></td><td>♦</td><td>♦</td></tr>
  <tr><td>diffie-hellman-group-exchange-sha256</td><td></td><td>♦</td><td>♦</td></tr>
  <tr><td>ecdh-sha2-nistp256</td><td>♦ </td><td></td><td></td></tr>
  <tr><td>ecdh-sha2-nistp384</td><td>♦ </td><td></td><td></td></tr>
  <tr><td>ecdh-sha2-nistp521</td><td>♦ </td><td></td><td></td></tr>
  <tr><th colspan="4"><b>Macs</b></th></tr>
  <tr><td>hmac-sha2-512-etm@openssh.com</td><td></td><td>♦</td><td>♦</td></tr>
  <tr><td>hmac-sha2-256-etm@openssh.com</td><td></td><td>♦</td><td>♦</td></tr>
  <tr><td>hmac-sha2-512</td><td>♦</td><td>♦</td><td>♦</td></tr>
  <tr><td>hmac-sha2-256</td><td>♦</td><td>♦</td><td>♦</td></tr>
  <tr><td>hmac-sha1</td><td></td><td></td><td>♦</td></tr>
  <tr><td>hmac-sha1-96</td><td></td><td></td><td>♦</td></tr>
  <tr><th colspan="4"><b>Host Key Algorithms</b></th></tr>
  <tr><td>rsa-sha2-256</td><td>♦</td><td>♦</td><td>♦</td></tr>
  <tr><td>rsa-sha2-512</td><td>♦</td><td>♦</td><td>♦</td></tr>
  <tr><td>ecdsa-sha2-nistp256</td><td>♦</td><td>♦</td><td>♦</td></tr>
  <tr><td>ecdsa-sha2-nistp384</td><td></td><td>♦ </td><td>♦</td></tr>
  <tr><td>ecdsa-sha2-nistp521</td><td></td><td>♦ </td><td>♦</td></tr>
  <tr><td>ssh-rsa</td><td></td><td> </td><td>♦</td></tr>
</tbody>
</table>
