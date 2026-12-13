

AWS .NET Modernization Tools Porting Assistant (PA) for .NET, AWS App2Container (A2C), AWS Toolkit for .NET Refactoring (TR), and AWS Microservice Extractor (ME) for .NET is no longer open to new customers. If you would like to use the service, sign up prior to November 7, 2025. Alternatively use [AWS Transform](https://aws.amazon.com/transform/), which is an agentic AI service developed to accelerate enterprise modernization of .NET.

# App2Container compatibility

The following documentation provides information for the operating systems, software, and tooling that you can use with App2Container.

**Topics**
+ [Operating system compatibility](#os-info-a2c)
+ [Containerization features](#containers-a2c)
+ [Deployment features](#deployments-a2c)
+ [Pipeline support](#pipelines-a2c)

## Operating system compatibility
<a name="os-info-a2c"></a>

The following table contains information about the applications that App2Container supports for each operating system.


| Compatibility item | Linux | Windows | 
| --- | --- | --- | 
| Supported application server operating systems <sup>1</sup> |  +  Ubuntu (version 18.04 and later) <br />+  CentOS (version 8 and later) <br />+  RHEL (version 7 and later) <br />+  Amazon Linux 2 (AL2) <br />+  Amazon Linux 2023 (AL2023)   |  +  Windows Server 2016 and later <sup>2</sup>   | 
| Container hosts | The container host can be any supported application server operating system. The major kernel version of the container host must match with the container image. | The container host operating system must be either Windows Server 2016, 2019, or 2022. The Windows Server operating system version of the container host must match the container image. App2Container automatically deploys the container host using the same operating system used for the containerization process. | 
| Application types |  +  Java applications <br />+  .NET applications   |  +  IIS .NET applications   | 
| Supported frameworks |  +  Java (JDK 1.8 and later)   Tomcat   TomEE   JBoss (standalone mode)   <br />+  .NET applications   .NET Core 3.1   .NET 5   .NET 6   .NET 7   .NET 8   .NET 9     | .NET Framework version 3.5 and 4.x | 
| Unsupported application features | High Availability (HA) clusters |  +  IIS applications that use files and registries outside of IIS web application directories   | 
| Additional system requirements |  +  Docker version 17.07 and later <sup>3</sup> <br />+  kubectl versions up to v1.30 for Amazon EKS deployments.   |  +  Docker version 17.07 and later <sup>3</sup> <br />+  kubectl versions up to v1.30 for Amazon EKS deployments. <br />+  Windows IIS (7.5 and later) <br />+  Windows PowerShell version 5.1 or PowerShell version 6 and later   | 

<sup>1</sup> We have only tested the operating systems and configurations listed. Other operating systems could be compatible, but have not been tested.

<sup>2</sup> App2Container v1.47 is the last version that supports Windows 2008 and 2012. These operating systems also require a worker machine. We recommend using a later version of the Windows Server operating system to be able to use the latest version of App2Container. For more information, see [Applications you can containerize using AWS App2Container](supported-applications.md).

<sup>3</sup> Docker must be installed to use App2Container. For more information, see [Prerequisites: Set up your servers](start-intro.md#start-containerize-prereq).

**Note**  
 Windows client operating systems such as Windows 7 and Windows 10 aren't supported.

## Containerization features
<a name="containers-a2c"></a>

App2Container supports the following containerization features.


|  Containerization feature  |  Linux  |  Windows  | 
| --- | --- | --- | 
| gMSA for connection with Active Directory | Not supported | Supported | 
| Containerization of multiple applications in the same container | Not supported | Supported \* | 
| Containerization of applications that use multiple ports | Not supported | Supported | 

\* Containerizing multiple applications in the same container for Windows requires that the applications are nested under a main IIS site.

For more information about configuring Windows containers with additional ports and multiple applications, see [Configuring application containers](config-containers.md).

For more information about group managed service accounts (gMSAs), see [Configuring container deployment](config-deployment.md).

## Deployment features
<a name="deployments-a2c"></a>

The following table lists the deployment services that App2Container supports.


<table>
<thead>
  <tr><th>Deployment feature</th><th colspan="3">Linux</th><th colspan="3">Windows</th></tr>
</thead>
<tbody>
  <tr><th></th><td>Amazon ECS (AWS Fargate only)</td><td>Amazon EKS (Amazon EC2 only)</td><td>AWS App Runner</td><td>Amazon ECS (AWS Fargate)</td><td>Amazon ECS (Amazon EC2)</td><td>Amazon EKS (Amazon EC2 only)</td></tr>
  <tr><td>Modify memory usage</td><td>Supported</td><td>Supported</td><td>Not supported</td><td>Supported <sup>1</sup></td><td>Supported</td><td>Supported</td></tr>
  <tr><td>Modify CPU usage</td><td>Supported</td><td>Supported</td><td>Not supported</td><td>Supported</td><td>Supported</td><td>Supported</td></tr>
  <tr><td>Load balancer types</td><td>Application Load Balancer</td><td>Application Load Balancer, Network Load Balancer with Nginx</td><td>N/A</td><td>Application Load Balancer</td><td>Application Load Balancer</td><td>Application Load Balancer, Network Load Balancer with Nginx</td></tr>
  <tr><td>Reuse VPC ²</td><td>Supported</td><td>Supported</td><td>Not supported</td><td>Supported</td><td>Supported</td><td>Supported</td></tr>
  <tr><td>Reuse cluster previously deployed with App2Container <sup>2</sup></td><td>Supported</td><td>Supported</td><td>N/A</td><td>Supported</td><td>Supported</td><td>Supported</td></tr>
  <tr><td>FireLens logging</td><td>Supported</td><td>Not supported</td><td>Not supported</td><td>Not supported</td><td>Not supported</td><td>Not supported</td></tr>
  <tr><td>gMSA for connection with Active Directory</td><td>Not supported</td><td>Not supported</td><td>Not supported</td><td>Not supported</td><td>Supported</td><td>Supported</td></tr>
  <tr><td>Deploy complex .NET applications <sup>3</sup></td><td>N/A</td><td>N/A</td><td>N/A</td><td>Supported</td><td>Supported</td><td>Supported</td></tr>
</tbody>
</table>


<sup>1</sup> AWS Fargate only supports certain Windows Server operating systems for running Windows containers. Select a Windows Server operating system that both Fargate and App2Container support. For more information, see [Windows platform versions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/platform-windows-fargate.html) in the *Amazon ECS User Guide for AWS Fargate*.

<sup>2</sup> You can reuse certain components that App2Container created for a prior deployment. For more information about the `reuseResources` object, see [Configuring container deployment](config-deployment.md).

<sup>3</sup> A complex .NET application has multiple Windows .NET application components running in a single container. For more information, see [Containerizing complex Windows .NET applications with App2Container](summary-complex-win-apps.md).

For more information about FireLens for Amazon ECS, see [Custom log routing](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_firelens.html) in the *Amazon Elastic Container Service Developer Guide*.

For more information about deployment settings for group managed service accounts (gMSAs), see [Configuring container deployment](config-deployment.md).

## Pipeline support
<a name="pipelines-a2c"></a>

App2Container supports AWS CodePipeline, Jenkins, and Azure DevOps Services pipeline types for both Windows and Linux. For more information about configuring pipelines, see [Configuring container pipelines](config-pipeline.md) and [Examples](cmd-generate-pipeline.md#generate-pipeline-examples).