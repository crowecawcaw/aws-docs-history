

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# Use AWS assistant on the Amazon EKS console

Amazon Elastic Kubernetes Service (EKS) integrates with the AWS assistant to provide AI-powered troubleshooting directly in the AWS Management Console. This integration helps you quickly investigate and resolve cluster, control plane, node, and workload issues with AI assistance from the AWS assistant.

## How it works
<a name="_how_it_works"></a>

The Amazon EKS console displays **Inspect with AWS assistant ** buttons contextually alongside errors or issues throughout the console. When you click this button, the AWS assistant automatically analyzes the issue and opens a chat panel on the right side of the console with investigation results, root cause analysis, and suggested mitigation steps.

The integration appears in the following locations within the Amazon EKS console:
+  **Cluster health** – Investigate cluster health issues and status messages in the Cluster health tab of the Cluster monitoring page
+  **Control plane** – Troubleshoot control plane component errors and warnings in the Control plane monitoring tab of the Cluster monitoring page
+  **Cluster insights** – Analyze potential upgrade blockers, compatibility issues, and other insight findings in the Cluster insights tab of the Cluster monitoring page
+  **Node health** – Investigate node-level issues affecting cluster capacity in the Node health issues tab of the Cluster monitoring page
+  **Workloads** – Analyze Kubernetes events on pods indicating failures or issues

## Using AWS assistant for troubleshooting
<a name="using-amazon-q-for-troubleshooting"></a>

 **To investigate an issue with the AWS assistant ** 

1. Open the [Amazon EKS console](https://console.aws.amazon.com/eks/home#/clusters).

1. Choose the name of the cluster to investigate.

1. When you encounter an error message or issue indicator, look for the **Inspect with AWS assistant ** button. The button appears contextually next to the issue or in the error status details view.

1. Choose **Inspect with AWS assistant **.

1. The AWS assistant automatically investigates the issue and displays the analysis in a chat panel on the right side of the console.

1. Review the investigation results, including root cause analysis and suggested mitigation steps.

1. You can continue the conversation by asking the AWS assistant follow-up questions about the issue.

 **Note** The AWS assistant integration only appears when there is an error, warning, or issue requiring investigation. It does not appear when resources are healthy.

## Considerations
<a name="_considerations"></a>

Consider the following when using the AWS assistant with Amazon EKS:
+  **Read-only operations** - The AWS assistant integration performs only read operations on your cluster resources. It does not make any mutating or write actions to your cluster configuration or workloads.
+  **Cross-region processing** - The AWS assistant may process data across AWS regions to provide AI-powered analysis. For more information about cross-region processing, see [Cross-Region processing in AWS assistant](https://docs.aws.amazon.com/assistant/latest/userguide/cross-region-processing.html) in the * AWS assistant User Guide*.
+  ** AWS Management Console only** - This integration is available only through the AWS Management Console. It is not available through the AWS CLI, AWS APIs, or infrastructure as code tools.

## Learn more
<a name="_learn_more"></a>

For more information about using the AWS assistant, see [Using AWS assistant](https://docs.aws.amazon.com/assistant/latest/userguide/using-assistant.html) in the * AWS assistant User Guide*.