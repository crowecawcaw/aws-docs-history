

# Troubleshooting

## Incomplete or failed export
<a name="discovery-tool-export-troubleshooting"></a>

If an export does not include all the data you expect, open the `export_summary.json` file in the export ZIP and check `overall_status` and each module's errors to identify which servers or data types were affected and why. For a description of the file, see [Understanding the export summary](discovery-tool-data-collection.md#discovery-tool-export-summary).

### Insufficient memory for export
<a name="discovery-tool-export-insufficient-memory"></a>

Before an export starts, the discovery tool estimates how much memory it needs. If there is not enough memory, the discovery tool doesn't start the export and displays the message `Insufficient memory for export`, followed by the estimated and available memory. This message does not mean that the service failed. To export your data, try the following, in order:

1. Export a smaller date range.

1. Export one module at a time.

1. Increase the VM's memory, and then raise the service memory limit. The service is limited to 14 GB of memory by default, so adding VM memory alone has no effect. For instructions, see [Disk and memory sizing](discovery-tool-disk-sizing.md).

### Process metrics stopped early because memory was low
<a name="discovery-tool-export-process-metrics-low-memory"></a>

If the appliance runs low on memory during an export, the discovery tool stops exporting process metrics and finishes the export with what it has. The export and the `process_metrics` module are `partial`. The module's error starts with `process_metrics stopped early: memory low`, and it lists the dates that are fully included, partially included, and omitted. The discovery tool exports the newest dates first, so the omitted dates are the oldest ones. To get the missing data, export **Process Metrics** again for the partially included and omitted dates.

### Another export is already in progress
<a name="discovery-tool-export-in-progress"></a>

The discovery tool runs one export at a time. Wait for the current export to finish, and then try again.

### Export fails through a proxy or load balancer
<a name="discovery-tool-export-proxy-timeout"></a>

A large export can take up to 30 minutes. If you access the discovery tool console through a reverse proxy or load balancer, set its timeout to more than 30 minutes.

### Update fails or the new version does not work
<a name="discovery-tool-update-fails"></a>

