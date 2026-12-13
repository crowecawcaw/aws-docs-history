

# Release: Elastic Beanstalk Windows Server platform update on December 11, 2026

This release provides new Windows Server platform versions for AWS Elastic Beanstalk. The release applies Windows security updates, including the update to address CVE-2026-105519 for Internet Information Services (IIS). It also updates AWS components.

**Release date:** December 11, 2026

To update your environments to the new platform versions, see [Updating your Elastic Beanstalk environment's platform version](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.platform.upgrade.html) in the *AWS Elastic Beanstalk Developer Guide*. If you've turned on [managed platform updates](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/environment-platform-update-managed.html), Elastic Beanstalk applies the new platform versions to your environments during their weekly maintenance window.

## Changes
<a name="release-2026-12-11-windows.changes"></a>

The following table lists the changes included in this release.

**Note**  
Be aware that at the time these release notes are published, the new platform versions might not yet be available in all the AWS Regions that Elastic Beanstalk supports. It might take a few hours for the release to complete.


<table>
<thead>
  <tr><th><b>Category</b></th><th><b>Description</b></th></tr>
</thead>
<tbody>
  <tr><td><b>Windows security updates</b></td><td>Applied the December 2026 out-of-band Windows security updates that Microsoft released after the December <i>Patch Tuesday</i> release.<br />The security updates address <a href="https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519">CVE-2026-105519</a> in Internet Information Services (IIS).<br />For more details and a list of security updates, see the Microsoft <a href="https://portal.msrc.microsoft.com/en-us/security-guidance">Security Update Guide</a>.</td></tr>
  <tr><td><b>AWS component updates</b></td><td> 
<table>
<thead>
  <tr><th><b>Component</b></th><th><b>Details</b></th></tr>
</thead>
<tbody>
  <tr><td><b>AMI</b></td><td>Updated the base AMI to version 2026.12.10.</td></tr>
</tbody>
</table>
 </td></tr>
</tbody>
</table>


## New platform versions
<a name="release-2026-12-11-windows.platforms"></a>

**Topics**
+ [.NET on Windows Server](#release-2026-12-11-windows.platforms.net)

### .NET on Windows Server
<a name="release-2026-12-11-windows.platforms.net"></a>

#### Configuration basics
<a name="platforms-supported.net.basics"></a>



|  Platform Version  |  Solution Stack Name  |  Framework  |  Proxy Server  | 
| --- | --- | --- | --- | 
|  ** Windows Server 2025 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server 2025 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server Core 2025 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server Core 2025 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server 2022 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server 2022 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server Core 2022 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server Core 2022 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server 2019 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server 2019 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server Core 2019 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server Core 2019 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8, supports 4.x, 2.0 | IIS 10.0 | 

#### More details
<a name="platforms-supported.net.details"></a>



|  Platform Version  |  AMI version  |  AWS SDK for .NET  |  EC2Launch  |  SSM Agent  |  Web Deploy  |  AWS X-Ray  | 
| --- | --- | --- | --- | --- | --- | --- | 
|  ** Windows Server 2025 with IIS 10.0 version 2.23.12**  | 2026.12.10 |  | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server Core 2025 with IIS 10.0 version 2.23.12**  | 2026.12.10 |  | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server 2022 with IIS 10.0 version 2.23.12**  | 2026.12.10 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server Core 2022 with IIS 10.0 version 2.23.12**  | 2026.12.10 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server 2019 with IIS 10.0 version 2.23.12**  | 2026.12.10 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server Core 2019 with IIS 10.0 version 2.23.12**  | 2026.12.10 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 