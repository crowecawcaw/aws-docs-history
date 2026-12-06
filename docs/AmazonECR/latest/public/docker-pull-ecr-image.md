

# Pulling an image from the Amazon ECR Public Gallery

If you would like to run a Docker image that is available in Amazon ECR Public, you can pull it to your local environment with the **docker pull** command. You can do this from any free repository. To pull from a premium repository, see [Pulling an image from a premium repository](#public-premium-pull). Public repositories are listed on the Amazon ECR Public Gallery. Visit the Amazon ECR Public Gallery at [https://gallery.ecr.aws](https://gallery.ecr.aws). For more information, see [Amazon ECR Public Gallery](public-gallery.md).

Amazon ECR Public supports both unauthenticated and authenticated pulls from free repositories. There are separate service quotas for each type of image pull. For more information, see [Amazon ECR Public service quotas](public-service-quotas.md).
+ An unauthenticated pull is a pull without an auth token. You can confirm whether there is an auth token in your Docker configuration by checking your `~/.docker/config.json` file. If you've previously authenticated to Amazon ECR Public but you want to perform an unauthenticated pull, you can logout using the `docker logout public.ecr.aws` command which will remove the auth token from your Docker configuration file.
+ An authenticated pull requires that you authenticate to Amazon ECR Public prior to the pull request. For more information, see [Registry authentication in Amazon ECR public](public-registry-auth.md).

**Note**  
For authenticated pulls, Amazon ECR Public requires that users have permission to make calls to the `ecr-public:GetAuthorizationToken` and `sts:GetServiceBearerToken` API through an IAM policy before they can authenticate to Amazon ECR Public and pull an image from a public repository.

**To pull a public image from the Amazon ECR Public Gallery**

1. Identify the image to pull. You can view the available public repositories on the Amazon ECR Public Gallery at [https://gallery.ecr.aws](https://gallery.ecr.aws).

1. For authenticated pulls, you must authenticate your Docker client to the Amazon ECR public registry. Authentication tokens are valid for 12 hours. For more information, see [Registry authentication in Amazon ECR public](public-registry-auth.md).
**Note**  
For unauthenticated pulls, you can skip this step.

1. Pull the image using the **docker pull** command. The image name format should be `{{registry_alias}}/{{repository}}[:{{tag}}]` to pull by tag, or `{{registry_alias}}/{{repository}}[@{{digest}}]` to pull by digest.

   ```
   docker pull public.ecr.aws/{{registry_alias}}/repository:tag
   ```

## Pulling an image from a premium repository
<a name="public-premium-pull"></a>

To pull images from a premium repository, your account must be entitled to one of the AWS Marketplace products that's associated with the repository. You can find premium repositories and purchase products on the Amazon ECR Public Gallery. After you purchase, you can pull right away. Pulls from premium repositories must be authenticated; anonymous pulls aren't supported. Amazon ECR Public checks entitlements on each pull.

The principal that pulls a premium image needs permission for the `ecr-public:GetPremiumImage` action on the entitled repository ARN. For an example policy, see [Required IAM permissions for pulling premium images](security_iam_id-based-policy-examples.md#public-premium-pull-iam). To view your entitled repositories and agreements on the Amazon ECR Public Gallery, see [Viewing your premium subscriptions in the Amazon ECR Public Gallery](security_iam_id-based-policy-examples.md#public-premium-gallery-iam).

**To pull an image from a premium repository**

1. (Optional) List the premium repositories that your account is entitled to. The response includes the entitled repository ARN and repository URI for each repository.

   ```
   aws ecr-public describe-entitled-repositories --region us-east-1
   ```

   To list images or tags in an entitled repository, use the **describe-entitled-images** or **describe-entitled-image-tags** command.

1. Authenticate your Docker client to the premium endpoint.

   ```
   aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin ecr-premium.aws.com
   ```

1. Pull the image.

   ```
   docker pull ecr-premium.aws.com/{{registry_alias}}/{{repository_name}}:{{tag}}
   ```

If your account isn't entitled to an associated product, or your entitlement has ended, the pull fails.

### Using pull through cache with premium repositories
<a name="public-premium-ptc"></a>

You can use an Amazon ECR pull through cache rule to cache premium images in your private registry. Create a pull through cache rule with the `ecr-premium.aws.com` upstream registry URL. The pull through cache uses your account's service-linked role, or a custom role that you provide, to authenticate to Amazon ECR Public and to verify your entitlement. For more information, see [Sync an upstream registry with an Amazon ECR private registry](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html) in the *Amazon Elastic Container Registry User Guide*.