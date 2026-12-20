

# Managing packages

In AWS IAM Cross Organization Delegation and Access (IAM CODA), a package is the set of capabilities that you offer to a customer in a delegation request. You can use the same package in delegation requests to many customers, and you can include the same capability in more than one package. For more information, see [Capabilities and packages](concepts-key-terms.md#concepts-key-terms-offering).

You can't change the name, description, or capabilities of a package after you create it. To make a change, create a new package. To change the tags, see [Tagging IAM CODA resources as a service provider](provider-tagging.md).

## Create a package
<a name="provider-packages-create"></a>

A package must include at least one capability and can include up to 50. It can include capabilities that you created and AWS managed capabilities.

A package has a name, an optional description, and optional tags. The name can be up to 256 characters. Two packages can have the same name, but we recommend that you give each package a different name. The customer doesn't see the name or description of the package. In a delegation request, the customer sees the name and description of each capability.

You can add tags only with the AWS Command Line Interface (AWS CLI) or the API. A quota limits the number of packages that you can create. For more information, see [IAM CODA service quotas](quotas.md).

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Service offering**.

1. On the **My packages** tab, choose **Create package**. If you have no packages, the button is named **Create a package**.

1. Under **Basic information**, for **Package name**, enter a name for the package.

1. (Optional) For **Description**, enter a description of the package.

1. Under **Capabilities**, choose **Choose capabilities**, and then select each capability to include.

1. Choose **Create package**.

The package appears on the **My packages** tab, with the capabilities that it includes.

------
#### [ AWS CLI ]

Run the following command. For `--capability-arns`, specify the Amazon Resource Names (ARNs) of the capabilities, separated by spaces. To find the ARNs, see [List capabilities](provider-capabilities.md#provider-capabilities-list). The description and the tags are optional.

```bash
aws coda create-package \
    --name "{{AnyCompany managed services}}" \
    --description "{{Billing read access and security containment}}" \
    --capability-arns \
        {{arn:aws:coda::111122223333:capability/examplecapability1}} \
        {{arn:aws:coda::111122223333:capability/examplecapability2}} \
    --tags {{cost-center}}={{12345}}
```

In the output, note the value of `Package.PackageArn`. You use this ARN to create a delegation request.

------

## List packages
<a name="provider-packages-list"></a>

You can list your packages and filter the list by name. A name filter returns the packages whose names contain the value that you specify. The match is case sensitive.

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Service offering**.

1. On the **My packages** tab, view your packages. Each package shows the capabilities that it includes.

1. (Optional) To filter the list, choose **Find packages**, choose **Name**, and then enter all or part of a name.

------
#### [ AWS CLI ]

To list all of your packages, run the following command. The output includes the Amazon Resource Name (ARN) of each package (`PackageArn`) and the ARNs of the capabilities that it includes (`CapabilityArns`). Use the package ARN to create a delegation request or to delete the package.

```bash
aws coda list-packages
```

To list the packages whose names contain a value, run the following command.

```bash
aws coda list-packages \
    --name Comparison=CONTAINS,Value={{AnyCompany}}
```

To view one package, including its tags, run the following command.

```bash
aws coda get-package \
    --package-arn {{arn:aws:coda::111122223333:package/examplepackage1}}
```

------

## Delete a package
<a name="provider-packages-delete"></a>

Deleting a package is permanent. It doesn't delete the capabilities in the package, and it doesn't affect delegations that have ended.

You can delete a package only when no delegation in `REQUESTED`, `ACCEPTED`, or `SUSPENDED` status uses it. If a delegation in one of these statuses uses the package, cancel or revoke the delegation, or wait until it ends. To find those delegations, list your delegations and check the package of each one. For more information, see [List delegations](provider-delegation-request.md#provider-delegation-request-list), [Cancel a delegation request](provider-cancel-request.md), and [Revoke a delegation as a service provider](provider-revoke.md).

------
#### [ Console ]

1. Open the [Managed delegation page](https://console.aws.amazon.com/coda/home) of the IAM console, and then choose **Manage as a service provider**. In the navigation pane, choose **Service offering**.

1. On the **My packages** tab, choose **Delete** for the package that you want to delete.

1. In the **Delete package** dialog box, choose **Delete**.

The package no longer appears on the **My packages** tab.

------
#### [ AWS CLI ]

Run the following command.

```bash
aws coda delete-package \
    --package-arn {{arn:aws:coda::111122223333:package/examplepackage1}}
```

There is no output for this command.

------