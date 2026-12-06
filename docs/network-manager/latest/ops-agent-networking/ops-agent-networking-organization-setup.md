

# Setting up AWS Ops Agent for networking across an AWS Organization

You can scope an Agent Space by organizational unit (OU) instead of by individual account. The scope stays current as accounts join or move, and with a delegated administrator, your team can run AWS Ops Agent for networking without management-account credentials. There are two tasks: turn on AWS Organizations trusted access for AWS Ops Agent and for networking, and create an Agent Space in organization mode with the Networking specialist (or add the Networking specialist to an existing one).

**Note**  
This topic covers organization mode. To cover individual accounts instead (account mode), you don't turn on AWS Organizations trusted access. Instead, you add the Networking specialist in each account, and you manually create the AWS Network Manager service-linked role in each account. For more information, see [Getting started with AWS Ops Agent for networking](ops-agent-networking-getting-started.md).

## Trusted access roles
<a name="ops-agent-networking-organization-setup-roles"></a>

Organization mode uses the following trusted access roles:


**Trusted access roles**  

| Service | Service principal | Role | Covers | 
| --- | --- | --- | --- | 
| AWS Ops Agent | aidevops.amazonaws.com | AIDevOpsAgentSpaceRole-\* (deployed to member accounts through a service-managed CloudFormation StackSet) | Organization accounts and resources | 
| AWS Network Manager | networkmanager.amazonaws.com | AWSServiceRoleForNetworkManager | Network topology and connectivity | 
| Network security analysis | network-security-director.amazonaws.com | AWSServiceRoleForNetworkSecurityDirector | Network security findings | 

AWS Ops Agent for networking runs from the AWS Network Manager delegated administrator account. Network security analysis has no delegated administrator of its own. The management account turns on the `NETWORK_SECURITY_DIRECTOR_POLICY` policy type and delegates management to the AWS Network Manager delegated administrator.

## Prerequisites
<a name="ops-agent-networking-organization-setup-prerequisites"></a>
+ An organization with all features turned on. All features is the AWS Organizations setting that is required to enable policy types and trusted access for organization mode.
+ Management-account access with the following permissions: `organizations:EnableAWSServiceAccess`, `organizations:RegisterDelegatedAdministrator`, `organizations:EnablePolicyType`, `organizations:PutResourcePolicy`, `organizations:DescribeResourcePolicy`, `cloudformation:ActivateOrganizationsAccess`, `networkmanager:StartOrganizationServiceAccessUpdate`, and `iam:CreateServiceLinkedRole`.
+ A recommended delegated administrator member account. Use the same account for AWS Ops Agent and AWS Network Manager. This account hosts the Agent Space and the monitor role.
+ Agent Space account permissions: `iam:CreateRole`, `iam:AttachRolePolicy`, `iam:PutRolePolicy`, and `iam:PassRole` with `iam:PassedToService` equal to `aidevops.amazonaws.com`, plus the network scope permissions from [Getting started with AWS Ops Agent for networking](ops-agent-networking-getting-started.md).
+ The Regions where your workloads run.
+ The latest AWS CLI, if you use the AWS CLI.

## Step 1: Turn on trusted access
<a name="ops-agent-networking-organization-setup-trusted-access"></a>

**To turn on trusted access (console)**

1. Sign in with the management account.

1. Open **Agent spaces settings**.

1. Choose **Organizations trusted access and delegated admins**.

1. Select **AWS Ops Agent** and **Networking**.

1. Choose **Enable**.

1. Choose a delegated administrator for each service, or choose **None** to run from the management account.

1. Confirm your choices, and then refresh.

If a step fails, choose **Enable** again to resume from the failed step. If AWS Network Manager fails, network security analysis is skipped.

To turn on trusted access with the AWS CLI, run the following commands. Turn on AWS Ops Agent trusted access.

```bash
aws organizations enable-aws-service-access --service-principal aidevops.amazonaws.com

aws cloudformation activate-organizations-access

aws organizations register-delegated-administrator \
    --service-principal aidevops.amazonaws.com \
    --account-id <delegated-admin-account-id>
```

Turn on AWS Network Manager trusted access. This operation is asynchronous and uses the home Region US West (Oregon), `us-west-2`.

```bash
aws networkmanager start-organization-service-access-update --action ENABLE --region us-west-2

aws networkmanager list-organization-service-access-status --region us-west-2

aws organizations register-delegated-administrator \
    --service-principal networkmanager.amazonaws.com \
    --account-id <delegated-admin-account-id>
```

Turn on network security analysis trusted access and enable the policy type on the root.

```bash
aws organizations enable-aws-service-access --service-principal network-security-director.amazonaws.com

aws organizations enable-policy-type --root-id r-examplerootid --policy-type NETWORK_SECURITY_DIRECTOR_POLICY
```

Delegate policy management to the AWS Network Manager delegated administrator. You create the delegation policy file (`network-security-analysis-delegation-policy.json`) yourself. It contains an AWS Organizations resource policy with four statements, with the Sids `AgentSpacesNsdDelegatingOrgReadActions`, `AgentSpacesNsdDelegatingPolicyMutationActions`, `AgentSpacesNsdDelegatingPolicyManageActions`, and `AgentSpacesNsdDelegatingPolicyTagActions`.

