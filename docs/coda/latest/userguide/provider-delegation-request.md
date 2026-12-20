

# Create a delegation request

In AWS IAM Cross Organization Delegation and Access (IAM CODA), a delegation request asks for a customer's approval of the capabilities in a package for an organization in AWS Organizations, its organizational units, or a single account. After you create the request, the customer accepts or rejects it. For more information, see [Delegation and capability grant lifecycle](concepts-lifecycle.md).

You can't change a delegation request after you create it, except for its tags. To offer different terms, cancel the request, and then create a new one.

When the customer reviews the request, they see the target, the end date, and the capabilities in the package. For each capability, they see the name, the description, the proposed role name, and the permissions that the capability provisions. With the AWS Command Line Interface (AWS CLI) or the API, the customer can also see the description of the request, the role tags, and the parameter values of each capability.

The customer has 7 days to respond. If the customer doesn't respond in that time, the request expires. To cancel a request before the customer responds, see [Cancel a delegation request](provider-cancel-request.md).

IAM CODA sends events when you create the request and when the customer accepts or rejects it. For more information, see [Monitoring IAM CODA events in Amazon EventBridge](monitoring-events.md).

## Create the request
<a name="provider-delegation-request-create"></a>

Your account must have an eligible AWS Support plan. For more information, see [AWS Support plan](provider-prerequisites.md#provider-prerequisites-support-plan).

Quotas limit the number of pending delegation requests and the number of requests that you can send to one target each day. The quota for active delegations applies when the customer accepts the request. For more information, see [IAM CODA service quotas](quotas.md).

A delegation request specifies the following:

Package  
The package to offer. You can offer the same package to different customers in separate delegation requests. If a capability in the package has parameters, you specify their values in the request. For more information, see [Parameters and policy variables](provider-capabilities.md#provider-capabilities-parameters).

Target  
An organization, up to 100 organizational units in one organization, or a single account. A delegation request can't target several accounts that you list individually. A delegation that targets organizational units also covers the accounts in the organizational units nested under them, but not the organization's management account. The target can't be your own account or an organization that your account manages.  
For an organization or organizational units, the organization's management account receives the request. For a single account, that account receives it. After the customer accepts, IAM CODA applies changes in the organization's membership automatically. For more information, see [Changes in organization membership](concepts-lifecycle.md#concepts-lifecycle-membership).

Target name  
A name for the target that only you see, up to 256 characters. The target name is required in the console and optional with the AWS CLI or the API. You can't change it after you create the request.

Access group  
The access group for the delegation's capability grants. When the customer accepts the request, IAM CODA associates the capability grants with this access group.

End date  
At least 8 days and no more than 3 years after you create the request. In the console, you choose a date, and the delegation ends at the end of that day in UTC. With the AWS CLI or the API, you specify a date and time.

Tags (optional)  
Up to 50 tags for the delegation.

With the AWS CLI or the API, you can also specify a description of the request and up to 25 tags for the AWS Identity and Access Management (IAM) roles that IAM CODA provisions. The description can be up to 1,024 characters. The customer can view it, and you can't change it after you create the request. For more information about role tags, see [Delegation tags and role tags](provider-tagging.md#provider-tagging-role-tags).

With the AWS CLI or the API, you can also specify a role name for each capability that provisions an IAM role. This name replaces the capability's default role name, and the customer can change it when they accept the request. For more information about role names, see [Create a capability](provider-capabilities.md#provider-capabilities-create).

Make sure that each capability in the request has a different role name, and that the role names aren't in use in the customer's accounts. A customer who accepted an earlier delegation for the same capability still has that role, even after that delegation ends, until they remove its resources. Before you create a new request for that customer, ask them to remove those resources, or specify a different role name.

If a role name is in use in an account when the customer accepts, the capability grants for that account have the status `FAILED`, and IAM CODA sends an event. You can't correct this in your account. The customer removes the existing role, if they don't need it, and retries the deployment, or revokes the delegation so that you can create a new delegation request with a different role name. For more information, see [Capability grants are `FAILED` after the customer accepts a delegation request](provider-troubleshooting.md#provider-troubleshooting-grants-failed).

**Important**  
IAM CODA doesn't verify that the target exists or belongs to your customer. The request goes to the account ID that you specify, and that account can see the request. That account can accept a request for a single account. It can also accept a request for an organization if it's the management account of any organization. Confirm the IDs with your customer before you send the request.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Delegations**.

1. Choose **Create delegation request**.

1. On the **Specify delegation details** page, do the following:

   1. Under **Delegation details**, for **Target name**, enter a name for the organization or accounts that you're requesting the delegation for.

   1. For **Request delegation for**, select one of the following:
      + **AWS Account** – For **AWS account ID**, enter the ID of the account.
      + **Organization** – For **Management account ID**, enter the ID of the organization's management account.
      + **Organizational units** – For **Management account ID**, enter the ID of the organization's management account. For **Organizational unit IDs**, enter an organizational unit ID, and then choose **Add**. Repeat for each organizational unit.

   1. For **Access group**, choose an access group.

   1. (Optional) For **AWS Marketplace product code**, enter your product code.

   1. For **End date**, choose the date when the delegation ends.

   1. (Optional) Under **Delegation tags**, choose **Add new tag**, and then enter a key and an optional value.

   1. Choose **Next**.

1. On the **Select package** page, do the following:

   1. For **Select a package**, choose a package.

   1. Under **Configure capabilities**, enter a value for each required parameter.

   1. Choose **Next**.

1. On the **Review and submit** page, review the delegation request. To change a step, choose **Edit**.

1. Choose **Send delegation request**.

The delegation request appears on the **Delegations** page. Its status is **In progress** (`REQUESTED`).

------
#### [ AWS CLI ]

1. Save the target in a file named `target.json`. Use one of the following forms.

   The following example targets a single account.

   ```json
   {
       "Account": "444455556666"
   }
   ```

   The following example targets an organization. Specify the ID of the organization's management account.

   ```json
   {
       "Organization": {
           "ManagementAccountId": "444455556666"
       }
   }
   ```

   The following example targets organizational units in one organization.

   ```json
   {
       "OrganizationalUnits": {
           "ManagementAccountId": "444455556666",
           "OrganizationalUnitIds": [
               "ou-ab12-11111111",
               "ou-ab12-22222222"
           ]
       }
   }
   ```

1. Run the following command. For `--expires-at`, specify the date and time when the delegation ends. The target name and the tags are optional. The capability parameters are required only if a capability in the package has a required parameter. To find the Amazon Resource Names (ARNs) of the package and the access group, see [List packages](provider-packages.md#provider-packages-list) and [List access groups](provider-access-groups.md#provider-access-groups-list).

   ```bash
   aws coda create-delegation \
       --package-arn {{arn:aws:coda::111122223333:package/examplepackage1}} \
       --default-access-group-arn {{arn:aws:coda::111122223333:access-group/exampleaccessgroup1}} \
       --target file://target.json \
       --target-name "{{Example Corp}}" \
       --expires-at {{2027-08-18T23:59:59Z}} \
       --capability-parameters file://capability-parameters.json \
       --tags {{customer}}={{example-corp}}
   ```

   In this example, `capability-parameters.json` has the parameter values for the capabilities in the package, with one entry for each capability that you set values for.

   ```json
   [
       {
           "CapabilityArn": "arn:aws:coda::111122223333:capability/examplecapability1",
           "Parameters": [
               {
                   "Name": "BillingBucket",
                   "Value": "amzn-s3-demo-bucket"
               }
           ]
       }
   ]
   ```

   To specify a description or role tags, add the `--description` or `--role-tags` option. To specify a role name for a capability, add `RoleName` to the capability's entry in `capability-parameters.json`.

1. In the output, note the value of `Delegation.DelegationArn`. You use this ARN to cancel, renew, or revoke the delegation. `Delegation.Status` is `REQUESTED`.

------

## List delegations
<a name="provider-delegation-request-list"></a>

You can list the delegations that you created, and filter the list by status, by renewal status, or by target account. For a delegation that targets an organization or organizational units, the target account is the organization's management account.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Delegations**.

1. View your delegations in the table.

1. (Optional) To filter the table, choose **Search delegations**, and then choose **Target name** or **Delegation status**.

1. (Optional) To view the details of a delegation, including its renewal status and its capability grants, select the delegation.

------
#### [ AWS CLI ]

To list all of the delegations that you created, run the following command. The output includes the Amazon Resource Name (ARN) of each delegation (`DelegationArn`). Use this ARN to cancel the request, or to renew or revoke the delegation.

```bash
aws coda list-delegations
```

To list the delegation requests that customers haven't responded to, run the following command.

```bash
aws coda list-delegations \
    --status Comparison=EQUALS,Value=REQUESTED
```

To list the delegations that have a pending renewal, run the following command.

```bash
aws coda list-delegations \
    --renewal-status Comparison=EQUALS,Value=PENDING_RENEWAL
```

To list the delegations that target one account, run the following command.

```bash
aws coda list-delegations \
    --target-account-id Comparison=EQUALS,Value={{444455556666}}
```

To view one delegation, run the following command.

```bash
aws coda get-delegation \
    --delegation-arn {{arn:aws:coda::111122223333:delegation/exampledelegation1}}
```

------