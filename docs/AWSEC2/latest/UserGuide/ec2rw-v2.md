

# Troubleshoot impaired Windows instance with the EC2Rescue V2 PowerShell module

With EC2Rescue V2, you can troubleshoot Amazon EC2 Windows instances by collecting diagnostics, repairing common connectivity and startup settings, and restoring Windows registry state. EC2Rescue V2 is a PowerShell module. You run all operations with one command, `Invoke-EC2Rescue`, and choose one of the following actions:


| Action | Running instance (`-Online`) | Attached instance volume (`-Offline`) | 
| --- | --- | --- | 
| Collect | Supported | Supported | 
| Rescue | Not supported | Supported | 
| Restore | Not supported | Supported | 

EC2Rescue V2 uses the EC2Rescue V1 group names and some of the V1 item names. Other item names differ. If you specify an item name that doesn't exist in a group, EC2Rescue V2 displays a warning and skips the item. Before you reuse a V1 script, replace the V1 `Collect` item names in the following table.


| EC2Rescue V1 item | EC2Rescue V2 item | 
| --- | --- | 
| ec2launch.Logs | ec2launch.Log Files | 
| ec2launch.Config | ec2launch.Configuration Files | 
| sysprep.Log Files | sysprep.Sysprep Logs | 
| `driver-setup.SetupAPI Log Files`, `driver-setup.DPInst Log File`, and `driver-setup.AWS PV Setup Log File` | driver-setup.All Driver Setup Logs | 
| `registry.SYSTEM` and `registry.SOFTWARE` | registry.Registry Hive Export | 
| registry.BCD | boot-config.BCD Hive | 
| windows-update.Log Files | windows-update.Windows Update Log Files | 
| system-info.MSInfo32 Output | system-info.System Information Report | 
| `cloudendure.Migrate Script Logs`, `cloudendure.Driver Logs`, and `cloudendure.CloudEndure File List` | cloudendure.CloudEndure Logs | 

The default `eventlog` group in EC2Rescue V2 also collects the Security event log. EC2Rescue V2 doesn't provide the V1 `EC2RescueCmd.exe` command line interface, the V1 text output, or every V1 item. For a comparison of the two versions, see [Troubleshoot impaired Amazon EC2 Windows instance using EC2Rescue](Windows-Server-EC2Rescue.md).

## Requirements
<a name="ec2rw-v2-requirements"></a>

