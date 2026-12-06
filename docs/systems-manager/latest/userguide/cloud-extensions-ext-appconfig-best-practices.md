

# Best practices for the AWS AppConfig extension in AWS Systems Manager Cloud Extensions

Use the following practices to get fast, current configurations from the AWS AppConfig extension.

1. **Prefetch the configurations that you read at startup** – List them in **Prefetch list**, so that the first request doesn't wait for AWS AppConfig.

1. **Choose the poll interval deliberately** – A longer interval makes fewer calls to AWS AppConfig, and a shorter interval picks up deployments sooner.

1. **Approve only the capabilities that you need** – Review the capabilities, and clear the capabilities that you don't need.

1. **Use `revision` to detect changes** – For `GetConfiguration`, compare the `revision` of two responses instead of comparing the content.