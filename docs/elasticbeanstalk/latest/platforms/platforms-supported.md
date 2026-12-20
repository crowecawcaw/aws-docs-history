

# Elastic Beanstalk supported platforms

AWS Elastic Beanstalk provides managed platforms that support running web applications developed for specific programming languages, frameworks, and web containers. Elastic Beanstalk offers one or more platform versions for each platform. When you create an environment and choose a platform, Elastic Beanstalk provisions the resources that your application needs, including one or more Amazon Elastic Compute Cloud (Amazon EC2) instances. The software stack running on the Amazon EC2 instances depends on the platform version you chose.

For more information about platforms, see [AWS Elastic Beanstalk Platforms](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts-all-platforms.html) in the *AWS Elastic Beanstalk Developer Guide*. Detailed release notes are available for recent releases at [AWS Elastic Beanstalk Release Notes](https://docs.aws.amazon.com/elasticbeanstalk/latest/relnotes/). 

The following sections provide information about all current platform versions. For lists of historical platform versions and the date ranges they were current, see [Platform history](platform-history.md).

Elastic Beanstalk has scheduled some platform versions for retirement, because some of their components are reaching their End of Life (EOL). These platform versions remain available until the published retirement date of their retiring components. For a list of component retirement dates, see [AWS Elastic Beanstalk platform schedules](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/platforms-schedule.html) in the *AWS Elastic Beanstalk Developer Guide*. For a list of platform versions scheduled for retirement, see [Elastic Beanstalk platform versions scheduled for retirement](platforms-retiring.md).

**Topics**
+ [Docker](#platforms-supported.docker)
+ [Go](#platforms-supported.go)
+ [Java SE](#platforms-supported.javase)
+ [Tomcat](#platforms-supported.java)
+ [.NET Core on Linux](#platforms-supported.dotnetlinux)
+ [.NET on Windows Server](#platforms-supported.net)
+ [Node.js](#platforms-supported.nodejs)
+ [PHP](#platforms-supported.PHP)
+ [Python](#platforms-supported.python)
+ [Ruby](#platforms-supported.ruby)
+ [Elastic Beanstalk platform versions scheduled for retirement](platforms-retiring.md)
+ [Elastic Beanstalk platform versions in public beta](platforms-beta.md)

## Docker
<a name="platforms-supported.docker"></a>

Docker is a container platform that allows you to define your own software stack and store it in an image that can be downloaded from a remote repository. The Docker platform includes an nginx proxy server.

See [Deploying Elastic Beanstalk Applications from Docker Containers](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_docker.html) in the *AWS Elastic Beanstalk Developer Guide* for more information about the Docker platform.



|  Platform Version and *Solution Stack Name*   |  AMI  |  ECS Agent  |  Docker  |  Docker Compose  |  Proxy Server  | 
| --- | --- | --- | --- | --- | --- | 
|  ** Docker AL2023 version 4.15.2** <br /> * 64bit Amazon Linux 2023 v4.15.2 running Docker *  | 2023.12.20261217 |  | 25.0.18 | 5.8.1 | nginx 1.30.8 | 
|  ** ECS AL2023 version 4.8.8** <br /> * 64bit Amazon Linux 2023 v4.8.8 running ECS *  | 2023.12.20261217 | 1.108.3 | 25.0.18 |  |  | 

 For information about previous platform versions, see [Docker platform history](platform-history-docker.md).

## Go
<a name="platforms-supported.go"></a>

Elastic Beanstalk supports the following Go platform versions.



|  Platform Version and *Solution Stack Name*   |  AMI  |  Language  |  AWS X-Ray  |  Proxy Server  | 
| --- | --- | --- | --- | --- | 
|  ** Go 1 AL2023 version 4.11.8** <br /> * 64bit Amazon Linux 2023 v4.11.8 running Go 1 *  | 2023.12.20261217 | Go 1.26.12 | 3.7.2 | nginx 1.30.8 | 

 For information about previous platform versions, see [Go platform history](platform-history-go.md).

## Java SE
<a name="platforms-supported.javase"></a>

Elastic Beanstalk supports the following Java SE platform versions.



|  Platform Version and *Solution Stack Name*   |  AMI  |  Language  |  Tools  |  AWS X-Ray  |  Proxy Server  | 
| --- | --- | --- | --- | --- | --- | 
|  ** Corretto 25 AL2023 version 4.14.8** <br /> * 64bit Amazon Linux 2023 v4.14.8 running Corretto 25 *  | 2023.12.20261217 | Corretto 25.0.5.1.2 | Ant 1.10.18, Gradle 9.9.4, Maven 3.10.3 | 3.7.2 | nginx 1.30.8 | 
|  ** Corretto 21 AL2023 version 4.14.8** <br /> * 64bit Amazon Linux 2023 v4.14.8 running Corretto 21 *  | 2023.12.20261217 | Corretto 21.0.13.1.2 | Ant 1.10.18, Gradle 9.9.4, Maven 3.10.3 | 3.7.2 | nginx 1.30.8 | 
|  ** Corretto 17 AL2023 version 4.14.8** <br /> * 64bit Amazon Linux 2023 v4.14.8 running Corretto 17 *  | 2023.12.20261217 | Corretto 17.0.21.1.2 | Ant 1.10.18, Gradle 9.9.4, Maven 3.10.3 | 3.7.2 | nginx 1.30.8 | 
|  ** Corretto 11 AL2023 version 4.14.8** <br /> * 64bit Amazon Linux 2023 v4.14.8 running Corretto 11 *  | 2023.12.20261217 | Corretto 11.0.33.1.1 | Ant 1.10.18, Gradle 8.14.9, Maven 3.10.3 | 3.7.2 | nginx 1.30.8 | 
|  ** Corretto 8 AL2023 version 4.14.8** <br /> * 64bit Amazon Linux 2023 v4.14.8 running Corretto 8 *  | 2023.12.20261217 | Corretto 8.514.01.1 | Ant 1.10.18, Gradle 8.14.9, Maven 3.10.3 | 3.7.2 | nginx 1.30.8 | 

 For information about previous platform versions, see [Java SE platform history](platform-history-javase.md).

## Tomcat
<a name="platforms-supported.java"></a>

Elastic Beanstalk supports the following Tomcat platform versions.



|  Platform Version and *Solution Stack Name*   |  AMI  |  Language  |  AWS X-Ray  |  Application Server  |  Proxy Server  | 
| --- | --- | --- | --- | --- | --- | 
|  ** Corretto 25 with Tomcat 11 AL2023 version 5.15.8** <br /> * 64bit Amazon Linux 2023 v5.15.8 running Tomcat 11 Corretto 25 *  | 2023.12.20261217 | Corretto 25.0.5.1.2 | 3.7.2 | Tomcat 11.0.30 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** Corretto 21 with Tomcat 11 AL2023 version 5.15.8** <br /> * 64bit Amazon Linux 2023 v5.15.8 running Tomcat 11 Corretto 21 *  | 2023.12.20261217 | Corretto 21.0.13.1.2 | 3.7.2 | Tomcat 11.0.30 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** Corretto 17 with Tomcat 11 AL2023 version 5.15.8** <br /> * 64bit Amazon Linux 2023 v5.15.8 running Tomcat 11 Corretto 17 *  | 2023.12.20261217 | Corretto 17.0.21.1.2 | 3.7.2 | Tomcat 11.0.30 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** Corretto 21 with Tomcat 10 AL2023 version 5.15.8** <br /> * 64bit Amazon Linux 2023 v5.15.8 running Tomcat 10 Corretto 21 *  | 2023.12.20261217 | Corretto 21.0.13.1.2 | 3.7.2 | Tomcat 10.1.63 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** Corretto 17 with Tomcat 10 AL2023 version 5.15.8** <br /> * 64bit Amazon Linux 2023 v5.15.8 running Tomcat 10 Corretto 17 *  | 2023.12.20261217 | Corretto 17.0.21.1.2 | 3.7.2 | Tomcat 10.1.63 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** Corretto 17 with Tomcat 9 AL2023 version 5.15.8** <br /> * 64bit Amazon Linux 2023 v5.15.8 running Tomcat 9 Corretto 17 *  | 2023.12.20261217 | Corretto 17.0.21.1.2 | 3.7.2 | Tomcat 9.0.124 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** Corretto 11 with Tomcat 9 AL2023 version 5.15.8** <br /> * 64bit Amazon Linux 2023 v5.15.8 running Tomcat 9 Corretto 11 *  | 2023.12.20261217 | Corretto 11.0.33.1.1 | 3.7.2 | Tomcat 9.0.124 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** Corretto 8 with Tomcat 9 AL2023 version 5.15.8** <br /> * 64bit Amazon Linux 2023 v5.15.8 running Tomcat 9 Corretto 8 *  | 2023.12.20261217 | Corretto 8.514.01.1 | 3.7.2 | Tomcat 9.0.125 | nginx 1.30.8 (default), Apache 2.4.72 | 

 For information about previous platform versions, see [Tomcat platform history](platform-history-java.md).

## .NET Core on Linux
<a name="platforms-supported.dotnetlinux"></a>

Elastic Beanstalk supports the following .NET Core on Linux platform versions.



|  Platform Version and *Solution Stack Name*   |  Framework  |  Proxy Server  |  AMI  |  AWS X-Ray  | 
| --- | --- | --- | --- | --- | 
|  ** .NET 11 on AL2023 version 3.13.3** <br /> * 64bit Amazon Linux 2023 v3.13.3 running .NET 11 *  | .NET 11.0.1, supports 11.0.1 | nginx 1.30.8 | 2023.12.20261217 | 3.7.2 | 
|  ** .NET 10 on AL2023 version 3.13.3** <br /> * 64bit Amazon Linux 2023 v3.13.3 running .NET 10 *  | .NET 10.0.16, supports 10.0.16 | nginx 1.30.8 | 2023.12.20261217 | 3.7.2 | 
|  ** .NET 9 on AL2023 version 3.13.3** <br /> * 64bit Amazon Linux 2023 v3.13.3 running .NET 9 *  | .NET 9.0.23, supports 9.0.23 | nginx 1.30.8 | 2023.12.20261217 | 3.7.2 | 
|  ** .NET 8 on AL2023 version 3.13.3** <br /> * 64bit Amazon Linux 2023 v3.13.3 running .NET 8 *  | .NET 8.0.34, supports 8.0.34 | nginx 1.30.8 | 2023.12.20261217 | 3.7.2 | 

 For information about platform versions scheduled for retirement as published in [Platform Support Policy](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/platforms-support-policy.html), see [.NET Core on Linux](platforms-retiring.md#platforms-retiring.dotnetlinux) on the *Retiring Platform Versions* page. For information about previous platform versions, see [.NET Core on Linux platform history](platform-history-dotnetlinux.md).

## .NET on Windows Server
<a name="platforms-supported.net"></a>

You can get started in minutes using the [AWS Toolkit for Visual Studio](https://aws.amazon.com/visualstudio/). The toolkit includes the AWS libraries, project templates, code samples, and documentation. The AWS SDK for .NET supports the development of applications using .NET Framework 2.0 or later. 

**Note**  
This platform doesn't support the following Elastic Beanstalk features:  
Worker environments. For details, see [AWS Elastic Beanstalk Worker Environments](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features-managing-env-tiers.html) in the *AWS Elastic Beanstalk Developer Guide*.

To learn how to get started deploying a .NET application using the AWS Toolkit for Visual Studio, see [Creating and Deploying Elastic Beanstalk Applications in .NET Using AWS Toolkit for Visual Studio](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_NET.html) in the *AWS Elastic Beanstalk Developer Guide*.

For information about the latest Microsoft security updates, see [Security TechCenter](https://portal.msrc.microsoft.com/en-us/) and [Security Advisories and Bulletins](https://technet.microsoft.com/en-us/library/security/).

 For information about previous .NET on Windows Server platform versions for Elastic Beanstalk, see [.NET on Windows Server platform history](platform-history-dotnet.md).

Elastic Beanstalk supports the following .NET on Windows Server platform versions.

### Configuration basics
<a name="platforms-supported.net.basics"></a>



|  Platform Version  |  Solution Stack Name  |  Framework  |  Proxy Server  | 
| --- | --- | --- | --- | 
|  ** Windows Server 2025 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server 2025 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server Core 2025 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server Core 2025 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server 2022 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server 2022 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server Core 2022 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server Core 2022 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8.1, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server 2019 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server 2019 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8, supports 4.x, 2.0 | IIS 10.0 | 
|  ** Windows Server Core 2019 with IIS 10.0 version 2.23.12**  |  * 64bit Windows Server Core 2019 v2.23.12 running IIS 10.0 *  | .NET 10.0.16, supports 10.0.16, 9.0.23, 8.0.34<br />.NET Framework 4.8, supports 4.x, 2.0 | IIS 10.0 | 

### More details
<a name="platforms-supported.net.details"></a>



|  Platform Version  |  AMI version  |  AWS SDK for .NET  |  EC2Launch  |  SSM Agent  |  Web Deploy  |  AWS X-Ray  | 
| --- | --- | --- | --- | --- | --- | --- | 
|  ** Windows Server 2025 with IIS 10.0 version 2.23.12**  | 2026.12.10 |  | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server Core 2025 with IIS 10.0 version 2.23.12**  | 2026.12.10 |  | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server 2022 with IIS 10.0 version 2.23.12**  | 2026.12.10 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server Core 2022 with IIS 10.0 version 2.23.12**  | 2026.12.10 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server 2019 with IIS 10.0 version 2.23.12**  | 2026.12.10 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 
|  ** Windows Server Core 2019 with IIS 10.0 version 2.23.12**  | 2026.12.10 | 3.7.1252.1 | 2.5.3 | 3.3.5828.0 | 4.0 | 3.7.2 | 

## Node.js
<a name="platforms-supported.nodejs"></a>

Each Node.js platform version on Amazon Linux 2023 supports one Node.js version. Each Node.js version includes a respective version of npm (the Node.js package manager). The table lists npm versions in parentheses.

Elastic Beanstalk supports the following Node.js platform versions.



|  Platform Version and *Solution Stack Name*   |  AMI  |  Node.js versions (npm versions)  |  Proxy Server  |  Git  |  AWS X-Ray  | 
| --- | --- | --- | --- | --- | --- | 
|  ** Node.js 26 AL2023 version 6.12.8** <br /> * 64bit Amazon Linux 2023 v6.12.8 running Node.js 26 *  | 2023.12.20261217 | 26.15.1 (11.21.3)<br /> Default version: v26.15.1 | nginx 1.30.8 (default), Apache 2.4.72 | 2.50.1 | 3.7.2 | 
|  ** Node.js 24 AL2023 version 6.12.8** <br /> * 64bit Amazon Linux 2023 v6.12.8 running Node.js 24 *  | 2023.12.20261217 | 24.24.0 (11.21.3)<br /> Default version: v24.24.0 | nginx 1.30.8 (default), Apache 2.4.72 | 2.50.1 | 3.7.2 | 
|  ** Node.js 22 AL2023 version 6.12.8** <br /> * 64bit Amazon Linux 2023 v6.12.8 running Node.js 22 *  | 2023.12.20261217 | 22.24.0 (10.9.9)<br /> Default version: v22.24.0 | nginx 1.30.8 (default), Apache 2.4.72 | 2.50.1 | 3.7.2 | 

 For information about platform versions scheduled for retirement as published in [Platform Support Policy](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/platforms-support-policy.html), see [Node.js](platforms-retiring.md#platforms-retiring.nodejs) on the *Retiring Platform Versions* page. For information about previous platform versions, see [Node.js platform history](platform-history-nodejs.md).

## PHP
<a name="platforms-supported.PHP"></a>

Elastic Beanstalk supports the following PHP platform versions.



|  Platform Version and *Solution Stack Name*   |  AMI  |  Language  |  Package Manager  |  Proxy Server  | 
| --- | --- | --- | --- | --- | 
|  ** PHP 8.6 AL2023 version 4.15.2** <br /> * 64bit Amazon Linux 2023 v4.15.2 running PHP 8.6 *  | 2023.12.20261217 | PHP 8.6.1 | Composer 2.11.4, PIE 1.6.4 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** PHP 8.5 AL2023 version 4.15.2** <br /> * 64bit Amazon Linux 2023 v4.15.2 running PHP 8.5 *  | 2023.12.20261217 | PHP 8.5.14 | Composer 2.11.4, PIE 1.6.4 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** PHP 8.4 AL2023 version 4.15.2** <br /> * 64bit Amazon Linux 2023 v4.15.2 running PHP 8.4 *  | 2023.12.20261217 | PHP 8.4.29 | Composer 2.11.4, PIE 1.6.4 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** PHP 8.3 AL2023 version 4.15.2** <br /> * 64bit Amazon Linux 2023 v4.15.2 running PHP 8.3 *  | 2023.12.20261217 | PHP 8.3.38 | Composer 2.11.4, PIE 1.6.4 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** PHP 8.2 AL2023 version 4.15.2** <br /> * 64bit Amazon Linux 2023 v4.15.2 running PHP 8.2 *  | 2023.12.20261217 | PHP 8.2.37 | Composer 2.11.4, PIE 1.6.4 | nginx 1.30.8 (default), Apache 2.4.72 | 

 For information about platform versions scheduled for retirement as published in [Platform Support Policy](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/platforms-support-policy.html), see [PHP](platforms-retiring.md#platforms-retiring.PHP) on the *Retiring Platform Versions* page. For information about previous platform versions, see [PHP platform history](platform-history-php.md).

## Python
<a name="platforms-supported.python"></a>

Elastic Beanstalk supports the following Python platform versions.



|  Platform Version and *Solution Stack Name*   |  AMI  |  Language  |  Package Manager  |  AWS X-Ray  |  Proxy Server  | 
| --- | --- | --- | --- | --- | --- | 
|  ** Python 3.15 AL2023 version 4.15.2** <br /> * 64bit Amazon Linux 2023 v4.15.2 running Python 3.15 *  | 2023.12.20261217 | Python 3.15.3 | pip 26.3.1, pipenv 2026.14.1, uv 0.13.17 | 3.7.2 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** Python 3.14 AL2023 version 4.15.2** <br /> * 64bit Amazon Linux 2023 v4.15.2 running Python 3.14 *  | 2023.12.20261217 | Python 3.14.11 | pip 26.3.1, pipenv 2026.14.1, uv 0.13.17 | 3.7.2 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** Python 3.13 AL2023 version 4.15.2** <br /> * 64bit Amazon Linux 2023 v4.15.2 running Python 3.13 *  | 2023.12.20261217 | Python 3.13.18 | pip 26.3.1, pipenv 2026.14.1, uv 0.13.17 | 3.7.2 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** Python 3.12 AL2023 version 4.15.2** <br /> * 64bit Amazon Linux 2023 v4.15.2 running Python 3.12 *  | 2023.12.20261217 | Python 3.12.16 | pip 26.3.1, pipenv 2026.14.1, uv 0.13.17 | 3.7.2 | nginx 1.30.8 (default), Apache 2.4.72 | 
|  ** Python 3.11 AL2023 version 4.15.2** <br /> * 64bit Amazon Linux 2023 v4.15.2 running Python 3.11 *  | 2023.12.20261217 | Python 3.11.18 | pip 26.3.1, pipenv 2026.14.1, uv 0.13.17 | 3.7.2 | nginx 1.30.8 (default), Apache 2.4.72 | 

 For information about previous platform versions, see [Python platform history](platform-history-python.md).

## Ruby
<a name="platforms-supported.ruby"></a>

Elastic Beanstalk supports the following Ruby platform versions.



|  Platform Version and *Solution Stack Name*   |  AMI  |  Language  |  Package Manager  |  Application Server  |  AWS X-Ray  |  Proxy Server  | 
| --- | --- | --- | --- | --- | --- | --- | 
|  ** Ruby 4.0 AL2023 version 4.15.8** <br /> * 64bit Amazon Linux 2023 v4.15.8 running Ruby 4.0 *  | 2023.12.20261217 | Ruby 4.0.10 | RubyGems 4.0.20 | Puma 8.2.0 | 3.7.2 | nginx 1.30.8 | 
|  ** Ruby 3.4 AL2023 version 4.15.8** <br /> * 64bit Amazon Linux 2023 v4.15.8 running Ruby 3.4 *  | 2023.12.20261217 | Ruby 3.4.13-p195 | RubyGems 3.6.9 | Puma 8.2.0 | 3.7.2 | nginx 1.30.8 | 
|  ** Ruby 3.3 AL2023 version 4.15.8** <br /> * 64bit Amazon Linux 2023 v4.15.8 running Ruby 3.3 *  | 2023.12.20261217 | Ruby 3.3.14-p208 | RubyGems 3.5.22 | Puma 8.2.0 | 3.7.2 | nginx 1.30.8 | 

 For information about platform versions scheduled for retirement as published in [Platform Support Policy](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/platforms-support-policy.html), see [Ruby](platforms-retiring.md#platforms-retiring.ruby) on the *Retiring Platform Versions* page. For information about previous platform versions, see [Ruby platform history](platform-history-ruby.md).