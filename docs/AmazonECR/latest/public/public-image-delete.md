

# Deleting an image in a public repository in Amazon ECR public

If you are done using an image, you can delete it from your public repository. You can delete an image using the AWS Management Console, or the AWS CLI.

If you are done with a free public repository, you can delete the entire repository and all of the images within it. For more information, see [Deleting a public repository in Amazon ECR public](public-repository-delete.md).

**Note**  
After a premium repository leaves the `DRAFT` state, you can't delete its related images. You must deprecate them instead. For more information, see [Deprecating an image in a premium repository](#public-premium-deprecate).

## Deleting an image
<a name="public-image-delete-free"></a>

**To delete a public image from a repository with the AWS Management Console**

1. Open the Amazon ECR console at [https://console.aws.amazon.com/ecr/repositories](https://console.aws.amazon.com/ecr/repositories).

1. From the navigation bar, choose the Region that contains the image to delete.

1. In the navigation pane, choose **Repositories** underneath the **Public Registry** section.

1. Select the repository containing the image to delete.

1. On the **Repositories: {{repository\_name}}** page, select the box to the left of the image to delete and choose **Delete**.

1. In the **Delete image(s)** dialog box, verify that the selected images should be deleted and choose **Delete**.

**To delete a public image from a repository with the AWS CLI**

1. List the image tags in your repository.

   ```
   aws ecr-public describe-image-tags \
         --repository-name {{my-repo}} \
         --region us-east-1
   ```

1. (Optional) Delete any unwanted tags for the image by specifying the tag of the image you want to delete.
**Note**  
When you delete the last tag for an image, the image is deleted.

   ```
   aws ecr-public batch-delete-image \
         --repository-name {{my-repo}} \
         --image-ids imageTag={{latest}} \
         --region us-east-1
   ```

1. Delete the image by specifying the digest of the image to delete.
**Note**  
When you delete an image by referencing its digest, the image and all of its tags are deleted.

   ```
   aws ecr-public batch-delete-image \
         --repository-name {{my-repo}} \
         --image-ids imageDigest={{sha256:4f70ef7a4d29e8c0c302b13e25962d8f7a0bd304c7c2c1a9d6fa3e9de6bf552d}}
         --region us-east-1
   ```

## Deprecating an image in a premium repository
<a name="public-premium-deprecate"></a>

While a premium repository is in the `DRAFT` state, you can delete images with the AWS CLI procedure in [Deleting an image](#public-image-delete-free) by adding `--repository-type PREMIUM`. After the repository leaves the `DRAFT` state, you can't delete its images directly. Instead, you must deprecate the image and specify a deprecation period of 90 to 365 days. When the deprecation period ends, Amazon ECR Public deletes the image. Buyers can see the image status and scheduled deletion date.

```
aws ecr-public set-image-status \
     --repository-name {{my-premium-app}} \
     --repository-type PREMIUM \
     --image-id imageDigest={{sha256:4f70ef7a4d29e8c0c302b13e25962d8f7a0bd304c7c2c1a9d6fa3e9de6bf552d}} \
     --status DEPRECATED \
     --deprecation-period-days 90 \
     --region us-east-1
```

The response includes the `scheduledDeletionAt` date. To cancel a deprecation before the period ends, run the same command with `--status ACTIVE`. After the deprecation period ends, you can't change the image status.

Consider the following when you deprecate images:
+ You can't deprecate an image that's referenced by an active manifest list. You must deprecate the manifest list first.
+ You can't push a manifest list, or return a manifest list to `ACTIVE`, if it references a deprecated image.