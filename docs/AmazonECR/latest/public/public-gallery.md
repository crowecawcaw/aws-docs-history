

# Amazon ECR Public Gallery

The Amazon ECR Public Gallery is a public website to find and share container images hosted in Amazon ECR public repositories. There is no authentication required to browse the public repositories and pull the images. Visit the Amazon ECR Public Gallery at [https://gallery.ecr.aws](https://gallery.ecr.aws).

Amazon ECR users create public repositories and define the catalog data that appears in the Amazon ECR Public Gallery. The catalog data includes the repository name, a short description, a more detailed description on the **About** tab, and detailed usage instructions on the **Usage** tab. AWS accounts that publish popular or commonly used images can request a **Verified account** badge by contacting support. For more information, see [Creating a support case](https://docs.aws.amazon.com/awssupport/latest/user/case-management.html).

The Amazon ECR Public Gallery provides search filters that make it easy to browse through the public repositories. The available search filters include verified accounts, supported operating systems, and system architectures. You can also use the search option to find a specific repository.

The Amazon ECR Public Gallery also lists premium repositories, which contain paid content that publishers sell through AWS Marketplace. Premium repository pages show the associated AWS Marketplace products, vulnerability scan findings for each image, and, if the publisher associated one, the related free repository. To purchase a premium product or to see the premium repositories that you're entitled to, sign in to the Amazon ECR Public Gallery with your AWS credentials. For more information, see [Repository types](public-repository-types.md). For the permissions that the signed-in view requires, see [Viewing your premium subscriptions in the Amazon ECR Public Gallery](security_iam_id-based-policy-examples.md#public-premium-gallery-iam).

You can launch some Amazon ECR Public Gallery container images as web services running on AWS App Runner. When browsing the gallery, look for **Launch to AWS App Runner** on an image's gallery page. An image with this option is a web application that App Runner supports. For more information, see [Launch an App Runner service directly from the Amazon ECR Public Gallery](https://docs.aws.amazon.com/apprunner/latest/dg/service-source-image.html#service-source-image.providers.ecrpublic) in the *App Runner developer guide*.

To get started with creating your own public repository, see [Moving an image through its lifecycle in Amazon ECR Public](getting-started-cli.md).