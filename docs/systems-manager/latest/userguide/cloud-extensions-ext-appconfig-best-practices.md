

# Best practices for the AWS AppConfig extension in AWS Systems Manager Cloud Extensions

Use the following practices to get fast, current configurations from the AWS AppConfig extension.

1. **Prefetch the configurations that you read at startup** – List them in **Prefetch list**, so that the extension retrieves them in the background after it starts. Requests that arrive after the retrieval don't wait for AWS AppConfig. In a Lambda function, the first request after a cold start can still wait. For more information, see [Polls in Lambda functions](cloud-extensions-ext-appconfig-how-it-works.md#cloud-extensions-ext-appconfig-how-it-works-polls-in-lambda-functions).

1. **Choose the poll interval deliberately** – A longer interval makes fewer calls to AWS AppConfig, and a shorter interval picks up deployments sooner.

1. **Scope the IAM execution role to the configurations that you read** – Name each configuration in the policy of the role, and use `"*"` only for testing. With such a policy, a misspelled name returns `AccessDeniedException`. For more information, see [Required IAM permissions](cloud-extensions-ext-appconfig-prerequisites.md#cloud-extensions-ext-appconfig-prerequisites-required-iam-permissions).

1. **Use `revision` to detect changes** – For `GetConfiguration`, compare the `revision` of two responses instead of comparing the content.