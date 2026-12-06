

# QuickStart: Deploy a Java application to Elastic Beanstalk

This QuickStart tutorial walks you through the process of creating a Java application and deploying it to an AWS Elastic Beanstalk environment.

**Not for production use**  
Examples are intended for demonstration only. Do not use example applications in production.

**Topics**
+ [Your AWS account](#java-quickstart-aws-account)
+ [Prerequisites](#java-quickstart-prereq)
+ [Step 1: Create a Java application](#java-quickstart-create-app)
+ [Step 2: Run your application locally](#java-quickstart-run-local)
+ [Step 3: Deploy your Java application with the EB CLI](#java-quickstart-deploy)
+ [Step 4: Run your application on Elastic Beanstalk](#java-quickstart-run-eb-ap)
+ [Step 5: Clean up](#java-tutorial-cleanup)
+ [AWS resources for your application](#java-quickstart-eb-resources)
+ [Next steps](#java-quickstart-next-steps)
+ [Deploy with the Elastic Beanstalk console](#java-quickstart-console)

## Your AWS account
<a name="java-quickstart-aws-account"></a>

If you're not already an AWS customer, you need to create an AWS account. Signing up enables you to access Elastic Beanstalk and other AWS services that you need.

If you already have an AWS account, you can move on to [Prerequisites](#java-quickstart-prereq).

### Create an AWS account
<a name="java-quickstart-aws-account-procedure"></a>

#### Sign up for an AWS account
<a name="sign-up-for-aws"></a>

To get started with AWS, you need an AWS account. There are two ways to sign up for AWS. If you want complete control over account configuration and where your content is stored, or if you have regulated workloads such as HIPAA or FedRAMP, use [Sign up for AWS (advanced)](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html). If you are a new user and want to use a login you already own to sign in to AWS and create an AWS environment with preconfigured defaults in select [AWS Regions](https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html), use [Sign up for AWS](https://docs.aws.amazon.com/accounts/latest/reference/sign-in-new.html).

## Prerequisites
<a name="java-quickstart-prereq"></a>

To follow the procedures in this guide, you will need a command line terminal or shell to run commands. Commands are shown in listings preceded by a prompt symbol ($) and the name of the current directory, when appropriate.

```
~/eb-project$ this is a command
this is output
```

On Linux and macOS, you can use your preferred shell and package manager. On Windows you can [install the Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to get a Windows-integrated version of Ubuntu and Bash.

### EB CLI
<a name="java-quickstart-prereq.ebcli"></a>

This tutorial uses the Elastic Beanstalk Command Line Interface (EB CLI). For details on installing and configuring the EB CLI, see [Install EB CLI with setup script (recommended)](eb-cli3.md#eb-cli3-install)and [Configure the EB CLI](eb-cli3-configuration.md).

### Java and Maven
<a name="java-quickstart-prereq.runtime"></a>

If you don't have Amazon Corretto installed on your local machine, you can install it by following the [ installation instructions](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/amazon-linux-install.html) in the *Amazon Corretto User Guide*.

Verify your Java installation by running the following command.

```bash
~$ java -version 
```

This tutorial uses Maven. Follow the [download](https://maven.apache.org/download.cgi) and [installation](https://maven.apache.org/install.html) instructions on the Apache Maven Project website. For more information about Maven see the [Maven Users Centre](https://maven.apache.org/users/index.html) on the Apache Maven Project website.

Verify your Maven installation by running the following command.

```bash
~$ mvn -v
```

## Step 1: Create a Java application
<a name="java-quickstart-create-app"></a>

Create a project directory.

```bash
~$ mkdir eb-java
~$ cd eb-java
```

Next, create an application that you'll deploy using Elastic Beanstalk. We'll create a "Hello World" RESTful web service.

This example uses the [Spring Boot](https://spring.io/projects/spring-boot) framework. This application opens a listener on port 5000. Elastic Beanstalk forwards requests to your application on port 5000 by default.

Create the following files:

This file creates a simple Spring Boot application.

**Example `~/eb-java/src/main/java/com/example/Application.java`**  

```java
package com.example;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

This file creates a mapping that returns a String that we define here.

**Example `~/eb-java/src/main/java/com/example/Controller.java`**  

```java
package com.example;
    
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
    
@RestController
public class Controller {
    
    @GetMapping("/")
    public String index() {
       return "Hello Elastic Beanstalk!";
    }
}
```

This file defines the Maven project configuration.

**Example `~/eb-java/pom.xml`**  

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
     xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.0</version>
  </parent>

  <groupId>com.example</groupId>
  <artifactId>BeanstalkJavaExample</artifactId>
  <version>1.0-SNAPSHOT</version>

  <properties>
    <java.version>21</java.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-rest</artifactId>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>

</project>
```

This properties file overrides the default port to be 5000. This is the default port that Elastic Beanstalk sends traffic to for Java applications.

**Example `~/eb-java/application.properties`**  

```ini
server.port=5000
```

## Step 2: Run your application locally
<a name="java-quickstart-run-local"></a>

Package your application with the following command:

```bash
~/eb-java$ mvn clean package
```

Run your application locally with the following command:

```bash
~/eb-java$ java -jar target/BeanstalkJavaExample-1.0-SNAPSHOT.jar
```

While the application is running, navigate to `http://127.0.0.1:5000/` in your browser. You should see the text “Hello Elastic Beanstalk\!”.

## Step 3: Deploy your Java application with the EB CLI
<a name="java-quickstart-deploy"></a>

Before deploying your Java application to Elastic Beanstalk, let’s clean the build application from your directory and create a [Buildfile](java-se-buildfile.md) and a [Procfile](java-se-procfile.md) to control how the application is built and run on your Elastic Beanstalk environment.

**To prepare and configure for application deployment**

1. Clean the built application.

   ```bash
   ~/eb-java$ mvn clean
   ```

1. Create your `Buildfile`.  
**Example `~/eb-java/Buildfile`**  

   ```yaml
   build: mvn clean package
   ```

   This `Buildfile` specifies the command used to build your application. If you don’t include a `Buildfile` for a Java application, Elastic Beanstalk doesn't attempt to build your application.

1. Create your `Procfile`.  
**Example `~/eb-java/Procfile`**  

   ```yaml
   web: java -jar target/BeanstalkJavaExample-1.0-SNAPSHOT.jar
   ```

   This `Procfile` specifies the command used to run your application. If you don’t include a `Procfile` for a Java application, Elastic Beanstalk assumes there is one JAR file in the root of your source bundle and tries to run it with the `java -jar` command.

 Now that you have set up the configuration files to build and start your application, you're ready to deploy it. 

**To create an environment and deploy your Java application**

1. Initialize your EB CLI repository with the **eb init** command. 

   ```bash
   ~/eb-java$ eb init -p "Corretto 21 running on 64bit Amazon Linux 2023" \
       java-tutorial --region {{us-east-2}}
   Application java-tutorial has been created.
   ```

   This command creates an application named `java-tutorial` and configures your local repository to create environments with the recommended platform version of the *Corretto 21 running on 64bit Amazon Linux 2023* platform branch.

1. (Optional) Run **eb init** again to configure a default key pair so that you can use SSH to connect to the EC2 instance running your application.

   ```bash
   ~/eb-java$ eb init
   Do you want to set up SSH for your instances?
   (y/n): y
   Select a keypair.
   1) my-keypair
   2) [ Create new KeyPair ]
   ```

   Select a key pair if you have one already, or follow the prompts to create one. If you don't see the prompt or need to change your settings later, run **eb init -i**.

1. Create an environment and deploy your application to it with **eb create**. The `--single` option creates a single-instance environment without a load balancer. Elastic Beanstalk automatically builds a zip file for your application and starts it on port 5000.

   ```bash
   ~/eb-java$ eb create java-env --single
   ```

   It takes about five minutes for Elastic Beanstalk to create your environment.
**Note**  
A single-instance environment uses an Elastic IP address. If environment creation fails with the error `The maximum number of addresses has been reached`, release Elastic IP addresses that you don't use, or request a quota increase for Elastic IP addresses. Then terminate the failed environment and create it again.

## Step 4: Run your application on Elastic Beanstalk
<a name="java-quickstart-run-eb-ap"></a>

When the process to create your environment completes, open your website with **eb open**.

```bash
~/eb-java$ eb open
```

Congratulations\! You've deployed a Java application with Elastic Beanstalk\! This opens a browser window using the domain name created for your application.

## Step 5: Clean up
<a name="java-tutorial-cleanup"></a>

You can terminate your environment when you finish working with your application. Elastic Beanstalk terminates all AWS resources associated with your environment.

To terminate your Elastic Beanstalk environment with the EB CLI run the following command.

```bash
~/eb-java$ eb terminate --all
```

The `--all` option terminates the environment and deletes the application, all of its application versions, and the source bundles that the EB CLI uploaded to Amazon S3. It also removes the `.elasticbeanstalk` directory from your project. When prompted, enter the application name to confirm. The command doesn't delete the Elastic Beanstalk Amazon S3 bucket, the Amazon EC2 instance profile, or the service role. You can keep them and reuse them for other environments.

## AWS resources for your application
<a name="java-quickstart-eb-resources"></a>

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
<a name="java-quickstart-next-steps"></a>

After you have an environment running an application, you can deploy a new version of the application or a different application at any time. Deploying a new application version is very quick because it doesn't require provisioning or restarting EC2 instances. You can also explore your new environment using the Elastic Beanstalk console. For detailed steps, see [Explore your environment](GettingStarted.md#GettingStarted.Explore) in the *Getting started* chapter of this guide.

**Try more tutorials**  
If you'd like to try other tutorials with different example applications, see [Sample applications and tutorials](java-getstarted.md).

After you deploy a sample application or two and are ready to start developing and running Java applications locally, see [Setting up your Java development environment](java-development-environment.md). 

## Deploy with the Elastic Beanstalk console
<a name="java-quickstart-console"></a>

You can also use the Elastic Beanstalk console to launch the sample application. For detailed steps, see [Create an example application](GettingStarted.md#GettingStarted.CreateApp) in the *Getting started* chapter of this guide.