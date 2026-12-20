

# Environment manifest (`env.yaml`)

You can include a YAML formatted environment manifest in the root of your application source bundle to configure the environment name, solution stack and [environment links](environment-cfg-links.md) to use when creating your environment.

Elastic Beanstalk applies the manifest only if you create the application version with preprocessing enabled. When you deploy that application version to an existing environment, the manifest replaces the environment's configuration. For details, see [When Elastic Beanstalk applies the manifest](#environment-cfg-manifest-apply).

## Manifest format
<a name="environment-cfg-manifest-format"></a>

This file format includes support for environment groups. To use groups, specify the environment name in the manifest with a \+ symbol at the end. When you create or update the environment, specify the group name with `--group-name` (AWS CLI) or `--env-group-suffix` (EB CLI). For more information on groups, see [Creating and updating groups of Elastic Beanstalk environments](environment-mgmt-compose.md).

The following example manifest defines a web server environment with a link to a worker environment component that it is dependent upon. The manifest uses groups to allow creating multiple environments with the same source bundle:

**`~/myapp/frontend/env.yaml`**

```
AWSConfigurationTemplateVersion: 1.1.0.0
SolutionStack: 64bit Amazon Linux 2015.09 v2.0.6 running Multi-container Docker 1.7.1 (Generic)
OptionSettings:
  aws:elasticbeanstalk:command:
    BatchSize: '30'
    BatchSizeType: Percentage
  aws:elasticbeanstalk:sns:topics:
    Notification Endpoint: me@example.com
  aws:elb:policies:
    ConnectionDrainingEnabled: true
    ConnectionDrainingTimeout: '20'
  aws:elb:loadbalancer:
    CrossZone: true
  aws:elasticbeanstalk:environment:
    ServiceRole: aws-elasticbeanstalk-service-role
  aws:elasticbeanstalk:application:
    Application Healthcheck URL: /
  aws:elasticbeanstalk:healthreporting:system:
    SystemType: enhanced
  aws:autoscaling:launchconfiguration:
    IamInstanceProfile: aws-elasticbeanstalk-ec2-role
    InstanceType: t3.micro
    EC2KeyName: workstation-uswest2
  aws:autoscaling:updatepolicy:rollingupdate:
    RollingUpdateType: Health
    RollingUpdateEnabled: true
Tags:
  Cost Center: WebApp Dev
CName: front-A08G28LG+
EnvironmentName: front+
EnvironmentLinks:
  "WORKERQUEUE" : "worker+"
```

The following keys are supported.
+ **AWSConfigurationTemplateVersion** (required) – The configuration template version (1.1.0.0).

  ```
  AWSConfigurationTemplateVersion: 1.1.0.0
  ```
+ **Platform** – The Amazon Resource Name (ARN) of the environment's platform version. You can specify the platform by ARN or solution stack name.

  ```
  Platform:
    PlatformArn: {{arn:aws:elasticbeanstalk:us-east-2::platform/Java 8 running on 64bit Amazon Linux/2.5.0}}
  ```
+ **SolutionStack** – The full name of the [solution stack](concepts.platforms.md) used to create the environment.

  ```
  SolutionStack: {{64bit Amazon Linux 2017.03 v2.5.0 running Java 8}}
  ```
+ **OptionSettings** – [Configuration option](command-options.md) settings to apply to the environment. For example, the following entry sets the instance type to t3.micro.

  ```
  OptionSettings:
    aws:autoscaling:launchconfiguration:
      InstanceType: t3.micro
  ```
+ **Tags** – Up to 47 tags to apply to resources created within the environment.

  ```
  Tags:
    Cost Center: WebApp Dev
  ```
+ **EnvironmentTier** – The type of environment to create. For a web server environment, you can exclude this section (web server is the default). For a worker environment, use the following.

  ```
  EnvironmentTier:
    Name: Worker
    Type: SQS/HTTP
  ```
+ **CName** – The CNAME for the environment. Include a \+ character at the end of the name to enable groups.

  ```
  CName: {{front-A08G28LG}}+
  ```
+ **EnvironmentName** – The name of the environment to create. Include a \+ character at the end of the name to enable groups.

  ```
  EnvironmentName: {{front}}+
  ```

  With groups enabled, you must specify a group name when you create the environments. Elastic Beanstalk appends the group name to the environment name with a hyphen. For example, with the environment name `front+` and the group name `dev`, Elastic Beanstalk will create the environment with the name `front-dev`.
+ **EnvironmentLinks** – A map of variable names and environment names of dependencies. The following example makes the `worker+` environment a dependency and tells Elastic Beanstalk to save the link information to a variable named `WORKERQUEUE`.

  ```
  EnvironmentLinks:
    "{{WORKERQUEUE}}" : "{{worker}}+"
  ```

  The value of the link variable varies depending on the type of the linked environment. For a web server environment, the link is the environment's CNAME. For a worker environment, the link is the name of the environment's Amazon Simple Queue Service (Amazon SQS) queue.

The **CName**, **EnvironmentName** and **EnvironmentLinks** keys can be used to create [environment groups](environment-mgmt-compose.md) and [links to other environments](environment-cfg-links.md). These features are currently supported when using the EB CLI, AWS CLI or an SDK.

## When Elastic Beanstalk applies the manifest
<a name="environment-cfg-manifest-apply"></a>

Elastic Beanstalk reads the manifest when you create the application version, and only if preprocessing is enabled:
+ If you use the AWS CLI or the API, use the `--process` option of `aws elasticbeanstalk create-application-version`, or set `Process` to `true` in the `CreateApplicationVersion` API.
+ If you use the EB CLI, the **eb create**, **eb deploy**, and **eb appversion** commands enable preprocessing automatically when an `env.yaml` file is in the directory that you run them from. If you deploy a source bundle that you build separately, for example with the `deploy` `artifact` setting, the EB CLI doesn't look for a manifest inside the bundle. Use the `--process` option instead.

After that, Elastic Beanstalk applies the manifest each time you create or update an environment with that application version. If preprocessing wasn't enabled, Elastic Beanstalk doesn't apply the manifest and reports a warning event about `env.yaml` when you deploy the application version.

**Important**  
When you deploy an application version with a manifest to an existing environment, the manifest replaces the environment's configuration, like applying a saved configuration:  
Configuration options that you set directly on the environment, with the Elastic Beanstalk console, the EB CLI, or the API, revert to their default values if the manifest doesn't specify them. Options that [configuration files](ebextensions.md) in the source bundle set still apply. For example, if the environment is a single-instance environment and the manifest doesn't set `EnvironmentType` in the `aws:elasticbeanstalk:environment` namespace, the update changes it to a load-balanced environment.
Values in the manifest replace values that you set directly on the environment.
A `Platform` or `SolutionStack` value in the manifest changes the environment's platform version.
An environment in a VPC must keep its VPC settings. If the manifest doesn't specify the options in the `aws:ec2:vpc` namespace, Elastic Beanstalk rejects the update.
To keep a manifest for an existing environment, start from the environment's full configuration. Run **eb config save** (see [**eb config**](eb3-config.md)), copy the contents of the saved configuration file into `env.yaml`, and edit it there. The next deployment of the manifest overwrites changes that you make to the environment in other ways.