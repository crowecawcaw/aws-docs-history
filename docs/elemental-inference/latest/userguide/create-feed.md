

# Step A: Create the feed in Elemental Inference

When you create a feed, you can include the features (outputs) that you want to use. The console requires you to select at least one feature when you create the feed. With the AWS CLI or the API, you must include the list of outputs (`--outputs` in the AWS CLI), but the list can be empty, and you can add outputs later. After you've created the feed, you must associate a source media (resource) with it.

You can create an Elemental Inference feed using the Elemental Inference console or the AWS CLI. 

**Topics**
+ [Creating using the console](create-feed-console.md)
+ [Creating using the CLI](create-feed-cli.md)
+ [Configuring each feature](create-feed-outputs.md)