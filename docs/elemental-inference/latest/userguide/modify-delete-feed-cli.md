

# Revising using the CLI

To add outputs to a feed when you associate a resource with it, use `AssociateFeed`. An existing output that the request leaves out isn't changed. To remove an output, use `UpdateFeed`. An `UpdateFeed` request sets the feed's outputs to the outputs in the request, so include every output that you want to keep, and leave out the output that you want to remove.

For information about the differences between these two operations and about which operation to use for specific changes, see [AssociateFeed](https://docs.aws.amazon.com/elemental-inference/latest/APIReference/API_AssociateFeed.html) and [UpdateFeed](https://docs.aws.amazon.com/elemental-inference/latest/APIReference/API_UpdateFeed.html) in the *AWS Elemental Inference API Reference*.

With `UpdateFeed`, you can't change the type of an existing output. The request fails with a validation error, and the feed doesn't change. To replace an output with one of another type, send an `UpdateFeed` request that keeps the existing outputs and adds an output with a new name and the new type. Then send a request that leaves out the output that you're replacing.

`UpdateFeed` also replaces the feed's access role. Before you send an `UpdateFeed` request, run `get-feed` for the feed. If the feed has an access role, the response includes its ARN in `accessRoleArn`.
+ To keep the role, resend that ARN with `--access-role-arn`.
+ To use a different role, specify its ARN with `--access-role-arn`. For information about the role, see [Setting up the access role](functions-prerequisites-access-role.md).
+ To remove the role, leave out `--access-role-arn`. You can remove it only if no output in the request needs a role, such as a smart crop output that uses graphic composition or a function output whose function invokes a model. Otherwise, the request fails with a validation error, and the feed doesn't change.

After the update, run `get-feed` again to confirm the feed's access role.