If an in-place update does not finish, or the discovery tool does not work after the update, roll back to the previous version. For more information, see [Rolling back a manual update](discovery-tool-configure.md#discovery-tool-updating-rollback).

## Discovery tool VM runs out of memory
<a name="discovery-tool-vm-out-of-memory"></a>

If the discovery tool VM runs out of memory, check whether the `sssd-kcm` service is using it. `sssd-kcm` is an operating system service with a known memory leak on Amazon Linux 2023. The discovery tool doesn't use it, so you can safely disable it.

**To check and disable sssd-kcm**

1. Access the discovery tool VM, and check which processes are using the most memory. For more information, see [Accessing the discovery tool VM](discovery-tool-configure.md#discovery-tool-vm-access).

   ```bash
   ps aux --sort=-rss | head
   ```

   The `RSS` column shows each process's memory in KB. If `sssd_kcm` is near the top with several GB, continue with the next step.

   If the VM already ran out of memory, you can also check the kernel log:

   ```bash
   sudo dmesg | grep -i -E "out of memory|oom-kill"
   ```
   + If the `oom-kill` line contains `global_oom`, the whole VM ran out of memory. The process that the kernel stopped, often `discovery_tool`, isn't necessarily the one using the most memory. Check `sssd_kcm` with the `ps` command above, and if it's large, continue with the next step.
   + If the `oom-kill` line contains `oom_memcg=/system.slice/discovery-tool.service`, the discovery tool reached its service memory limit. To increase the VM memory and the service memory limit, see [Disk and memory sizing](discovery-tool-disk-sizing.md).

1. Stop and disable `sssd-kcm`.

   ```bash
   sudo systemctl disable --now sssd-kcm sssd-kcm.socket
   ```

1. Confirm that the service is stopped.

   ```bash
   systemctl status sssd-kcm
   ```

   The output shows the service as inactive.

OVA and VHD images for version 1.0.2810 and later have `sssd-kcm` disabled. Self-update and manual updates don't change the operating system, so an appliance deployed from an earlier image keeps `sssd-kcm` enabled until you disable it.

## Verifying discovery tool connectivity to vCenter
<a name="discovery-tool-vcenter-connectivity"></a>

When you experience VMware module configuration errors follow these steps to verify connectivity:

**Access the discovery tool VM**
+ Log-in to the discovery tool VM, open Remote Console in vCenter
  + Username: discovery
  + Password: password

**Test vCenter Connectivity**

1. Test vCenter API Access:

   ```
   curl -v --insecure -u <username>:<password> https://<vcenter-ip-or-hostname>:443/mob
   ```

1. Expected Success Output:

   ```
   [ec2-user@discoverytool ~]$ curl -v --insecure -u <user>:<password> https://vcsa/mob > tmp.txt
     % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                    Dload  Upload   Total   Spent    Left  Speed
     0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0*   Trying 192.168.2.125:443...
   * Connected to vcsa (192.168.2.125) port 443 (#0)
   ...
   </xml>
   * Connection #0 to host vcsa left intact
   ```

**Test SSL Certificate**

1. Run this command:

   ```
   openssl s_client -showcerts -servername <hostname> -connect <hostname>:443
   ```

1. Expected Success Output:
   + Should show vSphere certificate details
   + Verifies SSL/TLS connectivity on port 443

   ```
   [ec2-user@discoverytool ~]$ openssl s_client -showcerts -servername vcsa -connect vcsa:443
   CONNECTED(00000003)
   depth=0 CN = vcsa.onpremsim.env, C = US
   verify error:num=20:unable to get local issuer certificate
   verify return:1
   depth=0 CN = vcsa.onpremsim.env, C = US
   verify error:num=21:unable to verify the first certificate
   verify return:1
   ---
   Certificate chain
    0 s:/CN=vcsa.onpremsim.env/C=US
      i:/CN=CA/DC=vsphere/DC=local/C=US/ST=California/O=vcsa.onpremsim.env/OU=VMware Engineering
   -----BEGIN CERTIFICATE-----
   ...
   -----END CERTIFICATE-----
   ---
   Server certificate
   subject=/CN=vcsa.onpremsim.env/C=US
   issuer=/CN=CA/DC=vsphere/DC=local/C=US/ST=California/O=vcsa.onpremsim.env/OU=VMware Engineering
   ---
   ```

## vCenter source connects but discovers no VMs
<a name="discovery-tool-vcenter-no-vms"></a>

If a vCenter source connects but its **Discovered VMs** value stays at 0, the vCenter account might not be able to view the ESXi hosts that run your VMs. The discovery tool doesn't collect a VM whose host the account can't view.

To check, choose **Download logs** in the **Discovery source status** table on the dashboard. In `app.log`, look for `VM processing failed: (vim.fault.NoPermission)` errors that name `vim.HostSystem`, followed by `Collected 0 VMs` for that vCenter server.

To fix this, assign the Read-Only role to the account at the vCenter root level with **Propagate to children** selected, or also on the ESXi hosts and clusters. The VMs appear after the next vCenter collection. For more information, see [VMware vCenter](discovery-tool-permissions.md#discovery-tool-permissions-vmware).

## WinRM Troubleshooting
<a name="discovery-tool-winrm-troubleshooting"></a>

If you're experiencing connectivity issues with WinRM, follow these steps to test the connection. These steps also apply to Hyper-V connectivity issues, because the discovery tool uses WinRM to communicate with Hyper-V hosts.

Test basic WinRM connectivity using ports 5985 (HTTP) and 5986 (HTTPS). We need to make sure that connectivity works on port 5986 (HTTPS)

```
# Check WinRM listener configuration
winrm enumerate winrm/config/listener

# Note: Replace <HOST> with the target computer's hostname or IP address. Adjust the username and password as needed. 
# Test WinRM connection on port 5985 (HTTP)
$cred = Get-Credential
Test-WSMan -Computer <HOST> -Authentication Negotiate -Credential $cred -Port 5985

# Test WinRM connection on port 5986 (HTTPS)
Test-WSMan -Computer <HOST> -Authentication Negotiate -Credential $cred -Port 5986
```

If the above tests fail, try establishing a PowerShell session with certificate validation disabled:

```
$cred = Get-Credential
$so = New-PsSessionOption -SkipCACheck -SkipCNCheck -SkipRevocationCheck
Enter-PSSession -ComputerName <HOST> -Credential $cred -Port 5985 -SessionOption $so
```

## Kerberos troubleshooting
<a name="discovery-tool-kerberos-troubleshooting"></a>

If you experience Kerberos authentication failures when collecting data from Windows servers, use the following sections to diagnose and resolve common issues.

### Verify network requirements
<a name="kerberos-verify-network"></a>

Before you troubleshoot Kerberos authentication, verify that the discovery tool can reach the required network endpoints.

**To verify network requirements for Kerberos**

1. Verify DNS resolution to the domain controller. Run the following command from the discovery tool VM:

   ```
   nslookup dc01.example.com
   ```

   Alternatively, you can use `dig`:

   ```
   dig dc01.example.com
   ```

   If DNS resolution fails, verify that the discovery tool VM is configured to use a DNS server that can resolve your Active Directory domain. Check `/etc/resolv.conf` and confirm that the nameserver entries point to your domain DNS servers.

1. Verify connectivity to the Key Distribution Center (KDC) on port 88. Run the following command:

   ```
   nc -zv dc01.example.com 88
   ```

   Expected output:

   ```
   Connection to dc01.example.com 88 port [tcp/kerberos] succeeded!
   ```

   If the connection fails, verify that no firewall rules block traffic from the discovery tool VM to the domain controller on port 88.

1. Verify connectivity to the target Windows servers on WinRM ports. Run the following commands:

   ```
   nc -zv <windows-server> 5985
   nc -zv <windows-server> 5986
   ```

   If the connection fails, verify that WinRM is enabled on the target server and that firewall rules allow inbound traffic on ports 5985 and 5986.

### Common Kerberos issues
<a name="kerberos-common-issues"></a>

The following are common Kerberos issues and their solutions.

**Server not found in Kerberos database**

Symptom: You receive this error during authentication.

This error has two common causes:
+ **Realm name not in uppercase** – Kerberos realms must be uppercase in your `krb5.conf` file. For example, use `EXAMPLE.COM` instead of `example.com`.
+ **Reverse DNS not working for a server that has no FQDN** – Kerberos builds its service principal name from the FQDN, so the discovery tool must map the IP address to the FQDN first. This cause applies only when the discovery tool has no FQDN for the server, such as a server that you imported from a CSV file with only an IP address. Run `getent hosts <target-ip>` on the discovery tool VM. If the command does not return the FQDN, add a PTR record, add an `/etc/hosts` entry, or use the FQDN. For more information, see [Using Kerberos with IP addresses](discovery-tool-configure.md#kerberos-ip-addresses).

The discovery tool tries a server's FQDN before its IP addresses. If the discovery tool has an FQDN for the server, it also tries the IP addresses as a fallback, so you might see this error for an IP address even though the FQDN attempt is the one that matters. In that case, look at the error for the FQDN attempt to find the cause.

**Account lockout prevention**

The discovery tool uses a backoff mechanism to prevent account lockouts from repeated failed authentication attempts. If your service account becomes locked out, you can reset the collection process by stopping and then starting the collection module through the discovery tool web UI at `https://<discovery-tool-vm-ip>:5000`.

**Message stream modified**

Symptom: Authentication fails with `Message stream modified`.

The KDC encrypted the service ticket for a different account than the target server's computer account. This error has two common causes:
+ **The service principal name is registered on a different account** – For example, `HTTP/<server-fqdn>` is registered on a service account instead of the server's computer account.
+ **The computer account password is out of sync** – The server's computer account password no longer matches Active Directory.

To check, ask your Active Directory administrator to run `setspn -Q HTTP/<server-fqdn>`, `setspn -Q WSMAN/<server-fqdn>`, and `setspn -X` on a domain-joined machine. Update the discovery tool to the latest version, which requests the `WSMAN` service principal name first. If the error continues, your administrator can move the service principal name to the server's computer account, or reset the computer account.

**Kerberos authentication deferred**

The discovery tool runs one Kerberos authentication at a time for each credential, to prevent account lockouts. Log entries that say `Kerberos authentication deferred` are informational. The discovery tool retries the authentication in the next collection cycle.

**kinit fails from CLI**

The following table lists common `kinit` errors and their solutions.


| Error | Cause | Solution | 
| --- | --- | --- | 
| Cannot find KDC for realm | The KDC hostname or IP address is not reachable, or the realm is not configured in krb5.conf. | Verify that the krb5.conf file contains the correct KDC hostname and realm. The realm name in the [realms] section must be uppercase and exactly match the realm that you use. The KDC entries must be Active Directory domain controllers. Add a realm entry for every domain that you collect from. If you set dns\_lookup\_kdc = false, the KDCs listed in krb5.conf are the only ones that the discovery tool uses, so verify them first. Confirm DNS resolution and network connectivity to the KDC on port 88. | 
| Preauthentication failed | The password for the service account is incorrect. | Verify the password and try again. If the account is locked out, unlock it in Active Directory before you retry. | 
| Client not found in Kerberos database | The principal name does not match any account in Active Directory. | Verify that the principal name matches the account name exactly, including case. Use the format username@REALM with the realm in uppercase. | 
| Cannot resolve network address for KDC | DNS cannot resolve the KDC hostname. | Verify DNS configuration in /etc/resolv.conf. Confirm that the DNS server can resolve the KDC hostname. Test with nslookup or dig. | 

**Collection fails despite successful kinit**

If `kinit` succeeds but data collection still fails, check the following:

1. Verify that the principal name used for collection matches the case used during `kinit` exactly.

1. Verify that the service account has the required permissions on the target servers.

1. Verify that WinRM is enabled on the target servers.

1. Verify that the hostname used for collection matches the hostname registered in Active Directory.

1. If the discovery tool has no FQDN for the server, such as a server that you imported by IP address only, check that the VM maps that IP address to the server's FQDN. Run `getent hosts <target-ip>` on the discovery tool VM. Kerberos builds its service principal name from the FQDN, not the IP address. Without a reverse mapping, the handshake fails even when `kinit` succeeds.

**Kerberos works for some servers but not others**

If Kerberos authentication succeeds for some servers but fails for others, investigate the following areas:

If your servers span multiple Active Directory domains, configure a separate Kerberos credential for each domain. Make sure that your `/etc/krb5.conf` file includes entries for all realms. Each domain requires its own credential with the correct `username@REALM` principal.

Compare the WinRM configuration on a working server with a failing server. Run the following command on each server:

```
winrm get winrm/config
```

Test connectivity with Remote Desktop to isolate the issue. The discovery tool uses the format `username@DOMAIN`, while Remote Desktop uses the format `DOMAIN\username`.

Verify that the service account is a member of the local Administrators group on the failing server. Run the following command on the target server:

```
net localgroup Administrators
```

SQL Server collection requires that the service account has local administrator access on the target server. For OS metrics, a non-administrator account can be used. For the requirements of each module, see [Windows servers (WinRM) — OS metrics](discovery-tool-permissions.md#discovery-tool-permissions-windows-os).

**FQDN unavailable for servers discovered through Hyper-V**

For servers discovered through Hyper-V, the discovery tool resolves the server FQDN from guest metadata provided by Integration Services, which is required for Kerberos SPN matching. If Integration Services is not running in the guest, the FQDN is unavailable and Kerberos authentication fails. Confirm that Integration Services is running in the guest (see [Guest agent requirements for OS-level collection](discovery-tool-setup.md#discovery-tool-guest-agent)).

### Kerberos configuration checklist
<a name="kerberos-checklist"></a>

Use the following checklist to verify your Kerberos configuration before you start data collection.
+ The `krb5.conf` file exists on the discovery tool VM.
+ The realm name is in uppercase in `krb5.conf`.
+ Running `kinit` with the service account succeeds without errors.
+ Running `klist` shows a valid, non-expired ticket.
+ The principal name matches the Active Directory account name exactly.
+ DNS resolution works for the KDC hostname.
+ Network connectivity to the KDC on port 88 is confirmed.
+ Network connectivity to target Windows servers on ports 5985 and 5986 is confirmed.
+ (Multi-domain) Each Active Directory domain has its own credential configured in the discovery tool, and `krb5.conf` contains `[realms]` and `[domain_realm]` entries for all domains.
+ (Servers with no FQDN) Running `getent hosts <target-ip>` returns the server's Active Directory FQDN, or the server is configured by FQDN instead.

## Oracle Database troubleshooting
<a name="discovery-tool-oracle-troubleshooting"></a>

To diagnose Oracle Database collection issues, such as missing data or errors, check the following.

### Connection refused or timeout
<a name="discovery-tool-oracle-connection-refused"></a>

Symptom: Oracle collection status shows a connection error for a server.

To troubleshoot this issue, check the following:
+ Verify that the Oracle listener is running on the target host: `lsnrctl status`
+ Verify network connectivity from the discovery tool to the Oracle host on port 1521 (or your custom port): `nc -zv <oracle-host> 1521`
+ Verify that firewall rules allow inbound connections on the Oracle listener port.
+ Verify the service name by running `lsnrctl services` on the Oracle host. If the service name is incorrect, the Oracle listener rejects the connection.

### Authentication failures (ORA-01017)
<a name="discovery-tool-oracle-ora-01017"></a>

Symptom: Collection fails with an invalid username or password error.

To troubleshoot this issue, check the following:
+ Verify that the Oracle service account exists and is not locked: `SELECT account_status FROM dba_users WHERE username = 'DISCOVERY_USER';`
+ Verify the password is correct by connecting manually: `sqlplus discovery_user/<password>@<host>:1521/<service_name>`
+ If the account is locked, unlock it: `ALTER USER discovery_user ACCOUNT UNLOCK;`

### Insufficient privileges (ORA-01031)
<a name="discovery-tool-oracle-ora-01031"></a>

Symptom: Connection succeeds but collection returns incomplete data.

To troubleshoot this issue, check the following:
+ Verify that SELECT\_CATALOG\_ROLE is granted: `SELECT * FROM dba_role_privs WHERE grantee = 'DISCOVERY_USER';`
+ Grant the required role if missing: `GRANT SELECT_CATALOG_ROLE TO discovery_user;`

### Manual credential shows error but auto-connect works
<a name="discovery-tool-oracle-manual-credential-error"></a>

When you pin a credential manually to a server, the discovery tool does not fall back if the connection fails. Verify that the port and service name that you configured on the credential match the Oracle listener on that specific server. If the server has a non-standard port or service name, update the credential configuration accordingly.

### OS-level fallback not detecting Oracle
<a name="discovery-tool-oracle-fallback-not-detecting"></a>

If no database credentials are configured and the OS-level fallback does not detect Oracle:
+ Verify that SSH or WinRM OS credentials are configured and working for the server (check OS metrics collection status).
+ For Linux hosts, verify that `/etc/oratab` exists or that Oracle process monitor (`pmon`) processes are running.
+ For Linux hosts, verify that the SSH user can read `/etc/oraInst.loc` and the Oracle inventory file that it points to. For details, see [Oracle Database OS-level detection (Linux)](discovery-tool-permissions.md#discovery-tool-permissions-oracle-linux).
+ For Windows hosts, verify that Oracle registry entries exist under `HKLM\SOFTWARE\Oracle` or that `oracle.exe` processes are running.

### Oracle status shows Warning with "Oracle inventory incomplete"
<a name="discovery-tool-oracle-inventory-incomplete"></a>

The discovery tool detected Oracle on the host but couldn't collect all of its data. The message names each item that wasn't collected and why. For Linux hosts, check that the SSH user can read the Oracle inventory, and that it has passwordless sudo to `oracle` and to each Oracle home's owner or connects as `root`. For more information about the messages and what each one means, see [Oracle Database OS-level detection (Linux)](discovery-tool-permissions.md#discovery-tool-permissions-oracle-linux).

## SNMP Troubleshooting
<a name="discovery-tool-snmp-troubleshooting"></a>

**Access the discovery tool VM**
+ Log-in to the discovery tool VM, open Remote Console in vCenter
  + Username: discovery
  + Password: password

**Install SNMP Tools (if needed)**
+ `sudo yum install net-snmp-utils -y`

**Test SNMP Connection to Linux Servers**

1. `snmptable -v 2c -c <COMMUNITY_STRING> <REMOTE_SERVER_IP> .1.3.6.1.2.1.6.13.1`

1. Example:

   ```
   #SNMPv2c:
   snmptable -v 2c -c public 192.168.1.100 .1.3.6.1.2.1.6.13.1
   
   #SNMPv3 (with authentication):
   snmptable -v 3 -u <username> -a MD5 -A <auth_password> 192.168.1.100 .1.3.6.1.2.1.6.13.1
   
   #SNMPv3 (with privacy):
   snmptable -v 3 -u <username> -a MD5 -A <auth_password> -x DES -X <priv_password> 192.168.1.100 .1.3.6.1.2.1.6.13.1
   ```

## Network collection errors
<a name="discovery-tool-network-collection-errors"></a>

### a terminal is required to read the password
<a name="discovery-tool-terminal-required"></a>

**Error:**

```
ss command failed on <host>: sudo: a terminal is required to read the password; either use the -S option to read from standard input or configure an askpass helper sudo: a password is required
```

The ss command is prompting for user password. The configured ssh user must be in the sudoers group and be configured with passwordless sudo for the ss/netstat command. To configure passwordless sudo:

1. Create a new sudoers file:

   ```
   sudo vi -f /etc/sudoers.d/<username>
   ```

1. Add the line:

   ```
   <username> ALL=(ALL) NOPASSWD: /usr/sbin/ss, /usr/bin/netstat
   ```

1. After this change, running `sudo ss -tnap` and `sudo netstat -tnap` should execute without prompting for a password

### Network collection ran without sudo
<a name="discovery-tool-non-sudo-warning"></a>

If you see the following warning on the **Discovered inventory** page:

```
Network collection ran without sudo. Process-level connection data may be missing.
```

This warning indicates that the SSH user account does not have sudo access on the target server. Without sudo, the discovery tool can still collect network connection data, but it cannot determine which process owns each connection. To collect complete process-level connection data, ensure the SSH user has sudo access on the target server.

## OS metrics collection errors
<a name="discovery-tool-os-metrics-collection-errors"></a>

### Missing server UUID for Linux servers
<a name="discovery-tool-missing-uuid"></a>

If the discovery tool is unable to collect the server UUID (showing as empty or missing) for Linux servers, verify that the SSH credentials configured for those servers have sudo privileges. The tool uses `dmidecode` to read the server UUID. If `dmidecode` isn't installed or fails, the tool falls back to reading `/sys/class/dmi/id/product_uuid`, which also requires sudo access. Without sudo, neither method can retrieve the UUID. On a host that has no DMI table, such as a Xen paravirtual guest, the tool reads `/sys/hypervisor/uuid` instead, which doesn't require sudo.

**Resolution:** Ensure the SSH user account provided to the discovery tool has sudo access on the target Linux servers.

### Server appears in inventory but is never collected
<a name="discovery-tool-inventory-not-collected"></a>

**Symptom**

A server appears in **Discovered inventory** with no IP address. The status columns of the modules that connect to the server, such as **Network status** and the OS metrics columns, show **Error** with a message that starts with `No valid IP addresses or hostname available`, and the server is counted under **Servers with errors**. This typically means the guest agent isn't supplying a guest address, so the discovery tool has nothing to connect to for OS-level collection.

**Checks**
+ On Hyper-V, run `Get-VMIntegrationService -VMName {{vm-name}}` on the Hyper-V host and confirm that the Key-Value Pair Exchange service is running.
+ On VMware, check the VMware Tools status for the virtual machine in the vSphere Client.

**Resolution**
+ Install and start the guest agent (VMware Tools or Hyper-V Integration Services) in the guest, and then wait for the next discovery cycle.
+ Alternatively, import the server from a CSV file with its IP address, which supplies the address directly. For more information, see [Import servers](discovery-tool-configure.md#discovery-tool-bare-metal-import).

For background on the guest-agent dependency, see [Guest agent requirements for OS-level collection](discovery-tool-setup.md#discovery-tool-guest-agent).

## Access issues in Discovered inventory
<a name="discovery-tool-access-issues"></a>

If you see a message in **Server collection status** such as Missing credentials, or Access denied:

1. Select the server on the table of discovered servers.

1. Choose **Manage access credential**. You can choose to:

   1. Select alternative credentials from the **Select credentials** dropdown. 

   1. Select **Use new credentials** and provide new credentials.

1. **Save**.

The discovery tool retries the connection after you save your changes.

## SSH key authentication troubleshooting
<a name="discovery-tool-ssh-key-troubleshooting"></a>

**Testing SSH key connectivity from the discovery tool**

If SSH key authentication fails, verify connectivity from the discovery tool to the target server:

1. Log in to the discovery tool (via vSphere console or SSH to the Linux host).

1. Test SSH connectivity using your private key:

   ```
   ssh -i /path/to/private_key -o StrictHostKeyChecking=no <username>@<target_ip>
   ```

1. If the connection succeeds, the issue is with how the key was uploaded to the discovery tool. Re-upload the key and verify the username matches.

1. If the connection fails, check the error message in the following table.


| Error message | Cause | Resolution | 
| --- | --- | --- | 
| Permission denied (publickey) | The public key is not in the target server's authorized\_keys file, or the username is wrong. | Add the public key to \~/.ssh/authorized\_keys on the target server for the correct user. Verify file permissions: chmod 700 \~/.ssh && chmod 600 \~/.ssh/authorized\_keys. | 
| Connection timed out after 20s | Port 22 is not reachable from the discovery tool. | Verify that port 22 is open between the discovery tool and the target server. Check firewalls and security groups. | 
| Connection refused | SSH service is not running on the target server. | Start the SSH service: sudo systemctl start sshd. | 
| Invalid SSH key for credential '{{name}}' | The key format is not supported, the key data is corrupted, or the passphrase is missing or incorrect. | Verify the key format is RSA, ECDSA, or Ed25519 in PEM, OpenSSH, or PKCS\#8 format. If the key is encrypted, make sure the passphrase is correct. | 

## Linux installer troubleshooting
<a name="discovery-tool-linux-installer-troubleshooting"></a>

**Port 5000 is already in use**

**Symptom:** The discovery tool service fails to start after installation.

**Resolution:** Identify and stop the process using port 5000:

```
sudo ss -tlnp | grep :5000
```

Stop the conflicting process, then restart the discovery tool:

```
sudo ./AWS-Transform-discovery-tool.sh start
```

## Common error messages
<a name="discovery-tool-ui-messages"></a>

This table describes common error messages and their explanations:


| Message | Location | Explanation | 
| --- | --- | --- | 
| A password has already been created | Create password page | Race condition when two users create passwords at the same time; refresh | 
| Export failed | Inventory page | Retry. If the error continues, choose Download logs on the dashboard and include the ZIP file when you contact AWS Support. For more information, see [Server collection statuses](discovery-tool-data-collection.md#discovery-tool-inventory-statuses). | 
| Insufficient memory for export | Inventory page | The export needs more memory than is available. For more information, see [Incomplete or failed export](#discovery-tool-export-troubleshooting). | 
| Another export is already in progress | Inventory page | Only one export runs at a time. Wait for the current export to finish, and then try again. | 
| Already running, so not started again: {{module names}} | Dashboard and Discovered inventory page | Collect data now didn't start the named modules, because a round of each is already running. The other modules started. Wait for the running round to finish, and then try again if you need to. | 
| Command timed out after 60s | Server collection status | A command on the target server did not complete within 60 seconds. This can occur on heavily loaded servers. Retry the collection or investigate the target server's load. | 
| One or more credentials contain unknown UUIDs | OS access page | Race condition when two users edit OS credentials at the same time; try again | 
| Invalid password | Sign-in page | Incorrect password for logging in; contact admin or reach out | 
| Your session has expired. Please log in again. | Sign-in page | Session has timed out, need to login again | 
| An internal error occurred | Various pages | Retry. If the error continues, choose Download logs on the dashboard and include the ZIP file when you contact AWS Support. | 
| Retention settings could not be read | Settings page | The discovery tool can't read your saved retention settings. To protect your settings and data, it turns off editing, saving, and pruning. Follow the fix in the message. Depending on the cause, it tells you to contact AWS Support, to check that the appliance data directory is readable and not locked, or to collect the appliance log. | 