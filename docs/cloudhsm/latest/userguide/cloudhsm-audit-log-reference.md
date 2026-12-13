

# AWS CloudHSM audit log reference

AWS CloudHSM records HSM management commands in audit log events. Each event has an operation code (`Opcode`) value that identifies the action that occurred and its response. You can use the `Opcode` values to search, sort, and filter the logs.

The following table defines the `Opcode` values in an AWS CloudHSM audit log.


<table>
<thead>
  <tr><th>Operation Code (Opcode)</th><th>Description</th></tr>
</thead>
<tbody>
  <tr><th colspan="2"><b>User Login</b>: These events include the user name and user type</th></tr>
  <tr><td><code>CN_LOGIN (0xd)</code></td><td><a href="cloudhsm_mgmt_util-loginLogout.md">User login</a></td></tr>
  <tr><td><code>CN_LOGOUT (0xe)</code></td><td><a href="cloudhsm_mgmt_util-loginLogout.md">User logout</a></td></tr>
  <tr><td><code>CN_APP_FINALIZE</code></td><td>The connection with the HSM was closed. Any session keys or quorum tokens from this connection were deleted.</td></tr>
  <tr><td><code>CN_CLOSE_SESSION</code></td><td>The session with the HSM was closed. Any session keys or quorum tokens from this session were deleted.</td></tr>
  <tr><th colspan="2"><b>User Management</b>: These events include the user name and user type</th></tr>
  <tr><td><code>CN_CREATE_USER (0x3)</code></td><td><a href="cloudhsm_mgmt_util-createUser.md">Create a crypto user (CU)</a></td></tr>
  <tr><td><code>CN_CREATE_CO</code></td><td><a href="cloudhsm_mgmt_util-createUser.md">Create a crypto officer (CO)</a></td></tr>
  <tr><td><code>CN_DELETE_USER</code></td><td><a href="cloudhsm_mgmt_util-deleteUser.md">Delete a user</a></td></tr>
  <tr><td><code>CN_CHANGE_PSWD</code></td><td><a href="cloudhsm_mgmt_util-changePswd.md">Change a user password</a></td></tr>
  <tr><td><code>CN_SET_M_VALUE</code></td><td>Set <a href="quorum-auth-chsm-cli.md">quorum authentication</a> (M of N) for a user action</td></tr>
  <tr><td><code>CN_APPROVE_TOKEN</code></td><td>Approve a <a href="quorum-auth-chsm-cli.md">quorum authentication</a> token for a user action</td></tr>
  <tr><td><code>CN_DELETE_TOKEN</code></td><td>Delete one or more <a href="quorum-auth-chsm-cli.md">quorum tokens</a></td></tr>
  <tr><td><code>CN_GET_TOKEN</code></td><td>Request a signing token to initiate a <a href="quorum-auth-chsm-cli.md">quorum operation</a></td></tr>
  <tr><th colspan="2"><b>Key Management</b>: These events include the key handle</th></tr>
  <tr><td><code>CN_GENERATE_KEY</code></td><td><a href="key_mgmt_util-genSymKey.md">Generate a symmetric key</a></td></tr>
  <tr><td><code>CN_GENERATE_KEY_PAIR (0x19)</code></td><td>Generate an asymmetric key pair</td></tr>
  <tr><td><code>CN_CREATE_OBJECT</code></td><td>Import a public key (without wrapping)</td></tr>
  <tr><td><code>CN_MODIFY_OBJECT</code></td><td>Set a key attribute</td></tr>
  <tr><td><code>CN_DESTROY_OBJECT (0x11)</code></td><td>Deletion of a <a href="https://docs.aws.amazon.com/cloudhsm/latest/userguide/manage-key-sync.html#concepts-key-sync">session key</a></td></tr>
  <tr><td><code>CN_TOMBSTONE_OBJECT</code></td><td>Deletion of a <a href="https://docs.aws.amazon.com/cloudhsm/latest/userguide/manage-key-sync.html#concepts-key-sync">token key</a></td></tr>
  <tr><td><code>CN_SHARE_OBJECT</code></td><td><a href="cloudhsm_mgmt_util-shareKey.md">Share or unshare a key</a></td></tr>
  <tr><td><code>CN_WRAP_KEY</code></td><td>Export an encrypted copy of a key (<a href="key_mgmt_util-wrapKey.md">wrapKey</a>)</td></tr>
  <tr><td><code>CN_UNWRAP_KEY</code></td><td>Import an encrypted copy of a key (<a href="key_mgmt_util-unwrapKey.md">unwrapKey</a>)</td></tr>
  <tr><td><code>CN_DERIVE_KEY</code></td><td>Derive a symmetric key from an existing key</td></tr>
  <tr><td><code>CN_NIST_AES_WRAP</code></td><td>Encrypt or decrypt a key with an AES key</td></tr>
  <tr><td><code>CN_INSERT_MASKED_OBJECT_USER</code></td><td>Insert an encrypted key with attributes from another HSM in the cluster.</td></tr>
  <tr><td><code>CN_EXTRACT_MASKED_OBJECT_USER</code></td><td>Wraps/encrypts a key with attributes from the HSM to be sent to another HSM in the cluster.</td></tr>
  <tr><th colspan="2"><b>Session Management</b></th></tr>
  <tr><td><code>CN_ENCRYPT_SESSION_V2 (0x107)</code></td><td>Establishes an authenticated end-to-end encrypted session.</td></tr>
  <tr><td><code>END_MARKER_OPCODE (0xffff)</code></td><td>Inserts an end-marker in the audit logs buffer indicating no more loggable commands are allowed on the HSM</td></tr>
  <tr><th colspan="2"><b>Back up HSMs</b></th></tr>
  <tr><td><code>CN_BACKUP_BEGIN</code></td><td>Begin the backup process</td></tr>
  <tr><td><code>CN_BACKUP_END</code></td><td>Completed the backup process</td></tr>
  <tr><td><code>CN_RESTORE_BEGIN</code></td><td>Begin restoring from a backup</td></tr>
  <tr><td><code>CN_RESTORE_END</code></td><td>Completed the restoration process from a backup</td></tr>
  <tr><th colspan="2"><b>Certificate-Based Authentication</b></th></tr>
  <tr><td><code>CN_CERT_AUTH_STORE_CERT</code></td><td>Stores the cluster certificate</td></tr>
  <tr><th colspan="2"><b>HSM Instance Commands</b></th></tr>
  <tr><td><code>CN_INIT_TOKEN (0x1)</code></td><td>Start the HSM initialization process</td></tr>
  <tr><td><code>CN_INIT_DONE</code></td><td>The HSM initialization process has finished</td></tr>
  <tr><td><code>CN_GEN_KEY_ENC_KEY</code></td><td>Generate a key encryption key (KEK)</td></tr>
  <tr><td><code>CN_GEN_PSWD_ENC_KEY (0x1d)</code></td><td>Generate a password encryption key (PEK)</td></tr>
  <tr><th colspan="2"><b>HSM crypto commands</b></th></tr>
  <tr><td><code>CN_FIPS_RAND</code></td><td>Generate a FIPS-compliant random number<sup><a href="#hsm-audit-log-note-1">1</a></sup></td></tr>
</tbody>
</table>


[1] Only gets logged for hsm1.medium clusters.