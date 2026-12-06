

# Creating an Amazon ECR public repository to store images

Before you can push your Docker or Open Container Initiative (OCI) images to Amazon ECR, you must create a repository to store them in. Public repositories are visible on the Amazon ECR Public Gallery and are open to publicly pull images from. If you want to create a private repository instead, see [Repositories](https://docs.aws.amazon.com/AmazonECR/latest/userguide/Repositories.html) in the *Amazon Elastic Container Registry User Guide*.

**To create a public repository (AWS Management Console)**

1. Open the Amazon ECR console at [https://console.aws.amazon.com/ecr/](https://console.aws.amazon.com/ecr/).

1. From the navigation bar, choose the AWS Region to create your public repository in.

1. In the navigation pane, choose **Repositories**.

1. On the **Repositories** page, choose **Create repository**.

1. For **Repository name**, enter a unique name for your public repository. The repository name can be specified on its own (for example, `nginx-web-app`) or prepended with a namespace to group the repository into a category (for example, `project-a/nginx-web-app`).
**Note**  
The repository name can contain a maximum of `205` characters. The name must start with a letter and can only contain lowercase letters, numbers, hyphens, underscores, periods and forward slashes. Using a double hyphen, double underscore, or double forward slash isn't supported.

1. For **Short description** enter a description of the repository. The description field is displayed on the Amazon ECR Public Gallery in the search results and on the repository detail page.

1. Select a **Category** that best describes the content that will be stored in the repository. This category will help users navigate and sort repositories in the Amazon ECR Public Gallery. You can select up to three categories.

1. For **Pricing tier**, choose **Free** or **Premium**. Choose **Free** for free access to pull repositories. Anyone will be able to pull your images with this repository type selection. Choose **Premium** if you sell the images, so that only buyers with an active subscription to an associated AWS Marketplace product can pull them. For more information, see [Repository types](public-repository-types.md).

   1. If you select **Premium**, associate any already created products or create a product to associate. For steps on creating a product, see Creating a product intended for ECR Public.
**Note**  
Amazon ECR Public repositories designated for premium content can only be associated to up to 5 products at a time. For more information, see [Associating AWS Marketplace products with premium repositories in Amazon ECR Public](public-premium-products.md).

   1. (Optional) Associate a free repository with your premium repository. By associating up to one free repository, both will be discoverable on the other's repository page. This helps consumers discover the premium version of your free alternative.

1. When all required fields are filled, choose **Next**.

1. For **Repository logo**, upload a PNG file for your repository logo. This will be found on the repository page as well as related search results.

1. For **Architecture**, select the system architectures that are compatible with the images in your repository.

1. For **Operating system**, select the operating system that is compatible with the images in your repository.

1. For **About**, enter a detailed description for the repository. This text should be in Github Flavored Markdown format. For format examples, see [Specifying the repository catalog data in Amazon ECR public](public-repository-catalog-data.md). This field is publicly visible on the Amazon ECR Public Gallery on the repository detail page. For premium repositories, you can optionally import this directly from a related product.

1. For **Usage**, enter details about how to use the images in the repository. This text should be in Github Flavored Markdown format. For format examples, see [Specifying the repository catalog data in Amazon ECR public](public-repository-catalog-data.md). This field is publicly visible on the Amazon ECR Public Gallery on the repository detail page. For premium repositories, you can optionally import this directly from a related product.

1. Review all submitted repository information and choose **Create repository**.

**To create a free access to pull repository (AWS CLI)**
+ To create a free access to pull repository, run the **create-repository** command. Optionally, specify catalog data as a file or as inline JSON. For more information, see [Specifying the repository catalog data in Amazon ECR public](public-repository-catalog-data.md).

  ```
  aws ecr-public create-repository \
       --repository-name {{my-app}} \
       --catalog-data file://{{catalog-data.json}} \
       --region us-east-1
  ```

**To create a premium repository (AWS CLI)**

1. To create a premium repository, run the **create-premium-repository** command. Specify one to five AWS Marketplace product IDs. Optionally, specify catalog data as a file or as inline JSON, in the same format that you use for free repositories. For more information, see [Specifying the repository catalog data in Amazon ECR public](public-repository-catalog-data.md).

   ```
   aws ecr-public create-premium-repository \
    --repository-name {{my-premium-app}} \
    --marketplace-products {{prod-abcd1234example}} \
    --catalog-data file://{{catalog-data.json}} \
    --region us-east-1
   ```

1. (Optional) Associate the premium repository with a free repository so that the Amazon ECR Public Gallery displays them together. A premium repository can be associated with one free repository.

   ```
   aws ecr-public associate-repositories \
    --repository-name {{my-premium-app}} \
    --repository-type PREMIUM \
    --associated-repository-name {{my-app}} \
    --associated-repository-type FREE \
    --region us-east-1
   ```

   To remove the association, use the **disassociate-repositories** command with the same parameters.

## Considerations for listing premium repositories
<a name="public-premium-create"></a>

A premium repository contains paid content that you sell through AWS Marketplace. For more information, see [Repository types](public-repository-types.md).

Consider the following before you create and list a premium repository:
+ Your public registry must have a custom alias. For more information, see [Updating registry settings in Amazon ECR public](public-registry-settings.md).
**Note**  
After you create a premium repository, Amazon ECR Public can't transfer your registry alias to another AWS account.
+ Your public registry must be verified.
+ Your account must be a registered AWS Marketplace seller. For more information, see [Registering as an AWS Marketplace seller](https://docs.aws.amazon.com/marketplace/latest/userguide/seller-registration-process.html) in the *AWS Marketplace Seller Guide*.
+ You must have at least one AWS Marketplace product that uses Amazon ECR Public as its delivery option, and its product ID (for example, `prod-{{abcd1234example}}`).
+ New premium repositories are created in the `DRAFT` state. Use this state to push images and to review your catalog data before you make the repository available to buyers.
+ All images stored in premium repositories are scanned by Amazon Inspector. For information about how to review these scan findings, see [Review scan findings for your premium images](public-premium-scanning.md).

**Note**  
A premium repository can have the same name as a free repository in the same registry. You create each type with its own command. After you create a repository, API operations that work with both types accept a `--repository-type` parameter. If you omit it, Amazon ECR Public uses `FREE`. To target a premium repository, specify `--repository-type PREMIUM`.

## Next steps
<a name="procedure_next_steps"></a>

To view the steps to push an image to your repository, select the repository and choose **View push commands**. For more information about pushing an image to your repository, see [Pushing an image to a public repository in Amazon ECR public](docker-push-ecr-image.md).