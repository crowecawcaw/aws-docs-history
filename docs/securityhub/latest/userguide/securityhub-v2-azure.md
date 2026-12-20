

# Integrating Security Hub with Microsoft Azure

**Note**  
The Microsoft Azure integration is part of the Security Hub Essentials plan. If the Essentials plan isn't enabled for your account in the Region, you can't create an Azure connector in Security Hub. You can still create an Azure integration directly in Security Hub CSPM or Amazon Inspector.

To monitor your Microsoft Azure resources, you can integrate Microsoft Azure with AWS Security Hub. Security Hub then automatically enables posture management and vulnerability management for your Azure environment and generates findings and other data about your environment. You do not need to turn on any Azure security services—all functionality is performed by AWS. More specifically, the service provides you with the following:

**CIS Microsoft Azure Foundations Benchmark v4.0 and Azure Foundational Best Practices**  
Automated compliance checks against the CIS Azure v4.0 standard and the Azure Foundational Best Practices standard. These standards cover identity, networking, storage, logging, and database controls.

**Vulnerability management**  
Amazon Inspector automatically scans your Azure VMs, Function Apps, and Azure Container Registry (ACR) container images for software vulnerabilities through the service-linked connector.  
VM scanning requires Amazon EC2 Systems Manager to be configured in the same Region. For setup details, see the Amazon Inspector documentation for Azure integration.

**Exposure correlation**  
Automated detection of exposed Azure resources based on network reachability, public access, and misconfiguration combinations.

**Microsoft Defender for Cloud threat detection alerts**  
If you configure Azure Defender continuous export to the Event Hub, Security Hub ingests Defender for Cloud threat detection alerts and maps them to Open Cybersecurity Schema Framework (OCSF) format. These appear alongside your posture management and vulnerability findings in the Security Hub console.

**Asset inventory**  
A complete inventory of your Azure resources discovered through the integration, visible in the Security Hub console alongside your AWS resources.

**OCSF format**  
Security Hub generates all findings in the Open Cybersecurity Schema Framework (OCSF) format, providing a consistent schema across AWS and Azure findings.

To create the integration, you connect your Azure environment to Security Hub through the following process:

1. You configure your Azure environment with an application registration, federated identity credentials, Azure role assignments, and Event Hub infrastructure.

1. By using the Security Hub console, you create a connector for the integration. You specify your Azure tenant ID, application client ID, monitoring scope, and Event Hub region.

1. Security Hub creates the necessary service-linked roles and resources in your AWS account.

1. AWS Config collects resource configuration data from your Azure environment.

   AWS Config is used internally to collect resource configuration data. Unlike AWS posture management, where you must explicitly enable AWS Config and pay for recording, Azure posture management handles AWS Config automatically. You do not need to enable AWS Config separately, configure a recorder, or pay separately for AWS Config usage. These costs are included in the price of the Security Hub Essentials plan.

1. Security Hub begins receiving resource configuration data and Activity Log events from your Azure environment.

1. Security Hub generates posture management and vulnerability findings about your Azure environment.

## How AWS Config is used
<a name="securityhub-v2-azure-config"></a>

AWS Config is used internally to collect resource configuration data and detect changes in your Azure environment. The connector handles this automatically. You do not need to enable AWS Config separately, configure a recorder, or pay for AWS Config usage. These costs are included in the price of the Security Hub Essentials plan for Azure resources.

## Additional information
<a name="securityhub-v2-azure-additional-info"></a>

When you create the integration, Security Hub also creates corresponding service-linked integrations in Security Hub CSPM and Amazon Inspector automatically. These service-linked integrations ensure that the scope of your CSPM checks and your Inspector vulnerability scans match the scope that you define in Security Hub. If you want to change the scope, you have to make the changes in the Security Hub. You cannot modify a service-linked integration directly in Security Hub CSPM or Inspector.

You can also create an Azure integration directly in Security Hub CSPM and specify independent scope settings. The CSPM integration then operates independently from the Security Hub integration and can have different Azure Subscription and Azure Region scope.

If you disable the Essentials plan in the Region where you created the connector, Security Hub deletes the connector, the service-linked integrations it created in Security Hub CSPM and Amazon Inspector, and the associated service-linked configuration recorders. Integrations that you created directly in Security Hub CSPM or Amazon Inspector aren't affected.

For information about estimating and calculating costs for integrating Security Hub with Azure, see [AWS Security Hub pricing](https://aws.amazon.com/security-hub/pricing/).

**Topics**
+ [How AWS Config is used](#securityhub-v2-azure-config)
+ [Additional information](#securityhub-v2-azure-additional-info)
+ [Prerequisites](securityhub-v2-azure-prereqs.md)
+ [Configuring Azure](securityhub-v2-azure-setup-azure.md)
+ [Configuring Security Hub](securityhub-v2-azure-setup-securityhub-v2.md)
+ [Deleting an Azure connector](securityhub-v2-azure-delete.md)