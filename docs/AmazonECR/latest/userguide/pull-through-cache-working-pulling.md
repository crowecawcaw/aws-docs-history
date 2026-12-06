

# Pulling an image with a pull through cache rule in Amazon ECR

The following examples show the command syntax to use when pulling an image using a pull through cache rule. If you receive an error pulling an upstream image using a pull through cache rule, see [Troubleshooting pull through cache issues in Amazon ECR](error-pullthroughcache.md) for the most common errors and how to resolve them.

Before you start working with your pull through cache rules, verify that you have the proper IAM permissions. For more information, see [IAM permissions required to sync an upstream registry with an Amazon ECR private registry](pull-through-cache-iam.md).

**Note**  
The following examples use the default Amazon ECR repository namespace values that the AWS Management Console uses. Ensure that you use the Amazon ECR private repository URI that you've configured.

## For Amazon ECR Public
<a name="w2aac30c33b9b1"></a>

```
docker pull {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{ecr-public}}/{{repository_name/image_name:tag}}
```

## For Amazon ECR Public premium repositories
<a name="w2aac30c33b9b3"></a>

Include the publisher's registry alias in the path.

```
docker pull {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{ecr-premium}}/{{publisher-alias}}/{{repository_name}}:{{tag}}
```

Consider the following when you pull premium images:
+ The first pull succeeds only if the entitled account has an active AWS Marketplace subscription that includes the repository. If the roles are set up correctly but the pull returns `NAME_UNKNOWN` or not found, check the subscription and the image path.
+ If the first pull returns not found, wait briefly and pull again.
+ If the subscription ends, images that are already cached stay in your private registry and you can still pull them. Pull through cache no longer refreshes them from the upstream.

## Kubernetes container registry
<a name="w2aac30c33b9b5"></a>

```
docker pull {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{kubernetes}}/{{repository_name/image_name:tag}}
```

## Quay
<a name="w2aac30c33b9b7"></a>

```
docker pull {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{quay}}/{{repository_name/image_name:tag}}
```

## Docker Hub
<a name="w2aac30c33b9b9"></a>

For Docker Hub official images:

```
docker pull {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/docker-hub/library/{{image_name:tag}}
```

**Note**  
For Docker Hub official images, the `/library` prefix must be included. For all other Docker Hub repositories, you should omit the `/library` prefix.

For all other Docker Hub images:

```
docker pull {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{docker-hub}}/{{repository_name/image_name:tag}}
```

## GitHub Container Registry
<a name="w2aac30c33b9c11"></a>

```
docker pull {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{github}}/{{repository_name/image_name:tag}}
```

## Microsoft Azure Container Registry
<a name="w2aac30c33b9c13"></a>

```
docker pull {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{azure}}/{{repository_name/image_name:tag}}
```

## GitLab Container Registry
<a name="w2aac30c33b9c15"></a>

```
docker pull {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{gitlab}}/{{repository_name/image_name:tag}}
```

## Chainguard Registry
<a name="w2aac30c33b9c17"></a>

```
docker pull {{aws_account_id}}.dkr.ecr.{{region}}.amazonaws.com/{{chainguard}}/{{repository_name/image_name:tag}}
```