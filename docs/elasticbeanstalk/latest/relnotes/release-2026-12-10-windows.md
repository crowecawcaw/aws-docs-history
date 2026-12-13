

# Release: Elastic Beanstalk Windows Server platform update on December 10, 2026

This release provides new Windows Server platform versions for AWS Elastic Beanstalk. The release applies Windows security updates, including updates to address CVE-2026-142748 for .NET Framework and CVE-2026-145705 for Windows HTTP.sys. It also updates framework and AWS components.

**Release date:** December 10, 2026

To update your environments to the new platform versions, see [Updating your Elastic Beanstalk environment's platform version](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.platform.upgrade.html) in the *AWS Elastic Beanstalk Developer Guide*. If you've turned on [managed platform updates](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/environment-platform-update-managed.html), Elastic Beanstalk applies the new platform versions to your environments during their weekly maintenance window.

## Changes
<a name="release-2026-12-10-windows.changes"></a>

The following table lists the changes included in this release.

**Note**  
Be aware that at the time these release notes are published, the new platform versions might not yet be available in all the AWS Regions that Elastic Beanstalk supports. It might take a few hours for the release to complete.


<table>
<thead>
  <tr><th><b>Category</b></th><th><b>Description</b></th></tr>
</thead>
<tbody>
  <tr><td><b>Windows security updates</b></td><td>Applied the security updates from Microsoft's December 2026 Patch Tuesday release for Windows.<br />The security updates address <a href="https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748">CVE-2026-142748</a> in .NET Framework and <a href="https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705">CVE-2026-145705</a> in Windows HTTP.sys.<br />For more details and a list of security updates, see the Microsoft <a href="https://portal.msrc.microsoft.com/en-us/security-guidance">Security Update Guide</a>.</td></tr>
  <tr><td><b>Framework updates</b></td><td> 
<table>
<thead>
  <tr><th><b>Framework</b></th><th><b>Details</b></th></tr>
</thead>
<tbody>
  <tr><td><b>.NET Core</b></td><td>Updated .NET 10 to version <a href="https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.16/10.0.16.md">10.0.16</a>.</td></tr>
</tbody>
</table>
 </td></tr>
  <tr><td><b>AWS component updates</b></td><td> 
<table>
<thead>
  <tr><th><b>Component</b></th><th><b>Details</b></th></tr>
</thead>
<tbody>
  <tr><td><b>AMI</b></td><td>Updated the base AMI to version 2026.12.09.</td></tr>
  <tr><td><b>EC2Launch</b></td><td>Updated EC2Launch to version <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2launchv2-versions.html">2.5.3</a>.</td></tr>
  <tr><td><b>SSM Agent</b></td><td>Updated the SSM Agent to version <a href="https://github.com/aws/amazon-ssm-agent/releases/tag/3.3.5828.0">3.3.5828.0</a>.</td></tr>
  <tr><td><b>CloudWatch Agent</b></td><td>Updated the CloudWatch Agent to version <a href="https://github.com/aws/amazon-cloudwatch-agent/releases/tag/v1.300075.0">1.300075.0b2061</a>.</td></tr>
</tbody>
</table>
 </td></tr>
  <tr><td><b>Additional changes with this release</b></td><td>Elastic Beanstalk now logs a warning when the source bundle that you deploy has a single top-level folder and no files at its root. This usually means that the project folder was zipped instead of its contents, which can cause the deployment to fail. To fix it, zip the folder's contents instead.</td></tr>
</tbody>
</table>


## New platform versions
<a name="release-2026-12-10-windows.platforms"></a>

**Topics**
+ [.NET on Windows Server](#release-2026-12-10-windows.platforms.net)

### .NET on Windows Server
<a name="release-2026-12-10-windows.platforms.net"></a>

#### Configuration basics
<a name="platforms-supported.net.basics"></a>



|  Platform Version  |  Solution Stack Name  |  Framework  |  Proxy Server  | 
| --- | --- | --- | --- | 
|  ** Windows Server 2025 with IIS 10.0 version 2.23.11**  |  * 64bit Windows Server 2025 v2.23.11 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server Core 2025 with IIS 10.0 version 2.23.11**  |  * 64bit Windows Server Core 2025 v2.23.11 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server 2022 with IIS 10.0 version 2.23.11**  |  * 64bit Windows Server 2022 v2.23.11 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server Core 2022 with IIS 10.0 version 2.23.11**  |  * 64bit Windows Server Core 2022 v2.23.11 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server 2019 with IIS 10.0 version 2.23.11**  |  * 64bit Windows Server 2019 v2.23.11 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server Core 2019 with IIS 10.0 version 2.23.11**  |  * 64bit Windows Server Core 2019 v2.23.11 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8, supports 4.x, 2.0 | IIS 10.0 | 

#### More details
<a name="platforms-supported.net.details"></a>



|  Platform Version  |  AMI version  |  AWS SDK for .NET  |  EC2Launch  |  SSM Agent  |  Web Deploy  |  AWS X-Ray  | 
| --- | --- | --- | --- | --- | --- | --- | 
|  ** Windows Server 2025 with IIS 10.0 version 2.23.11**  | 2026.12.09 |  | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server Core 2025 with IIS 10.0 version 2.23.11**  | 2026.12.09 |  | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server 2022 with IIS 10.0 version 2.23.11**  | 2026.12.09 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server Core 2022 with IIS 10.0 version 2.23.11**  | 2026.12.09 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server 2019 with IIS 10.0 version 2.23.11**  | 2026.12.09 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server Core 2019 with IIS 10.0 version 2.23.11**  | 2026.12.09 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 