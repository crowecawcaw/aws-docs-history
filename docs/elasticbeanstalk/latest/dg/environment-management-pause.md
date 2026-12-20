

# Pausing and resuming Elastic Beanstalk environments

When you **pause** an AWS Elastic Beanstalk environment, Elastic Beanstalk scales its Auto Scaling group to zero instances. The environment keeps its name, ID, URL, configuration, application version history, and any attached resources. As a result, you stop paying for the environment's Amazon EC2 instances without terminating the environment or rebuilding it later.

Pausing is useful for development and test environments that sit idle outside working hours.

A paused environment reports a health status of **Paused** in the Elastic Beanstalk console. Because the environment has no instances, it doesn't serve requests while it's paused. The console shows this status only when the environment's minimum and maximum instance counts are both 0 and its Auto Scaling group has scaled to zero instances. If the Auto Scaling group scales to zero outside of Elastic Beanstalk, for example directly in Amazon EC2 Auto Scaling, the console shows the environment's actual health instead.

The Elastic Beanstalk console displays this status. However, Elastic Beanstalk has no corresponding environment state. The health that the [DescribeEnvironments](https://docs.aws.amazon.com/elasticbeanstalk/latest/api/API_DescribeEnvironments.html) operation returns for a paused environment depends on which health reporting system the environment uses. Because a paused environment has no instances to report health, an environment that uses enhanced health reporting returns a `Health` of `Grey` and a `HealthStatus` of `No Data`. An environment that uses basic health reporting returns a `Health` of `Red`.

**Note**  
Pausing doesn't stop charges for resources that exist independently of the environment's instances, such as a load balancer, an Elastic IP address that a single-instance environment keeps allocated, a coupled Amazon RDS database instance, or stored application versions and CloudWatch data. To stop the charges that pausing leaves in place, terminate the environment, which also deletes the AWS resources that Elastic Beanstalk created for it. Terminating doesn't delete your application versions or a retained database. It also keeps your CloudWatch Logs logs, unless log streaming is configured to delete them when the environment terminates. For more information, see [Terminate an Elastic Beanstalk environment](using-features.terminating.md).

You can pause both load-balanced and single-instance environments. In either case, Elastic Beanstalk scales the environment to zero instances while it's paused. The two types differ when you resume: a load-balanced environment resumes with the capacity you choose, while a single-instance environment always resumes with exactly one instance.

## Pausing an environment
<a name="environment-management-pause-pausing"></a>

**To pause an environment (console)**

1. Open the [Elastic Beanstalk console](https://console.aws.amazon.com/elasticbeanstalk), and in the **Regions** list, select your AWS Region.

1. In the navigation pane, choose **Environments**, and then choose the name of your environment from the list.

1. Choose **Actions**, and then choose **Pause environment**.

1. If the environment has scheduled scaling actions that aren't already suspended, the dialog box shows **Suspend scheduled scaling actions**, selected by default. A scheduled action that sets a nonzero capacity might launch instances again while the environment is paused.

1. Choose **Pause**.

You can also pause an environment from the **Environments** list or from an application's list of environments. Select the environment, choose **Actions**, and then choose **Pause environment**.

Managed platform updates stay on while an environment is paused. Elastic Beanstalk applies them during the maintenance window even when the environment has no instances, so the environment resumes on the latest platform version. For more information, see [Managed platform updates](environment-platform-update-managed.md).

To pause an environment with the Elastic Beanstalk API, use the [UpdateEnvironment](https://docs.aws.amazon.com/elasticbeanstalk/latest/api/API_UpdateEnvironment.html) operation with the AWS CLI or the AWS SDK to set the minimum and maximum instance counts to zero.

```bash
$ aws elasticbeanstalk update-environment --environment-id e-{{vdnftxubwq}} \
  --option-settings Namespace=aws:autoscaling:asg,OptionName=MinSize,Value=0 \
                    Namespace=aws:autoscaling:asg,OptionName=MaxSize,Value=0
```

Pausing with the API changes only the instance counts. If the environment has scheduled scaling actions, set `Suspend` to `true` for each one in the `aws:autoscaling:scheduledaction` namespace, or they can launch instances again while the environment is paused. For more information, see [aws:autoscaling:scheduledaction](command-options-general.md#command-options-general-autoscalingscheduledaction).

## Resuming an environment
<a name="environment-management-pause-resuming"></a>

To resume an environment, set its minimum and maximum instance counts back to nonzero values. For a load-balanced environment that you paused in the Elastic Beanstalk console, the console saves your instance counts and suggests them when you resume. If you resume in a different browser, or the console didn't save the counts, enter them yourself. If the environment's minimum was 0, the console saves a minimum of 1.

A single-instance environment always resumes with exactly one instance. The console doesn't offer a capacity choice for it.

**To resume an environment (console)**

1. Open the [Elastic Beanstalk console](https://console.aws.amazon.com/elasticbeanstalk), and in the **Regions** list, select your AWS Region.

1. In the navigation pane, choose **Environments**, and then choose the name of your environment from the list.

1. Choose **Actions**, and then choose **Resume environment**.

1. For a load-balanced environment, review the capacity that the environment resumes with. To change it, expand **Change capacity** and enter the minimum and maximum instance counts. If the console has no saved capacity, enter both values.

1. (Optional) Review the following options. Depending on the environment, the dialog box shows both options, one of them, or neither.
   + **Turn managed platform updates back on** – Appears only if managed platform updates are off for the environment, for example an environment that was paused when pausing still turned off managed platform updates. This option is selected by default only if pausing the environment from this browser turned them off.
   + **Turn suspended scheduled scaling actions back on** – Appears if the environment has suspended scheduled scaling actions. This option is selected by default only if you paused the environment from this browser.

1. Choose **Resume**.

You can also resume an environment from the **Environments** list or from an application's list of environments. Select the environment, choose **Actions**, and then choose **Resume environment**.

While instances launch after you resume an environment, the Elastic Beanstalk console reports a health status of **Resuming**. Health checks can fail for several minutes while the new instances start. To see the causes, choose the health issues link next to the status. The console shows the environment's actual health after the environment becomes healthy, or after about 10 minutes. During this time, the [DescribeEnvironments](https://docs.aws.amazon.com/elasticbeanstalk/latest/api/API_DescribeEnvironments.html) operation can return a `HealthStatus` of `Severe` or a `Health` of `Red`. The console shows the **Resuming** status only in the browser tab where you resumed the environment. If you resume the environment with the API or the AWS CLI, or view it in another browser tab, the console doesn't show this status.

To resume an environment with the Elastic Beanstalk API, use the [UpdateEnvironment](https://docs.aws.amazon.com/elasticbeanstalk/latest/api/API_UpdateEnvironment.html) operation to set the minimum and maximum instance counts back to the values you want.

```bash
$ aws elasticbeanstalk update-environment --environment-id e-{{vdnftxubwq}} \
  --option-settings Namespace=aws:autoscaling:asg,OptionName=MinSize,Value={{1}} \
                    Namespace=aws:autoscaling:asg,OptionName=MaxSize,Value={{4}}
```

This example applies to a load-balanced environment. A single-instance environment always resumes with one instance, so set both `MinSize` and `MaxSize` to `1`. Elastic Beanstalk overrides any other nonzero value you set for a single-instance environment.