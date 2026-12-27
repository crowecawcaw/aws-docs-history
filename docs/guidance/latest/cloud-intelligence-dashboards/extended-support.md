

# Extended Support - Cost Projection

## Introduction
<a name="introduction"></a>

When a major engine or Kubernetes version reaches the end of standard support, you can keep running it with Extended Support for an additional fee, or upgrade. The Extended Support Cost Projection Dashboard helps you plan these upgrades. It shows which resources reach Extended Support in the next 3, 6, and 12 months and beyond, and estimates what Extended Support would cost each month based on the last 30 days of usage.

The dashboard covers:
+ Amazon RDS and Amazon Aurora databases. See [Amazon RDS Extended Support](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support.html).
+ Amazon EKS clusters. See [Amazon EKS Extended Support](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html#extended-support-faqs).
+ Amazon OpenSearch Service domains that run Elasticsearch or OpenSearch. See [Amazon OpenSearch Service Extended Support](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html#standard-support-extended-suppport).
+ Amazon ElastiCache clusters. See [Amazon ElastiCache Extended Support](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/extended-support.html).
+ Amazon DocumentDB instance-based clusters. See [Amazon DocumentDB Extended Support](https://docs.aws.amazon.com/documentdb/latest/devguide/extended-support.html) and the [engine version support dates](https://docs.aws.amazon.com/documentdb/latest/devguide/docdb-version-support-dates.html).

Explore the [demo dashboard with synthetic data](https://cid.workshops.aws.dev/demo?dashboard=extended-support-cost-projection&sheet=default) to see each tab in action.

Key capabilities:

**Example**  

------
#### [ RDS ]
See which Amazon RDS and Aurora databases reach Extended Support and what it will cost.  
+ Extended Support dates by engine version: start of year 1-2 pricing, start of year 3 pricing, and end of Extended Support
+ Databases reaching Extended Support in less than 3 months, in 3 to 6 months, in 6 to 12 months, and in more than 12 months, with their estimated cost
+ Estimated monthly cost for year 1, year 2, and year 3
+ vCPU or ACU hours of usage and their timeline, grouped by tag, account, engine, or engine version
+ Estimated cost breakdown down to the database instance  
![The RDS tab showing the Extended Support dates by engine version, the databases reaching Extended Support and their estimated cost by time window, and the estimated monthly cost for years 1, 2, and 3.](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/images/dashboards/extended-support-rds.png)

------
#### [ EKS ]
See which Amazon EKS clusters run a Kubernetes version in or near Extended Support.  
+ Start and end of Extended Support and the estimated cost by Kubernetes version
+ Clusters reaching Extended Support by time window, with their estimated cost
+ Estimated monthly cost
+ Hours of usage and their timeline, grouped by tag, account, or cluster version
+ Estimated cost breakdown down to the cluster

  You can choose which clusters enter Extended Support and which are upgraded automatically with the [cluster upgrade policy](https://docs.aws.amazon.com/eks/latest/userguide/view-upgrade-policy.html).  
![The EKS tab showing the Extended Support dates and estimated cost by Kubernetes version, the clusters reaching Extended Support by time window, and the estimated monthly cost.](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/images/dashboards/extended-support-eks.png)

------
#### [ OpenSearch ]
See which Amazon OpenSearch Service domains run an Elasticsearch or OpenSearch version in or near Extended Support. Only versions with announced Extended Support dates are shown.  
+ Start and end of Extended Support and the estimated cost by engine version
+ Domains reaching Extended Support by time window, with their estimated cost
+ Estimated monthly cost
+ Hours of usage and their timeline, grouped by tag, account, or engine version
+ Estimated cost breakdown down to the domain  
![The OpenSearch tab showing the Extended Support dates and estimated cost by Elasticsearch and OpenSearch version, the domains reaching Extended Support by time window, and the estimated monthly cost.](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/images/dashboards/extended-support-opensearch.png)

------
#### [ ElastiCache ]
See which Amazon ElastiCache clusters run an engine version in or near Extended Support. Only versions with announced Extended Support dates are shown.  
+ Start and end of Extended Support and the current pricing period by engine version
+ Clusters reaching Extended Support by time window, with their estimated cost
+ Estimated monthly cost for year 1, year 2, and year 3
+ Hours of usage and their timeline, grouped by tag, account, or engine version
+ Estimated cost breakdown down to the cluster  
![The ElastiCache tab showing the Extended Support dates by engine version, the clusters reaching Extended Support by time window, and the estimated monthly cost for years 1, 2, and 3.](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/images/dashboards/extended-support-elasticache.png)

------
#### [ DocumentDB ]
See which Amazon DocumentDB instances run an engine version in Extended Support. Only versions with announced Extended Support dates are shown. Elastic clusters are left out because Extended Support doesn’t apply to them.  
+ Start and end of Extended Support and the current pricing period by engine version
+ Instances reaching Extended Support by time window, with their estimated cost
+ Estimated monthly cost for year 1, year 2, and year 3, at 80% (years 1 and 2) and 160% (year 3) of the standard On-Demand instance rate
+ Hours of usage and their timeline, grouped by tag, account, or engine version
+ Estimated cost breakdown down to the instance  
![The DocumentDB tab showing the Extended Support dates for version 3.6, the instances reaching Extended Support by time window, and the estimated monthly cost for years 1, 2, and 3.](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/images/dashboards/extended-support-documentdb.png)

------

All tabs share the filter controls for environment tag, payer account, linked account, and engine or cluster version. The RDS tab also has an **Engine** filter. Use **Group By** to change the grouping of the usage charts, and select an item in **Hours of Usage** to focus the tab on it.

## Prerequisites
<a name="prerequisites"></a>

1. Deploy the [Foundational dashboards (CUDOS, CID, KPI)](deployment-in-global-regions.md). The dashboard uses your cost and usage data to estimate Extended Support costs.

1. Deploy or update the [Data Collection Lab](data-collection.md) to version 3.14.13 or later, and turn on the Inventory module. Each tab needs its inventory object: `RdsDbInstances` and `RdsDbClusters` for RDS, `EKSClusters` for EKS, `OpensearchDomains` for OpenSearch, `ElasticacheClusters` for ElastiCache, and `DocdbInstances` for DocumentDB.

## Deployment
<a name="deployment"></a>

**Example**  

------
#### [ CloudFormation ]
 **Prerequisite**: To install this dashboard using CloudFormation, you need to install Foundational Dashboards CFN with version v4.0.0 or above as described [here](deployment-in-global-regions.md#deployment-in-global-region-deploy-dashboard) 

1. Log in to your **Data Collection** Account.

1. Click the Launch Stack button below to open the **pre-populated stack template** in your CloudFormation.

    [![Launch Stack button](https://docs.aws.amazon.com/guidance/latest/cloud-intelligence-dashboards/images/LaunchStack.svg)](https://console.aws.amazon.com/cloudformation/home#/stacks/create/review?templateURL=https://aws-managed-cost-intelligence-dashboards.s3.amazonaws.com/cfn/cid-plugin.yml&stackName=Extended-Support-Cost-Projection&param_DashboardId=extended-support-cost-projection&param_RequiresDataCollection=yes) 

1. You can change **Stack name** for your template if you wish.

1. Leave **Parameters** values as they are.

1. Review the configuration and click **Create stack**.

1. You will see the stack will start in **CREATE\_IN\_PROGRESS**. Once complete, the stack will show **CREATE\_COMPLETE** 

1. You can check the stack output for dashboard URLs.
**Note**  
 **Troubleshooting:** If you see error "No export named cid-CidExecArn found" during stack deployment, make sure you have completed prerequisite steps.

------
#### [ Command Line ]
An alternative method to install dashboards is the [cid-cmd](https://github.com/aws-solutions-library-samples/cloud-intelligence-dashboards-framework/blob/main/CID-CMD.md#command-line-tool-cid-cmd) tool.  

1. Log in to your **Data Collection** Account.

1. Open up a command-line interface with permissions to run API requests in your AWS account. We recommend using [CloudShell](https://console.aws.amazon.com/cloudshell).

1. In your command-line interface run the following command to download and install the CID CLI tool:

   ```bash
    pip3 install --upgrade cid-cmd
   ```

1. In your command-line interface run the following command to deploy the dashboard:

   ```bash
    cid-cmd deploy --dashboard-id extended-support-cost-projection
   ```

   Follow the instructions of the deployment wizard. More info about command line options are in the [Readme](https://github.com/aws-solutions-library-samples/cloud-intelligence-dashboards-framework/blob/main/CID-CMD.md#command-line-tool-cid-cmd) or `cid-cmd --help`.

------

## Update
<a name="update"></a>

Updating the CloudFormation stack doesn’t update the dashboard. When a new version of the dashboard is released, update it by running the following command in your command-line interface:

```bash
cid-cmd update --dashboard-id extended-support-cost-projection
```

**Note**  
When you update the dashboard to v5.4.0 or later, which adds the Amazon DocumentDB sheet, first update your Data Collection stack to version 3.14.13 or later, which adds Amazon DocumentDB instances to the Inventory module and the permissions to read them in your linked accounts. Then run the update with `--force` and `--recursive` to create the new Amazon DocumentDB view and dataset:  

```bash
cid-cmd update --dashboard-id extended-support-cost-projection --force --recursive
```

## Authors
<a name="authors"></a>
+ Julio Chaves, Technical Account Manager
+ Iakov Gan, Ex-Amazonian
+ Yuriy Prykhodko, Principal Technical Account Manager

## Feedback & Support
<a name="extended-support-feedback-support"></a>

Follow [Feedback & Support](feedback-support.md) guide

**Note**  
These dashboards and their content: (a) are for informational purposes only, (b) represent current AWS product offerings and practices, which are subject to change without notice, and (c) does not create any commitments or assurances from AWS and its affiliates, suppliers or licensors. AWS content, products or services are provided "as is" without warranties, representations, or conditions of any kind, whether express or implied. The responsibilities and liabilities of AWS to its customers are controlled by AWS agreements, and this document is not part of, nor does it modify, any agreement between AWS and its customers.