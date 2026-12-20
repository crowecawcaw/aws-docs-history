

# Sharing an AWS Data Exchange data grant license in an organization

**Important**  
End of support notice: On February 28, 2028, AWS will end support for AWS Data Exchange. AWS Data Exchange will not accept new subscribers after January 15, 2027. Existing customers can continue to use AWS Data Exchange until February 28, 2028. After that date, you will no longer be able to access AWS Data Exchange resources. AWS recommends [Data as a Service (DaaS) on AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/daas-products.html) as an alternative. For more information, see [AWS Data Exchange end of support](https://docs.aws.amazon.com/data-exchange/latest/userguide/data-exchange-end-of-support.html).

When you accept a data grant, you receive a license that allows you to share the underlying data set under the following conditions:
+ The data grant sender allows you to share the underlying data set.
+ Your AWS account belongs to an organization. For more information about AWS Organizations, see the [AWS Organizations User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html).

**Note**  
You can only share access with accounts in your organization.

The following topics explain how to share licenses across accounts.

**Topics**
+ [Prerequisites for license sharing](#data-grant-prerequisites-license-sharing)
+ [Viewing your licenses](data-grant-viewing-licenses.md)
+ [Sharing your licenses](data-grant-sharing-license.md)

## Prerequisites for license sharing
<a name="data-grant-prerequisites-license-sharing"></a>

Before you can share licenses, you must complete the following setup tasks:
+ In the AWS Data Exchange console, use the **Data Grant settings** page to enable integration with AWS Organizations.
+ Give AWS Data Exchange permission to read information about accounts in your organization and manage licenses on your behalf so that it can create the associated license grants when you share your licenses. For more information, see [Using service-linked roles for AWS Data Exchange](using-service-linked-roles-adx.md), in this guide.