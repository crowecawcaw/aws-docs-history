

# Create an Elastic Beanstalk application source bundle

This topic explains how to upload your application source files to Elastic Beanstalk in a source bundle. It explains the requirements of a source bundle, the structure, and the approaches to create one.

A source bundle is an archive (for example, a `ZIP` or `WAR` file) of your application source stored in Amazon Simple Storage Service (Amazon S3). It is supported by both Standard and Cluster modes (the same `SourceBundle` input to `CreateApplicationVersion`). What differs is how Elastic Beanstalk consumes it. In Beanstalk Standard it's deployed onto the managed platform, so the platform-specific packaging in this topic is Standard-only. In Beanstalk Cluster it's the input Elastic Beanstalk builds into a container image with a Dockerfile or Cloud Native Buildpacks (if not deploying from an image URI). For the Cluster build path, see [Building container images for Beanstalk Cluster environments](beanstalk-cluster-app-versions.md).

When you use the AWS Elastic Beanstalk console to deploy a new application or an application version, you'll need to upload the files for the application in a *source bundle*. Your source bundle must meet the following requirements: 
+ Consist of a single `ZIP` file or `WAR` file (you can include multiple `WAR` files inside your `ZIP` file)
+ Not exceed 500 MB
+ Not include a parent folder or top-level directory (subdirectories are fine)

