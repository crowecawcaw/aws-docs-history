

# Checking the EC2Launch version

Windows Server 2016 and 2019 AMIs from AWS use EC2Launch v1, unless the AMI name starts with `EC2LaunchV2-Windows_Server-`. Windows Server 2022 and later AMIs use EC2Launch v2.

To check which EC2Launch version one instance uses, run the following PowerShell command on the instance:

```powershell
if (Test-Path 'C:\Program Files\Amazon\EC2Launch\EC2Launch.exe') { 'v2' }
elseif (Test-Path 'C:\ProgramData\Amazon\EC2-Windows\Launch\Module\Ec2Launch.psd1') { 'v1' }
```

The command looks for the installation files of each version:
+ If `EC2Launch.exe` exists, the command prints `v2`.
+ If `Ec2Launch.psd1` exists instead, the command prints `v1`.

If the command prints nothing, the instance uses neither EC2Launch version, for example because it uses EC2Config. This topic does not apply to that instance.

To check many instances, run the same command with AWS Systems Manager Run Command.