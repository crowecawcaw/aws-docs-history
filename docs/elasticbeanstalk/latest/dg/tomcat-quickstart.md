

# QuickStart: Deploy a Java JSP web application for Tomcat to Elastic Beanstalk

This tutorial walks you through the process of creating a simple Java web application using JavaServer Pages (JSPs). If you'd like to bundle multiple web applications in the form of WAR files in a single Elastic Beanstalk environment, see [Bundling multiple WAR files for Tomcat environments](java-tomcat-multiple-war-files.md).

**Not for production use**  
Examples are intended for demonstration only. Do not use example applications in production.

**Topics**
+ [Your AWS account](#tomcat-quickstart-aws-account)
+ [Prerequisites](#tomcat-quickstart-prereq)
+ [Step 1: Create a Java JSP application](#tomcat-quickstart-create-app)
+ [Step 2: Deploy your Java JSP application with the EB CLI](#tomcat-quickstart-deploy)
+ [Step 3: Run your application on Elastic Beanstalk](#tomcat-quickstart-run-eb-ap)
+ [Step 4: Clean up](#go-tutorial-cleanup)
+ [AWS resources for your application](#tomcat-quickstart-eb-resources)
+ [Next steps](#tomcat-quickstart-next-steps)
+ [Deploy with the Elastic Beanstalk console](#tomcat-quickstart-console)

## Your AWS account
<a name="tomcat-quickstart-aws-account"></a>

If you're not already an AWS customer, you need to create an AWS account. Signing up enables you to access Elastic Beanstalk and other AWS services that you need.

If you already have an AWS account, you can move on to [Prerequisites](#tomcat-quickstart-prereq).

### Create an AWS account
<a name="tomcat-quickstart-aws-account-procedure"></a>

#### Sign up for an AWS account
<a name="sign-up-for-aws"></a>

To get started with AWS, you need an AWS account. There are two ways to sign up for AWS. If you want complete control over account configuration and where your content is stored, or if you have regulated workloads such as HIPAA or FedRAMP, use [Sign up for AWS (advanced)](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html). If you are a new user and want to use a login you already own to sign in to AWS and create an AWS environment with preconfigured defaults in select [AWS Regions](https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html), use [Sign up for AWS](https://docs.aws.amazon.com/accounts/latest/reference/sign-in-new.html).

## Prerequisites
<a name="tomcat-quickstart-prereq"></a>

To follow the procedures in this guide, you will need a command line terminal or shell to run commands. Commands are shown in listings preceded by a prompt symbol ($) and the name of the current directory, when appropriate.

```
~/eb-project$ this is a command
this is output
```

On Linux and macOS, you can use your preferred shell and package manager. On Windows you can [install the Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to get a Windows-integrated version of Ubuntu and Bash.

### EB CLI
<a name="tomcat-quickstart-prereq.ebcli"></a>

This tutorial uses the Elastic Beanstalk Command Line Interface (EB CLI). For details on installing and configuring the EB CLI, see [Install EB CLI with setup script (recommended)](eb-cli3.md#eb-cli3-install) and [Configure the EB CLI](eb-cli3-configuration.md).

## Step 1: Create a Java JSP application
<a name="tomcat-quickstart-create-app"></a>

Create a project directory.

```bash
~$ mkdir eb-tomcat
~$ cd eb-tomcat
```

Next, create an application that you'll deploy using Elastic Beanstalk. We'll create a "Hello World" web application.

Create a simple JSP file named `index.jsp`.

**Example `~/eb-tomcat/index.jsp`**  

```html
<html>
  <body>
    <%out.println("Hello Elastic Beanstalk!");%>
  </body>
</html>
```

## Step 2: Deploy your Java JSP application with the EB CLI
<a name="tomcat-quickstart-deploy"></a>

Run the following commands to create an Elastic Beanstalk environment for this application.

 

**To create an environment and deploy your Java JSP application**

1. Initialize your EB CLI repository with the **eb init** command.

   ```bash
   ~/eb-tomcat$ eb init -p "Tomcat 11 with Corretto 25 running on 64bit Amazon Linux 2023" \
       tomcat-tutorial --region {{us-east-2}}
   ```

   This command creates an application named `tomcat-tutorial` and configures your local repository to create environments with the recommended platform version of the *Tomcat 11 with Corretto 25 running on 64bit Amazon Linux 2023* platform branch.

1. (Optional) Run **eb init** again to configure a default key pair so that you can use SSH to connect to the EC2 instance running your application.

   ```bash
   ~/eb-tomcat$ eb init
   Do you want to set up SSH for your instances?
   (y/n): y
   Select a keypair.
   1) my-keypair
   2) [ Create new KeyPair ]
   ```

   Select a key pair if you have one already, or follow the prompts to create one. If you don't see the prompt or need to change your settings later, run **eb init -i**.

1. Create an environment and deploy your application to it with **eb create**. The `--single` option creates a single-instance environment without a load balancer. Elastic Beanstalk automatically builds a zip file for your application and deploys it to Tomcat.

   ```bash
   ~/eb-tomcat$ eb create tomcat-env --single
   ```

   It takes about five minutes for Elastic Beanstalk to create your environment.
**Note**  
A single-instance environment uses an Elastic IP address. If environment creation fails with the error `The maximum number of addresses has been reached`, release Elastic IP addresses that you don't use, or request a quota increase for Elastic IP addresses. Then terminate the failed environment and create it again.

## Step 3: Run your application on Elastic Beanstalk
<a name="tomcat-quickstart-run-eb-ap"></a>

When the process to create your environment completes, open your website with **eb open**.

```bash
~/eb-tomcat$ eb open
```

Congratulations\! You've deployed a Java JSP application with Elastic Beanstalk\! This opens a browser window using the domain name created for your application.

## Step 4: Clean up
<a name="go-tutorial-cleanup"></a>

You can terminate your environment when you finish working with your application. Elastic Beanstalk terminates all AWS resources associated with your environment.

To terminate your Elastic Beanstalk environment with the EB CLI run the following command.

```bash
~/eb-tomcat$ eb terminate --all
```

The `--all` option terminates the environment and deletes the application, all of its application versions, and the source bundles that the EB CLI uploaded to Amazon S3. It also removes the `.elasticbeanstalk` directory from your project. When prompted, enter the application name to confirm. The command doesn't delete the Elastic Beanstalk Amazon S3 bucket, the Amazon EC2 instance profile, or the service role. You can keep them and reuse them for other environments.

## AWS resources for your application
<a name="tomcat-quickstart-eb-resources"></a>

You just created a single-instance environment. It runs your application on one EC2 instance with no load balancer, and an Auto Scaling group keeps that instance running. For single-instance environments, Elastic Beanstalk creates the following AWS resources:
+ **EC2 instance** – An Amazon EC2 virtual machine configured to run web apps on the platform you choose.

  Each platform runs a different set of software, configuration files, and scripts to support a specific language version, framework, web container, or combination thereof. Most platforms use either Apache or nginx as a reverse proxy that processes web traffic in front of your web app, forwards requests to it, serves static assets, and generates access and error logs.
+ **Instance security group** – An Amazon EC2 security group configured to allow incoming HTTP traffic on port 80 from anywhere. By default, traffic is not allowed on other ports.
+ **Elastic IP address** – A static public IP address that's attached to the EC2 instance.
+ **Auto Scaling group** – An Auto Scaling group with a minimum and maximum of one instance. It replaces the instance if it is terminated or becomes unavailable.
+ **Amazon S3 bucket** – A storage location for your source code, logs, and other artifacts that are created when you use Elastic Beanstalk.
+ **CloudFormation stack** – Elastic Beanstalk uses CloudFormation to launch the resources in your environment and propagate configuration changes. The resources are defined in a template that you can view in the [CloudFormation console](https://console.aws.amazon.com/cloudformation).
+  **Domain name** – A domain name that routes to your web app in the form *{{subdomain}}.{{region}}.elasticbeanstalk.com*. 

Elastic Beanstalk manages all of these resources. When you terminate your environment, Elastic Beanstalk terminates all of them except the Amazon S3 bucket.

## Next steps
<a name="tomcat-quickstart-next-steps"></a>

After you have an environment running an application, you can deploy a new version of the application or a different application at any time. Deploying a new application version is very quick because it doesn't require provisioning or restarting EC2 instances. You can also explore your new environment using the Elastic Beanstalk console. For detailed steps, see [Explore your environment](GettingStarted.md#GettingStarted.Explore) in the *Getting started* chapter of this guide.

**Try more tutorials**  
If you'd like to try other tutorials with different example applications, see [Sample applications and tutorials](java-getstarted.md).

After you deploy a sample application or two and are ready to start developing and running Java applications in a local Tomcat web container, see [Setting up your Java development environment](java-development-environment.md). 

## Deploy with the Elastic Beanstalk console
<a name="tomcat-quickstart-console"></a>

You can also use the Elastic Beanstalk console to launch the sample application. For detailed steps, see [Create an example application](GettingStarted.md#GettingStarted.CreateApp) in the *Getting started* chapter of this guide.