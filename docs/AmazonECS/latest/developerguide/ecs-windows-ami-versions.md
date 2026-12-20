

# Amazon ECS-optimized Windows AMI versions

View the current and previous versions of the Amazon ECS-optimized AMIs and their corresponding versions of the Amazon ECS container agent, Docker, and the `ecs-init` package.

The Amazon ECS-optimized AMI metadata, including the AMI ID, for each variant can be retrieved programmatically. For more information, see [Retrieving Amazon ECS-optimized Windows AMI metadata](retrieve-ecs-optimized_windows_AMI.md). 

The following tabs display a list of Windows Amazon ECS-optimized AMIs versions. For details on referencing the Systems Manager Parameter Store parameter in an CloudFormation template, see [Using the latest recommended Amazon ECS-optimized AMI in an CloudFormation template](retrieve-ecs-optimized_AMI.md#ecs-optimized-ami-parameter-examples-5).

**Important**  
To ensure that customers have the latest security updates by default, Amazon ECS maintains at least the last three Windows Amazon ECS-optimized AMIs. After releasing new Windows Amazon ECS-optimized AMIs, Amazon ECS makes the Windows Amazon ECS-optimized AMIs that are older private. If there is a private AMI that you need access to, let us know by filing a ticket with Cloud Support.  
On January 12, 2027, the Amazon ECS-optimized Windows Server 2016 Full AMI reaches its end of support date, in line with the end of Microsoft extended support for Windows Server 2016. After this date, Windows Server 2016 no longer receives security updates from Microsoft, and no new versions of this AMI will be released. Windows Server 2016 also does not support the latest Docker version, so these AMIs do not receive security or bug patches to the Docker runtime.  
We recommend that you move your container instances to one of the following Amazon ECS-optimized AMIs:  
Windows Server 2025 Full or Windows Server 2025 Core
Windows Server 2022 Full or Windows Server 2022 Core
Windows Server 2019 Full or Windows Server 2019 Core
Because the container base image OS version must match the host OS version, rebuild container images that use Windows Server 2016 (`ltsc2016`) base images on a base image that matches your new host. For more information, see [Windows container version compatibility](https://learn.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/version-compatibility) on the Microsoft documentation website.

**Note**  
gMSA plugin logging has been migrated from file-based logging `(C:\ProgramData\Amazon\gmsa)` to Windows Event logging with the August 2025 AMI release. The public log collector script will collect all gMSA logs. For more information, see [Collecting container logs with Amazon ECS logs collector](ecs-logs-collector.md).

------
#### [ Windows Server 2025 Full AMI versions ]

The following table lists the current and previous versions of the Amazon ECS-optimized Windows Server 2025 Full AMI and their corresponding versions of the Amazon ECS container agent and Docker.


|  Amazon ECS-optimized Windows Server 2025 Full AMI  |  Amazon ECS container agent version  |  Docker version  |  Visibility  | 
| --- | --- | --- | --- | 
| **Windows\_Server-2025-English-Full-ECS\_Optimized-2026.12.11** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2025-English-Full-ECS\_Optimized-2026.11.14** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2025-English-Full-ECS\_Optimized-2026.10.16** | `1.108.0` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2025-English-Full-ECS\_Optimized-2026.09.12** | `1.106.2` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2025-English-Full-ECS\_Optimized-2026.08.15** | `1.106.1` | `25.0.16 (Docker CE)` | Public | 

Use the following AWS CLI command to retrieve the current Amazon ECS-optimized Windows Server 2025 Full AMI.

```
aws ssm get-parameters --names /aws/service/ami-windows-latest/Windows_Server-2025-English-Full-ECS_Optimized
```

------
#### [ Windows Server 2025 Core AMI versions ]

The following table lists the current and previous versions of the Amazon ECS-optimized Windows Server 2025 Core AMI and their corresponding versions of the Amazon ECS container agent and Docker.


|  Amazon ECS-optimized Windows Server 2025 Core AMI  |  Amazon ECS container agent version  |  Docker version  |  Visibility  | 
| --- | --- | --- | --- | 
| **Windows\_Server-2025-English-Core-ECS\_Optimized-2026.12.11** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2025-English-Core-ECS\_Optimized-2026.11.14** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2025-English-Core-ECS\_Optimized-2026.10.16** | `1.108.0` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2025-English-Core-ECS\_Optimized-2026.09.12** | `1.106.2` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2025-English-Core-ECS\_Optimized-2026.08.15** | `1.106.1` | `25.0.16 (Docker CE)` | Public | 

Use the following AWS CLI command to retrieve the current Amazon ECS-optimized Windows Server 2025 Core AMI.

```
aws ssm get-parameters --names /aws/service/ami-windows-latest/Windows_Server-2025-English-Core-ECS_Optimized
```

------
#### [ Windows Server 2022 Full AMI versions ]

The following table lists the current and previous versions of the Amazon ECS-optimized Windows Server 2022 Full AMI and their corresponding versions of the Amazon ECS container agent and Docker.


|  Amazon ECS-optimized Windows Server 2022 Full AMI  |  Amazon ECS container agent version  |  Docker version  |  Visibility  | 
| --- | --- | --- | --- | 
| **Windows\_Server-2022-English-Full-ECS\_Optimized-2026.12.11** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2022-English-Full-ECS\_Optimized-2026.11.14** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2022-English-Full-ECS\_Optimized-2026.10.16** | `1.108.0` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2022-English-Full-ECS\_Optimized-2026.09.12** | `1.106.2` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2022-English-Full-ECS\_Optimized-2026.08.15** | `1.106.1` | `25.0.16 (Docker CE)` | Public | 

Use the following AWS CLI command to retrieve the current Amazon ECS-optimized Windows Server 2022 Full AMI.

```
aws ssm get-parameters --names /aws/service/ami-windows-latest/Windows_Server-2022-English-Full-ECS_Optimized
```

------
#### [ Windows Server 2022 Core AMI versions ]

The following table lists the current and previous versions of the Amazon ECS-optimized Windows Server 2022 Core AMI and their corresponding versions of the Amazon ECS container agent and Docker.


|  Amazon ECS-optimized Windows Server 2022 Core AMI  |  Amazon ECS container agent version  |  Docker version  |  Visibility  | 
| --- | --- | --- | --- | 
| **Windows\_Server-2022-English-Core-ECS\_Optimized-2026.12.11** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2022-English-Core-ECS\_Optimized-2026.11.14** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2022-English-Core-ECS\_Optimized-2026.10.16** | `1.108.0` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2022-English-Core-ECS\_Optimized-2026.09.12** | `1.106.2` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2022-English-Core-ECS\_Optimized-2026.08.15** | `1.106.1` | `25.0.16 (Docker CE)` | Public | 

Use the following AWS CLI command to retrieve the current Amazon ECS-optimized Windows Server 2022 Full AMI.

```
aws ssm get-parameters --names /aws/service/ami-windows-latest/Windows_Server-2022-English-Core-ECS_Optimized
```

------
#### [ Windows Server 2019 Full AMI versions ]

The following table lists the current and previous versions of the Amazon ECS-optimized Windows Server 2019 Full AMI and their corresponding versions of the Amazon ECS container agent and Docker.


|  Amazon ECS-optimized Windows Server 2019 Full AMI  |  Amazon ECS container agent version  |  Docker version  |  Visibility  | 
| --- | --- | --- | --- | 
| **Windows\_Server-2019-English-Full-ECS\_Optimized-2026.12.11** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2019-English-Full-ECS\_Optimized-2026.11.14** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2019-English-Full-ECS\_Optimized-2026.10.16** | `1.108.0` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2019-English-Full-ECS\_Optimized-2026.09.12** | `1.106.2` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2019-English-Full-ECS\_Optimized-2026.08.15** | `1.106.1` | `25.0.16 (Docker CE)` | Public | 

Use the following AWS CLI command to retrieve the current Amazon ECS-optimized Windows Server 2019 Full AMI.

```
aws ssm get-parameters --names /aws/service/ami-windows-latest/Windows_Server-2019-English-Full-ECS_Optimized
```

------
#### [ Windows Server 2019 Core AMI versions ]

The following table lists the current and previous versions of the Amazon ECS-optimized Windows Server 2019 Core AMI and their corresponding versions of the Amazon ECS container agent and Docker.


|  Amazon ECS-optimized Windows Server 2019 Core AMI  |  Amazon ECS container agent version  |  Docker version  |  Visibility  | 
| --- | --- | --- | --- | 
| **Windows\_Server-2019-English-Core-ECS\_Optimized-2026.12.11** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2019-English-Core-ECS\_Optimized-2026.11.14** | `1.108.3` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2019-English-Core-ECS\_Optimized-2026.10.16** | `1.108.0` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2019-English-Core-ECS\_Optimized-2026.09.12** | `1.106.2` | `25.0.16 (Docker CE)` | Public | 
| **Windows\_Server-2019-English-Core-ECS\_Optimized-2026.08.15** | `1.106.1` | `25.0.16 (Docker CE)` | Public | 

Use the following AWS CLI command to retrieve the current Amazon ECS-optimized Windows Server 2019 Full AMI.

```
aws ssm get-parameters --names /aws/service/ami-windows-latest/Windows_Server-2019-English-Core-ECS_Optimized
```

------
#### [ Windows Server 2016 Full AMI versions ]

**Important**  
On January 12, 2027, the Amazon ECS-optimized Windows Server 2016 Full AMI reaches its end of support date, in line with the end of Microsoft extended support for Windows Server 2016. After this date, Windows Server 2016 no longer receives security updates from Microsoft, and no new versions of this AMI will be released. Windows Server 2016 also does not support the latest Docker version, so these AMIs do not receive security or bug patches to the Docker runtime.  
We recommend that you move your container instances to one of the following Amazon ECS-optimized AMIs:  
Windows Server 2025 Full or Windows Server 2025 Core
Windows Server 2022 Full or Windows Server 2022 Core
Windows Server 2019 Full or Windows Server 2019 Core
Because the container base image OS version must match the host OS version, rebuild container images that use Windows Server 2016 (`ltsc2016`) base images on a base image that matches your new host. For more information, see [Windows container version compatibility](https://learn.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/version-compatibility) on the Microsoft documentation website.

The following table lists the current and previous versions of the Amazon ECS-optimized Windows Server 2016 Full AMI and their corresponding versions of the Amazon ECS container agent and Docker.


|  Amazon ECS-optimized Windows Server 2016 Full AMI  |  Amazon ECS container agent version  |  Docker version  |  Visibility  | 
| --- | --- | --- | --- | 
| **Windows\_Server-2016-English-Full-ECS\_Optimized-2026.12.11** | `1.108.3` | `20.10.23 (Docker CE)` | Public | 
| **Windows\_Server-2016-English-Full-ECS\_Optimized-2026.11.14** | `1.108.3` | `20.10.23 (Docker CE)` | Public | 
| **Windows\_Server-2016-English-Full-ECS\_Optimized-2026.10.16** | `1.108.0` | `20.10.23 (Docker CE)` | Public | 
| **Windows\_Server-2016-English-Full-ECS\_Optimized-2026.09.12** | `1.106.2` | `20.10.23 (Docker CE)` | Public | 
| **Windows\_Server-2016-English-Full-ECS\_Optimized-2026.08.15** | `1.106.1` | `20.10.23 (Docker CE)` | Public | 

Use the following AWS CLI Amazon ECS-optimized Windows Server 2016 Full AMI.

```
aws ssm get-parameters --names /aws/service/ami-windows-latest/Windows_Server-2016-English-Full-ECS_Optimized
```

------