If you want to deploy a worker application that processes periodic background tasks, your application source bundle must also include a `cron.yaml` file. For more information, see [Periodic tasks](using-features-managing-env-tiers.md#worker-periodictasks).

If you are deploying your application with the Elastic Beanstalk Command Line Interface (EB CLI), the AWS Toolkit for Eclipse, or the AWS Toolkit for Visual Studio, the ZIP or WAR file will automatically be structured correctly. For more information, see [Setting up the EB command line interface (EB CLI) to manage Elastic Beanstalk](eb-cli3.md), [Deploying Java applications with Elastic Beanstalk](create_deploy_Java.md), and [The AWS Toolkit for Visual Studio](dotnet-toolkit.md).

**Topics**
+ [Creating a source bundle from the command line](#using-features.deployment.source.commandline)
+ [Creating a source bundle with Git](#using-features.deployment.source.git)
+ [Zipping files in Mac OS X Finder or Windows explorer](#using-features.deployment.source.gui)
+ [Creating a source bundle for a .NET application](#using-features.deployment.source.dotnet)
+ [Testing your source bundle](#using-features.deployment.source.test)

## Creating a source bundle from the command line
<a name="using-features.deployment.source.commandline"></a>

The following `zip` command creates a source bundle. Run it from inside your project folder. It uses `.` (the current folder) as the input, so the archive includes hidden files and folders without adding a top-level folder.

```bash
~/myapp$ zip -r ../myapp.zip .
  adding: app.js (deflated 63%)
  adding: index.js (deflated 44%)
  adding: manual.js (deflated 64%)
  adding: package.json (deflated 40%)
  adding: restify.js (deflated 85%)
  adding: .ebextensions/ (stored 0%)
  adding: .ebextensions/xray.config (stored 0%)
```

This ensures that Elastic Beanstalk [configuration files](ebextensions.md) and other files and folders that start with a period are included in the archive.

For Tomcat web applications, use `jar` to create a web archive.

```bash
~/myapp$ jar -cvf {{myapp}}.war .
```

The preceding commands include hidden files that may increase your source bundle size unnecessarily. To leave files out, add `-x` patterns.

```bash
~/myapp$ zip -r ../myapp.zip . -x ".git/*" -x "node_modules/*"
```

You can also [create your source bundle with Git](#using-features.deployment.source.git).

## Creating a source bundle with Git
<a name="using-features.deployment.source.git"></a>

If you're using Git to manage your application source code, use the `git archive` command to create your source bundle.

```bash
$ git archive -v -o {{myapp}}.zip --format=zip HEAD
```

`git archive` only includes files that are stored in git, and excludes ignored files and git files. This helps keep your source bundle as small as possible. For more information, go to the [git-archive manual page](https://git-scm.com/docs/git-archive).

## Zipping files in Mac OS X Finder or Windows explorer
<a name="using-features.deployment.source.gui"></a>

When you create a `ZIP` file in Mac OS X Finder or Windows Explorer, make sure you zip the files and subfolders themselves, rather than zipping the parent folder. 

**Note**  
The graphical user interface (GUI) on Mac OS X and Linux-based operating systems does not display files and folders with names that begin with a period (.). Use the command line instead of the GUI to compress your application if the `ZIP` file must include a hidden folder, such as `.ebextensions`. For command line procedures to create a `ZIP` file on Mac OS X or a Linux-based operating system, see [Creating a source bundle from the command line](#using-features.deployment.source.commandline).

**Example**  
Suppose you have a Python project folder labeled `myapp`, which includes the following files and subfolders:   

```text
myapplication.py
README.md
static/
static/css
static/css/styles.css
static/img
static/img/favicon.ico
static/img/logo.png
templates/
templates/base.html
templates/index.html
```
As noted in the list of requirements above, your source bundle must be compressed without a parent folder, so that its decompressed structure does not include an extra top-level directory. In this example, no `myapp` folder should be created when the files are decompressed (or, at the command line, no `myapp` segment should be added to the file paths).   
This sample file structure is used throughout this topic to illustrate how to zip files.

## Creating a source bundle for a .NET application
<a name="using-features.deployment.source.dotnet"></a>

If you use Visual Studio, you can use the deployment tool included in the AWS Toolkit for Visual Studio to deploy your .NET application to Elastic Beanstalk. For more information, see [Deploying Elastic Beanstalk applications in .NET using AWS deployment tools](deploy_NET_standalone_tool.md).

If you need to manually create a source bundle for your .NET application, you cannot simply create a `ZIP` file that contains the project directory. You must create a web deployment package for your project that is suitable for deployment to Elastic Beanstalk. There are several methods you can use to create a deployment package:
+ Create the deployment package using the **Publish Web** wizard in Visual Studio. For more information, go to [How to: Create a Web Deployment Package in Visual Studio](https://msdn.microsoft.com/en-us/library/dd465323.aspx).
**Important**  
When creating the web deployment package, you must start the **Site name** with `Default Web Site`.
+ If you have a .NET project, you can create the deployment package using the **msbuild** command as shown in the following example. 
**Important**  
The `DeployIisAppPath` parameter must begin with `Default Web Site`.

  ```bash
  C:/> msbuild {{<web_app>.csproj}} /t:Package /p:DeployIisAppPath="Default Web Site"
  ```
+ If you have a website project, you can use the IIS Web Deploy tool to create the deployment package. For more information, go to [Packaging and Restoring a Web site](https://www.iis.net/learn/publish/using-web-deploy/packaging-and-restoring-a-web-site).
**Important**  
The `apphostconfig` parameter must begin with `Default Web Site`.

If you are deploying multiple applications or an ASP.NET Core application, put your `.ebextensions` folder in the root of the source bundle, side by side with the application bundles and manifest file:

```text
~/workspace/source-bundle/
|-- .ebextensions
|   |-- environmentvariables.config
|   `-- healthcheckurl.config
|-- AspNetCore101HelloWorld.zip
|-- AspNetCoreHelloWorld.zip
|-- aws-windows-deployment-manifest.json
`-- VS2015AspNetWebApiApp.zip
```

## Testing your source bundle
<a name="using-features.deployment.source.test"></a>

You may want to test your source bundle locally before you upload it to Elastic Beanstalk. Because Elastic Beanstalk essentially uses the command line to extract the files, it's best to do your tests from the command line rather than with a GUI tool. 

Ensure that the decompressed files appear in the same folder as the archive itself, rather than in a new top-level folder or directory.

On macOS or Linux, you can also list the contents of the archive without decompressing it. No path should start with the name of your project folder.

```bash
$ unzip -l myapp.zip
Archive:  myapp.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
      151  11-16-2026 10:02   package.json
      144  11-16-2026 10:02   server.js
        0  11-16-2026 10:02   .ebextensions/
...
```