

# Revoking access to a single AWS Data Exchange asset revision as a provider (console)

**Important**  
End of support notice: On February 28, 2028, AWS will end support for AWS Data Exchange. AWS Data Exchange will not accept new subscribers after January 15, 2027. Existing customers can continue to use AWS Data Exchange until February 28, 2028. After that date, you will no longer be able to access AWS Data Exchange resources. AWS recommends [Data as a Service (DaaS) on AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/daas-products.html) as an alternative. For more information, see [AWS Data Exchange end of support](https://docs.aws.amazon.com/data-exchange/latest/userguide/data-exchange-end-of-support.html).

As a provider of AWS Data Exchange data products, you can use the AWS Data Exchange console to revoke subscriber access to a single revision using the following instructions. 

**To revoke revision as a provider (console)**

1. Open your web browser and sign in to the [AWS Data Exchange console](https://console.aws.amazon.com/dataexchange).

1. In the left side navigation pane, for **Publish data**, choose **Owned data sets**.

1. In **Owned data sets**, choose the data set that has the revision you want to revoke.

1. On the **Revisions** tab, under **Revisions**, choose the revision.

1. On the revision page, under **Revision overview**, for **Actions**, choose **Revoke**.

1. In the **Revoke revision** dialog box, enter a short description of your reason for revoking the revision. Subscribers will see this description.

1. Choose **Revoke**.

   The **Status** of the revision is set to **Revoked**.
**Warning**  
This revokes the revision and all of its assets. Subscribers can view the reason for revocation but can’t access or export the assets. This action can't be undone.

1. After a revision is revoked, you can delete the assets of the revision by navigating to the revision page, selecting the assets you want to delete in the **Imported assets** table, and then choosing **Delete**.

To edit the reason for a revoked revision, see [Editing an AWS Data Exchange asset revocation reason as a provider (console)](edit-revoked-rev.md).