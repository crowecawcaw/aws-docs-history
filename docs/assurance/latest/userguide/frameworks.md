

# Frameworks

AWS Assurance includes a catalog of managed compliance frameworks. Enable the frameworks that your projects require. Each framework defines a set of controls. AWS Assurance evaluates your readiness against them by scanning your AWS resources and reviewing the evidence that you provide.

## Managed and custom frameworks
<a name="frameworks-managed-and-custom"></a>

AWS Assurance supports two types of framework.

 **Managed frameworks** (`MANAGED`)  
 AWS builds and maintains these frameworks. They are available in every environment, and you can’t change them. The name of a managed framework starts with `AWS:`, for example `AWS:PCI-DSS`. For the list of managed frameworks, see [Available frameworks](#available-frameworks).

 **Custom frameworks** (`CUSTOM`)  
You create these frameworks in an environment, and only that environment can use them. You choose the name, version, title, and description, and you author every control group, control, and requirement. For more information, see [Custom frameworks and controls](custom-frameworks.md).

After you enable either type of framework in a project, AWS Assurance treats it the same way. It assesses the framework in the assessment mode that you choose (**Daily** or **Continuous**), creates remediation tasks, and calculates a compliance readiness score.

## Available frameworks
<a name="available-frameworks"></a>

The following table lists the managed frameworks available in AWS Assurance. AWS maintains the managed frameworks and adds new versions as they become available, so this list grows over time. In the AWS CLI and API, use the values in the **API name** and **API version** columns for the framework and the framework version.


| Framework | Version | API name | API version | 
| --- | --- | --- | --- | 
| NIST SP 800-53 | R5 |  `AWS:NIST-SP-800-53`  |  `R5`  | 
| NIST SP 800-171 | R2 |  `AWS:NIST-SP-800-171`  |  `R2`  | 
| NIST CSF | 1.1 |  `AWS:NIST-CSF`  |  `1.1`  | 
| NIST CSF | 2.0 |  `AWS:NIST-CSF`  |  `2.0`  | 
| PCI DSS | v4.0 |  `AWS:PCI-DSS`  |  `4`  | 
| SOC 2 (SSAE-18) | Oct-2023 |  `AWS:SSAE-18-SOC-2`  |  `Oct-2023`  | 
| CIS Critical Security Controls | 7.1 |  `AWS:CIS-Security-Controls`  |  `7.1`  | 
| CIS Critical Security Controls | 8 |  `AWS:CIS-Security-Controls`  |  `8`  | 
| CIS Critical Security Controls | 8.1 |  `AWS:CIS-Security-Controls`  |  `8.1`  | 
| CIS AWS Foundations Benchmark | 1.2 |  `AWS:CIS-AWS-Benchmark`  |  `1.2`  | 
| CIS AWS Foundations Benchmark | 1.3 |  `AWS:CIS-AWS-Benchmark`  |  `1.3`  | 
| CIS AWS Foundations Benchmark | 1.4 |  `AWS:CIS-AWS-Benchmark`  |  `1.4`  | 
| CIS AWS Foundations Benchmark | 3.0 |  `AWS:CIS-AWS-Benchmark`  |  `3.0`  | 
| FedRAMP Moderate | R4 |  `AWS:FedRAMP-Moderate`  |  `R4`  | 
| FedRAMP Moderate | R5 |  `AWS:FedRAMP-Moderate`  |  `R5`  | 
| FedRAMP High | R5 |  `AWS:FedRAMP-High`  |  `R5`  | 
| CCCS Medium Cloud Control | May-2019 |  `AWS:CCCS-Medium-Cloud-Control`  |  `May-2019`  | 
| CRI Profile | 2.2 |  `AWS:CRI`  |  `2.2`  | 

To list the managed frameworks with their names and versions, call `ListFrameworks` with the type `MANAGED`.

## Enabling and disabling frameworks
<a name="enabling-frameworks"></a>

You can enable a framework for any project in your environment. When you enable a framework, you choose an assessment mode that determines when AWS Assurance assesses it. The default mode is Daily. For the available modes, see [Choosing an assessment mode](#choosing-an-assessment-mode). You can also choose frameworks when you create a project.

To enable a framework, follow these steps:

1. Open the project in the AWS Assurance off-console web application.

1. In the navigation pane, choose **Compliance Readiness**, and then choose the **Frameworks** tab.

1. On the **Available** tab, find the framework that you want to enable.

1. To enable the framework in Daily mode, choose **Enable**. To choose the mode, open the menu next to **Enable**, and then choose **Daily** or **Continuous**.

You can also enable a framework with the AWS CLI or the AWS Assurance API. Run the `enable-framework` command and include the `--assessment-mode` parameter, set to `SCHEDULED` or `CONTINUOUS`. If you omit the parameter, AWS Assurance uses the default mode, `SCHEDULED`. The corresponding API operation is `EnableFramework`, and the parameter is `assessmentMode`.

The following AWS CLI command enables NIST CSF 2.0 in Continuous mode:

```bash
aws assurance enable-framework \
    --environment-arn arn:aws:assurance:us-east-1:111122223333:environment/a1b2c3d4-5678-90ab-cdef-EXAMPLE33333 \
    --project payments-prod \
    --framework AWS:NIST-CSF \
    --framework-version 2.0 \
    --assessment-mode CONTINUOUS
```

To disable a framework, follow these steps:

1. Open the project in the web application.

1. In the navigation pane, choose **Compliance Readiness**, and then choose the **Frameworks** tab.

1. On the **Enabled** tab, open the actions menu for the framework, and then choose **Disable framework**.

**Important**  
Disabling a framework stops its assessments, so it no longer adds to your usage. After any running assessment of the framework finishes, AWS Assurance deletes the project’s assessments, tasks, comments, annotations, and not applicable marks for that framework version. The evidence in the project isn’t deleted. Until AWS Assurance finishes deleting this data, you can’t enable the framework in the project again. If you enable it later, the framework starts without assessment results.

If a control doesn’t apply to your project, you don’t need to disable the framework. Mark the control as not applicable instead. For more information, see [Marking controls as not applicable](control-applicability.md).

### Choosing an assessment mode
<a name="choosing-an-assessment-mode"></a>

When you enable a framework, you choose when AWS Assurance assesses it. You set the assessment mode for each framework in each project, so a single project can run one framework in Daily mode and another in Continuous mode.

AWS Assurance supports the following assessment modes:

Daily (`SCHEDULED` in the API)  
The default mode. AWS Assurance assesses the framework once a day. For more information, see [Automatic daily assessments](assessments.md#assessments-automatic-daily).

Continuous (`CONTINUOUS` in the API)  
AWS Assurance assesses when it detects a change, instead of once a day. A change to an in-scope resource reassesses the Automated scan and Hybrid controls that evaluate the resource. A change to the evidence linked to any control reassesses that control. Continuous mode doesn’t run a daily assessment, so other changes, such as a change to a task’s status, aren’t picked up until you run an assessment. For more information, see [Continuous assessments](assessments.md#assessments-continuous).

Use Continuous mode when you want your readiness to reflect changes as they happen. Use Daily mode when a once-a-day snapshot is enough. Each assessment uses Assurance Processing Units (APUs), so your usage depends on the mode and on how often your resources and evidence change. For more information, see [Pricing](what-is-service.md#what-is-pricing).

To change a framework’s mode in the web application, open the actions menu for the enabled framework on the **Frameworks** tab, and then choose the new mode under **Assessment schedule**. When you switch to Continuous mode, AWS Assurance stops running the daily assessment for that framework. With the API, call `EnableFramework` with the new `assessmentMode`. AWS Assurance updates the existing enablement instead of creating a second one. The change can take up to 5 minutes to take effect.

For the framework and assessment terms used here, see [Core concepts](concepts.md#concepts-core).

## Framework versions
<a name="framework-versions"></a>

Some managed frameworks have more than one version. You can enable several versions of the same framework in a project. AWS Assurance assesses each version separately, with its own readiness score and tasks, and each enabled version adds to your usage.

Earlier versions keep working after a newer version is released. To move a project to a newer version, enable the new version, and then disable the earlier one. Disabling the earlier version deletes its assessment results and tasks in the project, so export any reports that you need first. For more information, see [Assessment reports in AWS Assurance](assessment-reports.md).