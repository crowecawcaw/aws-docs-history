

# Clean up resources

1. **Delete your sessions.** List them and delete the ones you own. Stop each self-hosted exec server.

1. **Delete saved agents** you no longer need.

1. **Save files.** Copy outputs you want to keep from your buckets or workspaces. Deleting a session doesn't delete them, but deleting a stack can.

1. **Delete example stacks**, emptying their buckets first. Delete `bma-examples-image` last.

1. **Delete the session role and caller policy** when no other sessions use them.

1. **Check what's left** – NAT gateways, AgentCore Runtimes, ECR images, CloudWatch log groups, and S3 buckets.

Run these commands from the examples directory, with your deployment profile.

```bash
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)

# Empty the buckets first; CloudFormation can't delete a non-empty bucket.
aws s3 rm "s3://bma-examples-${ACCOUNT}-${AWS_REGION}" --recursive
python3 s3-files/cleanup.py

# Delete the example stacks and the bma-examples-<account>-<region> setup stack,
# waiting for each so the shared image isn't removed while a Runtime still uses it.
for s in bma-agentcore-runtime bma-web-search bma-incident-investigation bma-contract-review \
    bma-scheduled-agent bma-github-repo-agent "bma-examples-${ACCOUNT}-${AWS_REGION}"; do
  aws cloudformation delete-stack --stack-name "$s"
  aws cloudformation wait stack-delete-complete --stack-name "$s"
done

# Delete the shared image stack last.
aws cloudformation delete-stack --stack-name bma-examples-image
```