

# AWS Workload Credentials Provider

The AWS Workload Credentials Provider automates the use of [public](https://docs.aws.amazon.com/acm/latest/userguide/acm-exportable-certificates.html), [private](https://docs.aws.amazon.com/acm/latest/userguide/export-private.html), and Amazon N2 certificates exported from ACM. The provider periodically retrieves certificates and their private keys, writes them to configured paths, and optionally runs a command to reload dependent services such as web servers.

The provider can also send telemetry about the certificates it deploys and the TLS endpoints it finds on your hosts, so that certificate inventory for organizations can include them. Telemetry requires version 4.0.0 or later and is sent only from Amazon EC2, Amazon ECS, and Amazon EKS, not from on-premises servers or AWS Lambda. Telemetry is off until you turn it on. For more information, see [Certificate and TLS endpoint telemetry](acm-cert-automation-telemetry.md).

**Tip**  
For publicly trusted certificates, you can instead use the ACME protocol to automate issuance and renewal directly on your hosts with industry-standard ACME clients, without exporting certificates from ACM. For more information, see [ACME certificate automation](acm-acme.md).

You can use the Workload Credentials Provider with the following compute environments:
+ Amazon Elastic Compute Cloud (Amazon EC2)
+ On-premises servers with AWS credentials
+ The provider can run as a sidecar in Amazon Elastic Container Service (Amazon ECS) tasks, Amazon Elastic Kubernetes Service (Amazon EKS) pods, and Docker Compose deployments on Amazon EC2. For more information, see [Deploy the provider in containers on Amazon EC2, Amazon ECS, and Amazon EKS](#acm-cert-automation-containers).

The Workload Credentials Provider uses IAM role assumption to retrieve certificates. On hosts, it runs as a system service on Linux and Windows under a dedicated low-privilege user and writes certificate files with restricted permissions. In containers, it runs as the container's process and writes certificate files to a shared volume.

**Important**  
Only exportable certificates can be used with this provider. For more information, see [AWS Certificate Manager exportable public certificates](acm-exportable-certificates.md) and [Exporting a private certificate](https://docs.aws.amazon.com/acm/latest/userguide/export-private.html).

The AWS Workload Credentials Provider is open source. For source code and contributions, see the [aws-workload-credentials-provider](https://github.com/aws/aws-workload-credentials-provider) repository on the GitHub website.

## How certificate automation works
<a name="acm-cert-automation-refresh"></a>

The provider uses a scheduler that refreshes each configured certificate on a fixed interval:
+ The refresh interval is 24 hours.
+ On each cycle, the provider exports the certificate, compares it against the files on disk, and writes new files only if the content has changed.
+ When certificate files are updated, the configured `refresh_command` runs (for example, to reload NGINX or Apache). On a host, the provider runs the command. In a container, `wcp-watcher` runs it in the TLS server container.
+ If certificate content hasn't changed, the refresh command is skipped.

The provider performs an initial refresh on every system boot and shortly after service startup, with a small random jitter to avoid synchronized API calls when multiple providers start simultaneously across the fleet.

The provider also supports dynamic configuration reload, allowing you to add, remove, or modify certificates without reinstalling. For more information, see [Dynamic configuration reload](#acm-cert-automation-reload).

## Prerequisites
<a name="acm-cert-automation-prereqs"></a>

Before you install the provider on a host, ensure you have the following:
+ A Linux instance with systemd (Amazon Linux 2023, Ubuntu 20.04\+, or RHEL 8\+)
+ Or a Windows instance running Windows Server 2016 or later with PowerShell 5.1 or later
+ Administrator access to run the installer
+ An exportable certificate in ACM
+ An IAM role with ACM export permissions (see [Required permissions](#acm-cert-automation-permissions))
+ AWS credentials available to the provider (instance profile, environment variables, credential file, or a container task or pod role)

If you deploy in containers, you don't need the host operating system or administrator prerequisites. The certificate, permissions, and credentials requirements still apply. For more information about container setup, see [Deploy the provider in containers on Amazon EC2, Amazon ECS, and Amazon EKS](#acm-cert-automation-containers).

## Install the provider
<a name="acm-cert-automation-install"></a>

The following procedures install the provider on Linux and Windows hosts. For Docker Compose deployments on Amazon EC2, Amazon ECS tasks, or Amazon EKS pods, see [Deploy the provider in containers on Amazon EC2, Amazon ECS, and Amazon EKS](#acm-cert-automation-containers).

This table lists download links for pre-built provider binaries. Windows releases include a signature. After you download the binary for your platform, run the installer.


| Platform | Architecture | Download URL | Checksum (SHA-256) | 
| --- | --- | --- | --- | 
| Linux | x86-64 | [Download for Linux x86-64 (3.2.0)](https://artifacts.awcp.global.on.aws/3.2.0/x86_64-unknown-linux-gnu/aws-workload-credentials-provider) | bccc74d27cd6da97937c131b028e6a9deae945b4cbec77c6fe63a27d465447e3 | 
| Linux | Aarch64 | [Download for Linux AArch64 (3.2.0)](https://artifacts.awcp.global.on.aws/3.2.0/aarch64-unknown-linux-gnu/aws-workload-credentials-provider) | 3d939c48b9f1cc061027522398f744d2bc34900c862d6bdfb94fcab37aee9dc3 | 
| Windows | x86-64 | [Download for Windows x86-64 (3.2.0)](https://artifacts.awcp.global.on.aws/3.2.0/x86_64-pc-windows-msvc/aws-workload-credentials-provider.exe) | 06e97a10dd58d88ec54d6dc57b3f1aade43fab9164e72c813373d5532daa4849 | 

------
#### [ Linux ]

On Amazon EC2 and other Linux instances, you can install the provider using the RPM package (available for AL2023). You can also build and install from source.

**Option A: Install the RPM package (AL2023)**

1. 

**Install the package**

   Install the RPM package. The package manager finds the latest version for you:

   ```bash
   sudo dnf install aws-workload-credentials-provider
   ```

   The RPM package installs the binary and helper scripts to `/opt/aws/workload-credentials-provider/`. It creates the `aws-wcp` service user, then installs and starts the AWS Secrets Manager and token services. It also stages the ACM certificate automation service, which you enable in a later step.

1. 

**Create a configuration file**

   Create a TOML configuration file with your certificate details. For examples, see [Configure the provider](#acm-cert-automation-configure).

1. 

**Enable certificate automation**

   Run the ACM setup script with your configuration file to install, enable, and start the certificate automation service:

   ```bash
   sudo /opt/aws/workload-credentials-provider/bin/install-acm.sh --config /path/to/your/config.toml
   ```

   The setup script accepts the following options:
   + `--config <file>` – The configuration file with ACM certificate entries.
   + `--no-start` – Install the service but don't start it.
   + `--no-privileges` – Skip Linux capabilities on the service.
   + `--no-sudoers` – Skip sudoers generation for refresh commands.

**Option B: Build and install from source**

1. 

**Build the provider from source**

   Alternatively, you can build the provider from source. Follow the instructions at [Install Rust](https://www.rust-lang.org/tools/install) on the Rust website to install the Rust toolchain.

   ```bash
   cargo build --release
   ```

   The executable is at `target/release/aws-workload-credentials-provider`.

1. 

**Create a configuration file**

   Create a TOML configuration file with your certificate details. For examples, see [Configure the provider](#acm-cert-automation-configure). The installer copies this file to `/etc/aws-workload-credentials-provider/config.toml` automatically when you use the `--config` option.

1. 

**Run the installer**

   Run the install script as root:

   ```bash
   cd aws_workload_credentials_provider_common/configuration
   sudo ./install --config /path/to/your/config.toml
   ```

1. 

**(Optional) Provide AWS credentials**

   On Amazon EC2 instances with an attached instance profile, the provider obtains credentials automatically. For other environments, create a systemd override file to inject credentials:

   ```bash
   sudo mkdir -p /etc/systemd/system/aws-workload-credentials-provider-acm.service.d
   sudo tee /etc/systemd/system/aws-workload-credentials-provider-acm.service.d/creds.conf > /dev/null <<EOF
   [Service]
   Environment="AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE"
   Environment="AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
   Environment="AWS_REGION=us-west-2"
   EOF
   sudo systemctl daemon-reload
   sudo systemctl restart aws-workload-credentials-provider-acm
   ```

------
#### [ Windows ]

1. 

**Build the provider from source**

   Alternatively, you can build the provider from source for Windows. Follow the instructions at [Install Rust](https://www.rust-lang.org/tools/install) on the Rust website to install the Rust toolchain.

   ```powershell
   cargo build --release
   ```

   The executable is at `target\release\aws-workload-credentials-provider.exe`.

1. 

**Create a configuration file**

   Create a TOML configuration file with your certificate details. For examples, see [Configure the provider](#acm-cert-automation-configure). The installer copies this file to `C:\ProgramData\AWS\WorkloadCredentialsProvider\config.toml` automatically when you use the `-Config` parameter.

1. 

**Run the installer**

   Run the install script as Administrator:

   ```powershell
   cd aws_workload_credentials_provider_common\configuration
   .\install.ps1 -Config C:\path\to\your\config.toml
   ```

   To install without starting the service:

   ```powershell
   .\install.ps1 -Config C:\path\to\your\config.toml -NoStart
   ```

1. 

**(Optional) Provide AWS credentials**

   On Amazon EC2 instances with an attached instance profile, the provider obtains credentials automatically through IMDS. For other environments, set environment variables for the service through the Windows Registry:

   ```powershell
   $regPath = "HKLM:\SYSTEM\CurrentControlSet\Services\AWSWorkloadCredentialsProvider-ACM"
   $envVars = @(
       "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE",
       "AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
       "AWS_REGION=us-west-2"
   )
   New-ItemProperty -Path $regPath -Name "Environment" -Value $envVars -PropertyType MultiString -Force
   Restart-Service AWSWorkloadCredentialsProvider-ACM
   ```

------

## Deploy the provider in containers on Amazon EC2, Amazon ECS, and Amazon EKS
<a name="acm-cert-automation-containers"></a>

For Docker Compose deployments on Amazon EC2, Amazon ECS tasks, or Amazon EKS pods, run the provider as a sidecar container. The provider binary runs directly as the sidecar container's process instead of using the host installer. The provider writes the certificate and private key files to a volume shared with the TLS server container. To install the provider directly on an Amazon EC2 instance, see [Install the provider](#acm-cert-automation-install).

If your TLS server, such as NGINX or Apache, doesn't reload changed certificate files on its own, run `wcp-watcher` in the TLS server container to reload it after each certificate refresh.

For image build instructions, an Amazon ECS task definition, and an Amazon EKS deployment manifest, see [Running as a Certificate Manager Sidecar](https://github.com/aws/aws-workload-credentials-provider#-running-as-a-certificate-manager-sidecar-) in the aws-workload-credentials-provider README on the GitHub website.

## Configure the provider
<a name="acm-cert-automation-configure"></a>

Create a TOML configuration file with your certificate details. On a Linux host, the installer copies this file to `/etc/aws-workload-credentials-provider/config.toml` when you use the `--config` option.

The following examples are for host installations. For containers, see [Deploy the provider in containers on Amazon EC2, Amazon ECS, and Amazon EKS](#acm-cert-automation-containers).

------
#### [ NGINX ]

```ini
[logging]
log_level = "info"
log_to_file = true

[capabilities.acm]
enabled = true

[[capabilities.acm.certificates]]
certificate_arn = "arn:aws:acm:us-west-2:123456789012:certificate/abcd1234-5678-90ab-cdef-EXAMPLE11111"
role_arn = "arn:aws:iam::123456789012:role/ACMExportRole"
certificate_path = "/etc/pki/tls/certs/example.com.crt"
private_key_path = "/etc/pki/tls/private/example.com.key"
chain_path = "/etc/pki/tls/certs/example.com-chain.pem"
refresh_command = "/usr/sbin/nginx -s reload"
```

------
#### [ Apache ]

```ini
[logging]
log_level = "info"
log_to_file = true

[capabilities.acm]
enabled = true

[[capabilities.acm.certificates]]
certificate_arn = "arn:aws:acm:us-west-2:123456789012:certificate/abcd1234-5678-90ab-cdef-EXAMPLE11111"
role_arn = "arn:aws:iam::123456789012:role/ACMExportRole"
certificate_path = "/etc/ssl/certs/example.com.crt"
private_key_path = "/etc/ssl/private/example.com.key"
chain_path = "/etc/ssl/certs/example.com-chain.pem"
refresh_command = "/bin/systemctl reload httpd"
```

------
#### [ Apache (Windows) ]

```ini
[logging]
log_level = "info"
log_to_file = true

[capabilities.acm]
enabled = true

[[capabilities.acm.certificates]]
certificate_arn = "arn:aws:acm:us-west-2:123456789012:certificate/abcd1234-5678-90ab-cdef-EXAMPLE11111"
role_arn = "arn:aws:iam::123456789012:role/ACMExportRole"
certificate_path = 'C:\Apache24\conf\ssl\example.com.crt'
private_key_path = 'C:\Apache24\conf\ssl\example.com.key'
chain_path = 'C:\Apache24\conf\ssl\example.com-chain.pem'
refresh_command = 'C:\Apache24\bin\httpd.exe -k restart'
```

------

**Note**  
When `chain_path` is omitted, the certificate chain is appended to the file at `certificate_path` to produce a fullchain file. This is compatible with web servers that expect a single file containing the certificate and its chain.

### Dynamic configuration reload
<a name="acm-cert-automation-reload"></a>

On a host, you can update the provider's configuration without reinstalling by running the `acm reload` command. This validates the new configuration, updates permissions to match the new certificate paths, and restarts the service.

In a container, update the configuration and restart the provider container. If the configuration is built into the image, rebuild and redeploy it. For container deployment instructions, see [Deploy the provider in containers on Amazon EC2, Amazon ECS, and Amazon EKS](#acm-cert-automation-containers).

Certificates removed from the configuration stop being refreshed. New certificates begin their first export immediately. Each certificate runs as an independent task, so a failure in one does not affect others.

------
#### [ Linux ]

```bash
aws-workload-credentials-provider acm reload --config /path/to/new-config.toml
```

------
#### [ Windows ]

```powershell
& 'C:\Program Files\AWS\WorkloadCredentialsProvider\bin\aws-workload-credentials-provider.exe' acm reload -Config C:\path\to\new-config.toml
```

------

## Required permissions
<a name="acm-cert-automation-permissions"></a>

### Base credentials
<a name="acm-cert-automation-permissions-base"></a>

The provider uses one of the following base identities: an instance profile, environment credentials, an Amazon ECS task role, an IAM role associated with an Amazon EKS Kubernetes service account through IAM roles for service accounts (IRSA), or an Amazon EKS Pod Identity role. The base identity must be able to assume the role specified in each certificate's `role_arn`:

```json
{
    "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::123456789012:role/ACMExportRole"
}
```

If the provider can't assume the role, verify that the base identity is the one the workload uses, that its policy allows `sts:AssumeRole` on the configured `role_arn`, and that the certificate export role's trust policy allows the base identity. For Amazon EKS Pod Identity, the identity policy and trust policy must also allow `sts:TagSession`. For container role setup, see [Deploy the provider in containers on Amazon EC2, Amazon ECS, and Amazon EKS](#acm-cert-automation-containers).

### Certificate export role
<a name="acm-cert-automation-permissions-export-role"></a>

The role specified in `role_arn` requires the following permissions:

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "acm:ExportCertificate",
            "Resource": "arn:aws:acm:us-west-2:123456789012:certificate/*"
        }
    ]
}
```

The role's trust policy must allow the provider's base identity to assume it:

```json
{
    "Version": "2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::123456789012:role/EC2InstanceRole"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

### Refresh command permissions on hosts
<a name="acm-cert-automation-permissions-refresh"></a>

This section applies to host installations. In a container, `wcp-watcher` runs the `refresh_command`. For more information, see [Deploy the provider in containers on Amazon EC2, Amazon ECS, and Amazon EKS](#acm-cert-automation-containers).

On Linux, the provider executes the configured `refresh_command` through `sudo`. The installer generates a sudoers entry at `/etc/sudoers.d/aws-workload-credentials-provider` that permits the provider user to run the exact configured command without a password prompt.

**Important**  
Ensure `/etc/sudoers` includes the `/etc/sudoers.d` directory. The installer warns if this include directive is not present. Without it, the generated sudoers file has no effect and refresh commands will fail.

On Windows, the provider triggers the `refresh_command` as a SYSTEM scheduled task.

## Verify the installation
<a name="acm-cert-automation-verify"></a>

After you install the provider on a host, verify it is running and certificates are being written:

------
#### [ Linux ]

1. **Check service status:**

   ```bash
   sudo systemctl status aws-workload-credentials-provider-acm
   ```

1. **Review provider logs:**

   ```bash
   cat /opt/aws/workload-credentials-provider/logs/acm_provider.log
   ```

1. **Verify certificate files exist:**

   ```bash
   ls -la /etc/pki/tls/certs/example.com.crt
   ls -la /etc/pki/tls/private/example.com.key
   ```

1. **Validate certificate content:**

   ```bash
   openssl x509 -in /etc/pki/tls/certs/example.com.crt -noout -subject -dates
   ```

------
#### [ Windows ]

1. **Check service status:**

   ```powershell
   Get-Service AWSWorkloadCredentialsProvider-ACM | Format-List Name, Status, StartType
   ```

1. **Review provider logs:**

   ```powershell
   Get-Content "C:\ProgramData\AWS\WorkloadCredentialsProvider\logs\acm_provider.log" -Tail 20
   ```

1. **Verify certificate files exist:**

   ```powershell
   Get-Item C:\certs\example.com.crt
   Get-Item C:\certs\example.com.key
   ```

1. **Validate certificate content:**

   ```powershell
   $cert = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2("C:\certs\example.com.crt")
   $cert | Select-Object Subject, NotBefore, NotAfter
   ```

------

## Configuration reference
<a name="acm-cert-automation-config-reference"></a>


| Field | Required | Default | Description | 
| --- | --- | --- | --- | 
| logging.log\_level | No | info | Logging verbosity: debug, info, warn, error, none | 
| logging.log\_to\_file | No | true | Write logs to file (true) or stdout/stderr (false) | 
| capabilities.acm.enabled | No | false | Enable or disable the ACM capability | 
| certificates[].certificate\_arn | Yes | — | ARN of the ACM certificate to export | 
| certificates[].role\_arn | Yes | — | IAM role ARN to assume for the ExportCertificate call | 
| certificates[].certificate\_path | Yes | — | Absolute path to write the certificate file | 
| certificates[].private\_key\_path | Yes | — | Absolute path to write the private key file | 
| certificates[].chain\_path | No | — | Absolute path to write the certificate chain. If omitted, chain is appended to certificate\_path | 
| certificates[].refresh\_command | No | — | Command to run after certificate files are updated. Must be an absolute path | 
| certificates[].certificate\_and\_chain\_permission | No | 0600 | File permissions for cert and chain files (Linux mode format) | 
| certificates[].key\_permission | No | 0600 | File permissions for the private key file (Linux mode format) | 

Container deployments use additional fields, such as `watcher_id`, `watcher_config_dir`, and `watcher_requests_dir`. For more information about container setup, see [Deploy the provider in containers on Amazon EC2, Amazon ECS, and Amazon EKS](#acm-cert-automation-containers).

## Logging
<a name="acm-cert-automation-logging"></a>

On a Linux host, the provider logs to `/opt/aws/workload-credentials-provider/logs/acm_provider.log`.

On a Windows host, the provider logs to `C:\ProgramData\AWS\WorkloadCredentialsProvider\logs\acm_provider.log`. Service start and stop events are also recorded in the Windows Application Event Log under the source `AWSWorkloadCredentialsProvider-ACM`.

**Log rotation** — The provider creates a new log file when the current file reaches 10 MB, and stores up to five archived log files.

**AWS service logging** — When the provider calls `ExportCertificate`, that call is recorded in AWS CloudTrail with a user agent string containing `aws-workload-credentials-provider`. The provider's internal operations (scheduler cycles, file writes) appear only in the local log.

You can configure logging with the `log_level` and `log_to_file` settings. For more information, see [Configuration reference](#acm-cert-automation-config-reference).