

# Deleting a public repository in Amazon ECR public

If you're finished using a repository, you can delete it. When you delete a repository in the AWS Management Console, all of the images that are contained in the repository are also deleted. This action can't be undone.

**Note**  
Premium repositories can only be deleted if they're in the `DRAFT` state or contain no images. For more information, see [Considerations](#public-repository-delete-considerations).

**To delete a public repository from the AWS Management Console**

1. Open the Amazon ECR console at [https://console.aws.amazon.com/ecr/repositories](https://console.aws.amazon.com/ecr/repositories).

1. From the navigation bar, choose the AWS Region that contains the repository to delete.

1. In the navigation pane, choose **Repositories** underneath the **Public Registry** section.

1. Select the repository to delete and choose **Delete**.

1. In the **Delete {{repository\_name}}** window, double check the repositories that you selected to delete and choose **Delete**.
**Important**  
Any images in the selected free repositories will also be deleted. Premium repositories that still have images can't be deleted.

**To delete a public repository with the AWS CLI**
+ Use the command for your repository type.
  + To delete a free access to pull repository, use the **delete-repository** command. If the repository contains images, include the `--force` option to delete the repository and all of its images.

    ```
    aws ecr-public delete-repository \
         --repository-name {{my-repo}} \
         --force \
         --region us-east-1
    ```
  + To delete a premium repository, use the **delete-premium-repository** command.

    ```
    aws ecr-public delete-premium-repository \
         --repository-name {{my-premium-app}} \
         --region us-east-1
    ```

## Considerations
<a name="public-repository-delete-considerations"></a>

Consider the following when you delete a premium repository:
+ To protect buyers' access, you can delete a premium repository only if it's in the `DRAFT` state or contains no images.
+ The `--force` option isn't supported for premium repositories.
+ If the premium repository still contains images, the request fails with a `RepositoryNotEmptyException` error.