To use EC2Rescue V2, you need the following resources:
+ The instance that runs EC2Rescue V2 must run Windows Server 2016 through Windows Server 2025. This is the running instance for online Collect, or the rescue instance for offline actions.
**Note**  
For offline actions, the target volume can also be from an older Windows Server version that uses EC2Config, such as Windows Server 2012 R2. The `ec2config` items apply to these volumes.
+ You must run EC2Rescue V2 in Windows PowerShell 5.1 (`powershell.exe`). PowerShell 7 (`pwsh.exe`) and non-Windows hosts aren't supported.
+ You must run an elevated PowerShell session (**Run as administrator**). If the session isn't elevated, the command stops with the following error: `EC2Rescue requires administrative privileges. Re-run from an elevated (Run as administrator) session.`
+ For offline actions, you must attach the target Amazon EBS volume from the affected instance to a Windows rescue instance.
+ For offline actions, you must know the Amazon EC2 block device name of that volume, for example `xvdf` or `/dev/sdg`. For more information, see [Prepare for offline recovery](#ec2rw-v2-offline).

For best results, use a rescue instance that runs the same Windows Server version as the target volume when possible, but that wasn't launched from the same AMI. If both disks have the same disk signature, Windows assigns a new signature to the target disk when it comes online, even with `-CheckOnly -NoFixSignature`. EC2Rescue V2 reads the Windows version from the registry on the target volume and doesn't compare it with the version of the rescue instance.

## Install EC2Rescue V2 and check the version
<a name="ec2rw-v2-install"></a>

EC2Rescue V2 ships as a ZIP file that contains an `EC2Rescue` module folder.

**To install EC2Rescue V2**

1. Download the EC2Rescue V2 ZIP file. You extract it into `$env:ProgramFiles\WindowsPowerShell\Modules` in a later step.

   To download the latest release, use [the latest EC2Rescue V2 ZIP file](https://s3.amazonaws.com/ec2rescue/windows/EC2RescueV2_latest.zip).

   Keep the downloaded ZIP file so that you can identify the version that you used during recovery. The file name of `EC2RescueV2_latest.zip` doesn't include the version. To check the installed version, run `Get-Module` as shown later in this procedure.

1. Open Windows PowerShell as administrator.

1. If you're replacing an existing installation, close the sessions that use the old module, and move the existing `EC2Rescue` folder out of `$env:ProgramFiles\WindowsPowerShell\Modules`. Keep only one release in this directory.

1. Extract the ZIP file into the PowerShell module directory. When prompted, enter the full path to the downloaded ZIP file.

   ```powershell
   $zipPath = Read-Host 'Full path to the downloaded EC2Rescue V2 ZIP'
   Expand-Archive -LiteralPath $zipPath -DestinationPath "$env:ProgramFiles\WindowsPowerShell\Modules"
   ```

   The ZIP file contains an `EC2Rescue` folder, so the module manifest is at `$env:ProgramFiles\WindowsPowerShell\Modules\EC2Rescue\EC2Rescue.psd1`.

1. Check the signatures of the PowerShell files before you import the module. AWS signs the PowerShell files in the public release. The following command checks the Authenticode signature of each PowerShell file in the module:

   ```powershell
   $modulePath = Join-Path $env:ProgramFiles 'WindowsPowerShell\Modules\EC2Rescue'
   
   Get-ChildItem -Path $modulePath -Recurse -File -Include *.ps1, *.psm1, *.psd1 | Get-AuthenticodeSignature | Select-Object Path, Status, @{ Name = 'Signer'; Expression = { $_.SignerCertificate.Subject } }
   ```

   Use the module only when every file reports a `Status` of `Valid` and a `Signer` that starts with `CN="Amazon Web Services, Inc.", OU=AWS Support`. If validation fails, download a fresh official copy, and investigate certificate trust or file modification. Keep your organization's execution policy in effect.

1. Import the module, and display its version and command help.

   ```powershell
   Import-Module EC2Rescue
   Get-Module EC2Rescue | Select-Object Name, Version
   Get-Help Invoke-EC2Rescue -Full
   ```

The install commands use the following values:
+ `$zipPath` is the full path to the downloaded EC2Rescue V2 ZIP file that you enter when prompted.
+ `$modulePath` is the path to the installed `EC2Rescue` module folder that the signature check scans.
+ The `Status` field is the Authenticode signature result that `Get-AuthenticodeSignature` returns for each file.
+ The `Signer` field is the subject of the certificate that signed the file. Together with `Status`, it tells you whether AWS signed the file.

Protect the installation folder from changes by other users. If importing reports an untrusted module or plugin file, or if an integrity check fails, check the installation folder permissions and reinstall a fresh official copy before you use the affected recovery operation.

## Invoke-EC2Rescue parameters
<a name="ec2rw-v2-parameters"></a>

The `Invoke-EC2Rescue` command accepts the following parameters. You must specify either `-Online` or `-Offline`, and `-Action`.


| Parameter | Description | 
| --- | --- | 
| -Online | Operates on the running instance. EC2Rescue V2 supports only the `Collect` action in online mode. | 
| -Offline {{device-name}} | Operates on an attached volume that you identify by its Amazon EC2 block device name, for example `xvdf`, `xvdg`, `xvdaa`, or `/dev/sdf`. This parameter doesn't accept a drive letter. EC2Rescue V2 rejects the names `xvda` and `/dev/sda` (with or without a partition number) as root volumes. | 
| -Action | The action to perform: `Collect`, `Rescue`, or `Restore`. | 
| -Items | The groups or items to process. The default is `all`. `Collect` and `Rescue` accept comma-separated groups and qualified items in one string. `Restore` accepts exactly one of `regback`, `lkgc`, or `all`. For more information, see [Select groups and items](#ec2rw-v2-select). | 
| -OutputPath | The path of the destination ZIP file. Required for `Collect`. EC2Rescue V2 creates missing parent folders. | 
| -Level | The Rescue severity threshold: `Error`, `Warning`, `Information`, or `All`. The default is `Warning`. Valid only with `-Action Rescue`. The EC2Launch password-reset and user-data tasks don't enforce this threshold. The EC2Config password-reset and user-data items are rated `Information`, so they apply only with `-Level Information` or `All`. For more information, see [Diagnose and repair connectivity](#ec2rw-v2-rescue). | 
| -CheckOnly | Previews the requested Rescue or Restore plugin changes without applying them. Valid only with `-Action Rescue` or `-Action Restore`. Offline post-processing still repairs a BCD disk-signature collision unless you also specify `-NoFixSignature`. For more information, see [Offline side effects](#ec2rw-v2-side-effects). | 
| -NoFixSignature | Skips the separate post-processing BCD disk-signature repair. Offline mode only. | 
| -NoOffline | Leaves the target disk online after an offline action. Offline mode only. | 

If you specify `Rescue` or `Restore` with `-Online`, the command stops with the following error, where {{Action}} is the action that you specified:

```
{{Action}} actions can only be performed in offline mode. Use -Offline with a device name (e.g., -Offline xvdf).
```

## Collect diagnostics
<a name="ec2rw-v2-collect"></a>

The `Collect` action gathers diagnostic files into a ZIP file. You can collect from the running instance or from an attached volume. The following examples store the ZIP file under the local application data directory of the current account (`$env:LOCALAPPDATA`). Choose an output location that only the intended recipients can access. If you run the command as SYSTEM, for example through Run Command, specify an explicit `-OutputPath` in a folder that only administrators can read, such as `C:\EC2Rescue\`.

Collect the default diagnostics from the running instance:

```powershell
Invoke-EC2Rescue -Online -Action Collect -Items all -OutputPath "$env:LOCALAPPDATA\EC2Rescue\Output\diagnostics.zip"
```

Collect only event logs and SSM Agent files:

```powershell
Invoke-EC2Rescue -Online -Action Collect -Items 'eventlog,ssm-agent' -OutputPath "$env:LOCALAPPDATA\EC2Rescue\Output\agent-diagnostics.zip"
```

Collect diagnostics from a volume attached as {{xvdf}}, and skip the post-processing BCD disk-signature repair:

```powershell
Invoke-EC2Rescue -Offline {{xvdf}} -Action Collect -Items all -OutputPath "$env:LOCALAPPDATA\EC2Rescue\Output\offline-diagnostics.zip" -NoFixSignature
```

The following collection groups are available: `eventlog`, `registry`, `system-info`, `boot-config`, `windows-update`, `sysprep`, `driver-setup`, `ec2launch`, `ec2config`, `ssm-agent`, `gpresult`, `memory-dump`, `ecs`, `egpu`, `workspaces`, `cloudendure`, and `mgn-drs`.
+ Some groups need the corresponding product or diagnostic files.
+ Running system information is unavailable for an offline target.
+ EC2Rescue V2 leaves out collectors for products that aren't installed when they report no files to collect.
+ Some items require explicit item selection. EC2Rescue V2 excludes them from `all`, from bare group selections, and from `group.all` or `group/all`:
  + `memory-dump.Memory Dump File` and `memory-dump.Mini Dump Files`
  + `registry.Security Registry Hive`. The SECURITY hive contains LSA secrets and cached domain credentials, which can be decrypted offline together with the SYSTEM hive that EC2Rescue V2 collects by default. Collect it only when you need it, and protect the ZIP file.
  + `boot-config.BCD Hive`. Select it explicitly when you troubleshoot an instance that doesn't boot.
  + `eventlog.EC2ConfigService`, the EC2Config service event log

  Other registry diagnostics are included by default.

**Important**  
Store the ZIP file in a location that only its intended recipients can access. EC2Rescue V2 redacts text in supported files, but the ZIP file might still contain credentials and other sensitive data. Registry hives, event logs, traces, and memory dumps keep their binary structure. Unsupported text and redaction failures can also result in unredacted content. Review the bundle before you share it, and use a restricted transfer location.

## Select groups and items
<a name="ec2rw-v2-select"></a>

`Collect` and `Rescue` accept comma-separated selections in one `-Items` string. The following rules apply:
+ Specify a group to select its default items, or specify `{{group}}.{{item}}` or `{{group}}/{{item}}` to select an individual item. Both separators work for both actions.
+ Names are case-insensitive, and spaces around selections, groups, and item names are ignored. Item names can contain spaces.
+ EC2Rescue V2 selects a repeated item one time, and keeps items that have the same name in different groups.
+ `group.all` and `group/all` expand a group in the same way as a bare group name.
+ An explicit item that you combine with `all` or with its group stays selected, including opt-in items.
+ `Rescue` also accepts bare item IDs or names. If an ID or name occurs in several groups, every matching item is selected. Use qualified names to target one group.
+ An unknown group stops the action with an error. For an unknown item in a known group, EC2Rescue V2 produces a warning and skips the item. Review warnings and result rows.

Collect EC2Launch and SSM Agent log files:

```powershell
Invoke-EC2Rescue -Online -Action Collect -Items 'ec2launch.Log Files,ssm-agent/Log Files' -OutputPath "$env:LOCALAPPDATA\EC2Rescue\Output\agent-logs.zip"
```

Explicitly collect a full memory dump:

```powershell
Invoke-EC2Rescue -Online -Action Collect -Items 'memory-dump.Memory Dump File' -OutputPath "$env:LOCALAPPDATA\EC2Rescue\Output\memory-dump.zip"
```

Preview both password-reset tasks on a volume attached as {{xvdf}}:

```powershell
Invoke-EC2Rescue -Offline {{xvdf}} -Action Rescue -Items 'ec2config.Ec2SetPassword,ec2launch.Reset Administrator Password' -CheckOnly -NoFixSignature
```

EC2Rescue V2 rates a disabled EC2Config password-reset or user-data setting as `Information`, and applies a fix only at or above the `-Level` threshold, which defaults to `Warning`. To apply the `ec2config` password-reset and user-data items, also specify `-Level Information`:

```powershell
Invoke-EC2Rescue -Offline {{xvdf}} -Action Rescue -Items 'ec2config.Ec2SetPassword,ec2launch.Reset Administrator Password' -Level Information
```

## Prepare for offline recovery
<a name="ec2rw-v2-offline"></a>

The `Rescue` and `Restore` actions, and offline `Collect`, work on the root volume of the affected instance after you attach it to a separate Windows rescue instance.

**To prepare and run an offline action**

1. Stop the affected instance, and take an Amazon EBS snapshot of the target volume before you make changes. For more information, see [Create Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html) in the *Amazon EBS User Guide*.

1. Detach the target volume and attach it to a Windows rescue instance in the same Availability Zone. For best results, use a rescue instance that runs the same Windows Server version as the target volume when possible, but that wasn't launched from the same AMI. For more information, see [Detach an Amazon EBS volume](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-detaching-volume.html) and [Attach an Amazon EBS volume to an instance](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-attaching-volume.html) in the *Amazon EBS User Guide*.

1. Confirm the volume ID and find the Amazon EC2 block device name of the attached target volume. Use one of the following methods:
   + In the Amazon EC2 console, select the rescue instance, and choose the **Storage** tab. Under **Block devices**, find the target volume ID and its **Device name**.
   + Use the [describe-instances](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html) command for the rescue instance, or the [describe-volumes](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-volumes.html) command for the target volume. For example:

     ```bash
     aws ec2 describe-volumes --volume-ids {{vol-0123456789abcdef0}} --query "Volumes[].Attachments[].Device"
     ```

   The examples in this topic use `xvdf`. Replace it with the device name that the block device mapping shows for your target volume. On Nitro-based instances, Windows sees Amazon EBS volumes as NVMe disks, but you still specify the Amazon EC2 device name, not the Windows disk number.

   If the rescue instance uses NVMe, EC2Rescue V2 maps the device name to the Windows disk with `ebsnvme-id.exe`, which is part of the AWS NVMe drivers. This tool must be installed on the rescue instance at `%ProgramFiles%\Amazon\Tools\ebsnvme-id.exe` or `%ProgramData%\Amazon\Tools\ebsnvme-id.exe`. EC2Rescue V2 runs the tool only when it has a valid AWS signature. Otherwise, the command stops and reports the signature status and signer. In that case, reinstall the AWS NVMe drivers. For more information, see [NVMe drivers](aws-nvme-drivers.md) and [Map NVMe disks on Amazon EC2 Windows instance to volumes](windows-list-disks-nvme.md). Enter the device name exactly as the block device mapping shows it.

1. On the rescue instance, open Windows PowerShell as administrator, and run `Invoke-EC2Rescue` with `-Offline`. Replace `xvdf` in the examples with the device name of the target volume. The `-Offline` value doesn't accept a drive letter, and it must not identify the running root volume of the rescue instance. If EC2Rescue V2 reports `Device '{{xvdf}}' not found in ebsnvme-id output` (on NVMe instances), `No PVDISK device found`, or `Disk not found`, no attached volume matches the device name. Check the device name in the **Storage** tab.

1. Review the results and warnings. For more information, see [Review results](#ec2rw-v2-results).

1. Detach the target volume, reattach it to its original instance with the original device mapping, and start the instance.

## Diagnose and repair connectivity
<a name="ec2rw-v2-rescue"></a>

The `Rescue` action detects and repairs connectivity and startup settings on an attached volume. It is available only in offline mode.

Preview RDP and network repairs, without applying those plugin fixes or the post-processing BCD repair:

```powershell
Invoke-EC2Rescue -Offline {{xvdf}} -Action Rescue -Items 'rdp,network' -CheckOnly -NoFixSignature
```

After you review the findings, apply the selected repairs:

```powershell
Invoke-EC2Rescue -Offline {{xvdf}} -Action Rescue -Items 'rdp,network'
```

The following rescue groups are available:


| Group | Recovery purpose | 
| --- | --- | 
| rdp | Repair RDP connection, service, and port settings. | 
| network | Repair DHCP settings on supported network interfaces. | 
| firewall | Disable enabled Windows Firewall profiles to recover access. | 
| system-time | Repair Windows time configuration. | 
| ec2config | Repair applicable EC2Config settings on volumes from Windows Server versions that use EC2Config, such as Windows Server 2012 R2. | 
| ec2launch | Schedule EC2Launch tasks that reset the local Administrator password and run user data at the next boot. | 
| disk-signature | Repair a detected BCD disk-signature mismatch. | 

The default `-Items all` includes the `firewall` group. To repair connectivity without changing firewall profiles, select specific groups, such as `-Items 'rdp,network'`. To run only firewall recovery:

```powershell
Invoke-EC2Rescue -Offline {{xvdf}} -Action Rescue -Items firewall
```

**Important**  
The `firewall` group disables the enabled Domain, Private, and Public profiles. Record the original settings when possible. After you regain access, correct the blocking policy and restore firewall protection for your environment.
Applied RDP and network repairs change custom configuration. Review those settings after recovery.
`-Items all` is the default and selects all rescue items, including the `firewall` group and the EC2Launch password-reset and user-data tasks. At the next boot, Windows sets a new random Administrator password, which you retrieve with your key pair, and runs the instance's user data again. Don't use `-Items all` if either is unwanted. Select specific groups when you only need a connectivity repair. The EC2Launch password-reset and user-data tasks don't enforce the `-Level` threshold, so don't rely on `-Level` to exclude them from an `all` request.

## Restore registry state
<a name="ec2rw-v2-restore"></a>

The `Restore` action restores existing Windows registry state on an attached volume. It isn't a general undo operation for earlier EC2Rescue firewall, RDP, or network changes. `Restore` accepts one selection per call: `regback`, `lkgc`, or `all`.

**Restore from the RegBack directory**  
The Windows `RegBack` directory must contain non-empty backups of DEFAULT, SAM, SYSTEM, SOFTWARE, and SECURITY. Restore can't create a missing backup. When it applies a restore, EC2Rescue V2 renames the current hive files with an `.old` suffix.

Preview a restore from the `RegBack` directory:

```powershell
Invoke-EC2Rescue -Offline {{xvdf}} -Action Restore -Items regback -CheckOnly -NoFixSignature
```

Apply the restore only after you review the backup and take an Amazon EBS snapshot:

```powershell
Invoke-EC2Rescue -Offline {{xvdf}} -Action Restore -Items regback
```

**Restore the Last Known Good Configuration**  
Last Known Good Configuration (LKGC) requires an explicit `-Items lkgc` request. It is excluded from the default `all` selection for `Restore`.

**Warning**  
Restoring a stale configuration that lacks boot-critical drivers risks startup failure. Review a preview and keep a snapshot before you apply it.

Preview an LKGC restore:

```powershell
Invoke-EC2Rescue -Offline {{xvdf}} -Action Restore -Items lkgc -CheckOnly -NoFixSignature
```

## Offline side effects
<a name="ec2rw-v2-side-effects"></a>

Offline actions bring the disk online, clear its read-only attribute, assign a drive letter to each partition of 100 MB or more that doesn't have one, and mount and unmount registry hives. By default, post-processing attempts a BCD disk-signature repair, removes the drive letters, and takes the disk offline. `-CheckOnly` doesn't suppress these disk lifecycle operations.

To suppress both the requested plugin fixes and the post-processing BCD repair, use `-CheckOnly -NoFixSignature`.

**Important**  
`-CheckOnly -NoFixSignature` isn't a forensic read-only mode. EC2Rescue V2 still brings the disk online, clears its read-only attribute, assigns drive letters, mounts and unmounts registry hives, and, unless you specify `-NoOffline`, removes the drive letters and takes the disk offline. If the target disk has the same disk signature as a disk on the rescue instance, Windows assigns it a new signature when it comes online.

`-NoFixSignature` doesn't stop the `disk-signature` Rescue item. That item runs when you select `disk-signature` or use `-Items all`, which is the default. To preview it without changes, use `-CheckOnly`.

## Review results
<a name="ec2rw-v2-results"></a>

`Invoke-EC2Rescue` returns one result row for each processed item. Each row has `Name`, `Status`, and `Message` fields. The `Fixed`, `Restored`, and `OutputPath` fields appear when they are relevant to the action.
+ Collect rows show `Success` or `Failed`. The final row, named `OutputFile`, shows the ZIP file path in its `OutputPath` field. EC2Rescue V2 leaves out collectors for products that aren't installed.
+ Rescue rows show `Fixed`, `Failed`, or the item's own status. EC2Rescue V2 leaves out items that don't apply to the volume. In a `-CheckOnly` preview, an item that would apply a fix can report `Error` or `Warning`. Read `Message` to see what the item would change.
+ Restore rows show `Restored`, `NoChanges`, or `Failed`. A `-CheckOnly` preview, or a missing or incomplete backup, shows `NoChanges`, so read the `Message` field.
+ Review every row for failures before you boot the repaired instance, even if other items report success. Also read the warnings from disk cleanup and post-processing.
+ If post-processing reports a disk-signature repair failure, an offline command stops with an error. Unless you specified `-NoOffline`, the command first attempts to take the disk offline. The command returns no result rows, but it keeps files that it already wrote, such as a Collect ZIP file. Resolve the reported signature error before you boot the repaired instance.
+ A failure to take the disk offline produces a warning. Confirm the state of the target disk before you detach its volume.

## Get help
<a name="ec2rw-v2-help"></a>

To display the command syntax and parameters, run any of the following commands:

```powershell
Invoke-EC2Rescue -?
Get-Help Invoke-EC2Rescue -Full
Get-Help Invoke-EC2Rescue -Examples
```

If you used EC2Rescue V1, note that EC2Rescue V2 has no `/help` switch. Use the PowerShell help commands instead.

If you need help, contact Support through your normal support channel. Provide the module version, Windows version, selected action and items, and relevant result messages. Review and protect diagnostic bundles before you send them.