**Important**  
`put-resource-policy` replaces the entire delegation policy. Run `describe-resource-policy` first, and merge your changes.

```bash
aws organizations describe-resource-policy

aws organizations put-resource-policy --content file://network-security-analysis-delegation-policy.json
```

Verify trusted access and the delegated administrators.

```bash
aws organizations list-aws-service-access-for-organization

aws organizations list-delegated-administrators --service-principal networkmanager.amazonaws.com

aws organizations list-delegated-administrators --service-principal network-security-director.amazonaws.com
```

**Important**  
Don't directly edit, detach, or delete the network security analysis policy that AWS Ops Agent for networking manages. The AWS Organizations console prevents these actions, but the AWS Organizations API still permits mutating actions, so don't change the managed policy through the API either. If you edit it, findings can become incomplete or missing.

## Step 2: Create an Agent Space with the Networking specialist
<a name="ops-agent-networking-organization-setup-create"></a>

**To create an Agent Space with the Networking specialist (console)**

1. Open the AWS Ops Agent console and choose **Create agent space**.

1. Enter a name (for example, `my-ops-agent`) and an optional description and response language.

1. For **Specialist**, choose **Networking**.

1. Choose the Regions to analyze, and then choose **Next**.

1. For **Agent scope**, choose the OUs or the organization root.

1. Review your choices, and then choose **Create agent space**.

To create the Agent Space with the AWS CLI, complete the following tasks.

1. Create the Agent Space. This returns an `agentSpaceId`.

   ```bash
   aws devops-agent create-agent-space \
       --name my-ops-agent \
       --aws-source-mode organization \
       --region <region>
   ```

1. Create the monitor role. The trust policy (`trust.json`) pins `aws:SourceAccount` and `aws:SourceArn` to the Agent Space. Attach `AIDevOpsAgentAccessPolicy` (agent reads) and `AIDevOpsOrganizationsAccessPolicy` (organization reads and StackSet permissions).

   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Effect": "Allow",
               "Principal": { "Service": "aidevops.amazonaws.com" },
               "Action": "sts:AssumeRole",
               "Condition": {
                   "StringEquals": { "aws:SourceAccount": "111122223333" },
                   "ArnEquals": { "aws:SourceArn": "arn:aws:aidevops:us-east-1:111122223333:agent-space/as-example" }
               }
           }
       ]
   }
   ```

1. Associate the monitor account.

   ```bash
   aws devops-agent associate-service \
       --service-id aws \
       --account-type monitor \
       --assumable-role-arn <monitor-role-arn>
   ```

1. Scope the Agent Space to an OU. The `organizationalUnit` value covers all accounts in the OU, including future accounts. The root ID (`r-*`) covers the whole organization. The `accountIds` value (1–1,000) narrows coverage.

   ```bash
   aws devops-agent associate-service \
       --service-id aws \
       --source-aws-org organizationalUnit=<ou-id>
   ```

1. Wait for the OU association to become `valid` (about 1 minute). The StackSet `AIDevOpsOrgSource-<association-id>` deploys `AIDevOpsAgentSpaceRole-*` to member accounts, and `deploymentState.deployedAccountCount` increases.
**Note**  
The management account is never a source account. If you associate the root in an Agent Space that is hosted in the management account, the management account is listed under `deploymentState.issues` with the reason `managementAccountNotSupported`. The management account's own resources are covered through the monitor account association. Confirm the deployment with `cloudformation list-stack-instances`.

1. Add AWS Ops Agent for networking. AWS Network Manager and network security analysis trusted access must be on, `NETWORK_SECURITY_DIRECTOR_POLICY` must be enabled on the root, and the delegation policy must be in place. Otherwise, the operation returns `ValidationException`. This returns a `runtimeMetadata.networkScopeId`, and the association moves from `pending-confirmation` to `valid` in about 30 seconds.

   ```bash
   aws devops-agent associate-service \
       --service-id addon \
       --addon-id networkAgent \
       --regions <region-1> <region-2>
   ```

1. Verify the associations with `list-associations`. You should see the monitor (`aws`), the OU (`aws`), and AWS Ops Agent for networking (`addon`).

   ```bash
   aws devops-agent list-associations --agent-space-id <agent-space-id>
   ```

## Change the Regions that AWS Ops Agent for networking analyzes
<a name="ops-agent-networking-organization-setup-regions"></a>

To change the Regions that AWS Ops Agent for networking analyzes, remove the Networking specialist, and then add it again with the new Regions. To add the Networking specialist, see [Step 2: Create an Agent Space with the Networking specialist](#ops-agent-networking-organization-setup-create). To remove it, see [Removing AWS Ops Agent for networking](ops-agent-networking-removing.md).

## Organization-mode limits
<a name="ops-agent-networking-organization-setup-limits"></a>
+ Organization mode associates a single organization, with up to 3,000 member accounts. You can include multiple organizational units (OUs) within that organization. Associating a second organization returns an error.
+ An OU can be associated only once per Agent Space. You can use `update-association` to change the `accountIds`, but not the OU. To switch OUs, create a new association and delete the old one.
+ A delegated administrator can't add the management account. To cover the management account, create the Agent Space in the management account.

For more quotas, see [Quotas and limitations](ops-agent-networking-quotas.md). For troubleshooting messages, see [Troubleshooting AWS Ops Agent for networking](ops-agent-networking-troubleshooting.md).