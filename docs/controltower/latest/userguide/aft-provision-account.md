

# Provision a new account with AFT

*This section assumes that you've already set up AFT and your AFT management account, and you are provisioning additional accounts.*

To provision a new account with AFT, create an account request Terraform file. This file contains the input for parameters in the **aft-account-request** repository. After creating an account request Terraform file, begin processing your account request by running `git push`. This command invokes the `ct-aft-account-request` operation in the AWS CodePipeline, which is created in the AFT management account after account provisioning finishes. For more information, see [AFT account provisioning pipeline](https://docs.aws.amazon.com/controltower/latest/userguide/aft-provisioning-framework.html). 

## Account request Terraform file parameters
<a name="w2aac44c33c15b7"></a>

 You must include the following parameters in your account request Terraform file. You can view [an example account request Terraform file](https://github.com/aws-ia/terraform-aws-control_tower_account_factory/tree/main/sources/aft-customizations-repos/aft-account-request) on GitHub. 
+  The value of `module name` must be unique per the AWS account request. 
+  The value of `module source` is the path to the account request Terraform module that AFT provides. 
+  The value of `control_tower_parameters` captures the required input to create an AWS Control Tower account. The value includes the following input fields: 
  + `AccountEmail`
  + `AccountName`
  +  `ManagedOrganizationalUnit` 
  + `SSOUserEmail`
  + `SSOUserFirstName`
  + `SSOUserLastName`

**Note**  
 The input that you provide for `control_tower_parameters` can't be changed during the account provisioning.   
 The supported formats for specifying `ManagedOrganizationalUnit` in the **aft-account-request** repository include `OUName` and `OUName (OU-ID)`. For nested OUs (an OU within an OU), you must use the `OUName (OU-ID)` format. For an example, see [account-request.tf](https://github.com/aws-ia/terraform-aws-control_tower_account_factory/blob/main/sources/aft-customizations-repos/aft-account-request/examples/account-request.tf#L12-L13) in GitHub.
+  `account_tags` captures user-defined keys and values, which can tag AWS accounts according to business criteria. For more information, see [Tagging AWS Organizations resources](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_tagging.html) in the *AWS Organizations User Guide*. 
+  The value of `change_management_parameters` captures additional information, such as why an account request was created and who initiated the account request. The value includes the following input fields: 
  + `change_reason`
  + `change_requested_by`
+  `custom_fields` captures additional metadata with keys and values that deploy as SSM parameters in the vended account under **/aft/account-request/custom-fields/**. You can reference this metadata during account customizations to deploy proper controls. For example, an account that's subject to regulatory compliance might deploy additional AWS Config Rules. The metadata that you collect with `custom_fields` can invoke additional processing during account provisioning and updating. If a custom field is removed from the account request, the custom field is removed from the SSM Parameter Store for the vended account. 
+  (Optional) `account_customizations_name` captures the account template folder in the **aft-account-customizations** repository. For more information, see [Account customizations](https://docs.aws.amazon.com/controltower/latest/userguide/aft-account-customization-options.html). 

## Account vending methods
<a name="w2aac44c33c15b9"></a>

AFT supports two account vending methods. You choose the method with the `account_vending_method` module input when you deploy AFT. For more information about configuration and prerequisites, see [Deploy AWS Control Tower Account Factory for Terraform (AFT)](https://docs.aws.amazon.com/controltower/latest/userguide/aft-getting-started.html).
+ `service_catalog` (default) – AFT creates accounts with AWS Service Catalog Account Factory. This is the existing behavior.
+ `organizations` – AFT creates accounts with the AWS Organizations `CreateAccount` API and moves them into the target OU, where AWS Control Tower enrolls them through account auto-enrollment.

When you use the `organizations` method, you still include the `SSOUserEmail`, `SSOUserFirstName`, and `SSOUserLastName` fields in `control_tower_parameters`, but AFT doesn't use them to create the account. Of these inputs, AWS Organizations `CreateAccount` receives only `AccountEmail` and `AccountName`, and AFT moves the account into the OU you specify in `ManagedOrganizationalUnit`.

Unlike Account Factory, the `organizations` method does not delete the account's default VPCs. To delete the default VPCs, set `aft_feature_delete_vended_account_default_vpcs_enabled` to `true`.

With the `organizations` method, AFT runs the account provisioning framework and account customizations from an `aft.organizations` `CreateManagedAccount` or `UpdateManagedAccount` event that AFT publishes to its event bus, rather than from the AWS Control Tower lifecycle event. AFT passes this event to your account provisioning customizations as `control_tower_event`. If your provisioning customizations read fields from the AWS Control Tower event, note that this event has a different shape.