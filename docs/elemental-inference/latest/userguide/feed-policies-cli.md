

# Managing policies using the CLI

You can use the Elemental Inference API to attach, retrieve, and delete feed policies.

## Attaching a policy (PutFeedPolicy)
<a name="feed-policies-cli-put"></a>

Use `PutFeedPolicy` to attach or replace a resource-based policy on a feed. If a policy already exists on the feed, this operation replaces it.

```
aws elementalinference put-feed-policy \
  --id <{{feed-id}}> \
  --policy '{"Version":"2012-10-17","Statement":[{"Sid":"AllowMediaTailorGetMetadata","Effect":"Allow","Principal":{"Service":"mediatailor.amazonaws.com"},"Action":"elemental-inference:GetMetadata","Resource":"arn:aws:elemental-inference:<{{region}}>:<{{account-id}}>:feed/<{{feed-id}}>","Condition":{"StringEquals":{"aws:SourceAccount":"<{{account-id}}>"},"ArnLike":{"aws:SourceArn":"arn:aws:mediatailor:<{{region}}>:<{{account-id}}>:playbackConfiguration/*"}}}]}'
```

## Retrieving a policy (GetFeedPolicy)
<a name="feed-policies-cli-get"></a>

Use `GetFeedPolicy` to retrieve the resource-based policy attached to a feed.

```
aws elementalinference get-feed-policy \
  --id <{{feed-id}}>
```

The response contains the policy document as a JSON string. The returned document is the policy that you attached, reformatted by Elemental Inference: its spacing and line breaks can differ from the text that you submitted, and it can be longer than 2,048 characters. To check whether a feed has the policy that you attached, compare the parsed JSON documents instead of the text. The following example response shows the policy from the preceding example, with example values for the Region, account ID, and feed ID:

```
{
    "policy": "{\n  \"Version\" : \"2012-10-17\",\n  \"Statement\" : [ {\n    \"Sid\" : \"AllowMediaTailorGetMetadata\",\n    \"Effect\" : \"Allow\",\n    \"Principal\" : {\n      \"Service\" : \"mediatailor.amazonaws.com\"\n    },\n    \"Action\" : \"elemental-inference:GetMetadata\",\n    \"Resource\" : \"arn:aws:elemental-inference:us-west-2:111122223333:feed/abc123\",\n    \"Condition\" : {\n      \"StringEquals\" : {\n        \"aws:SourceAccount\" : \"111122223333\"\n      },\n      \"ArnLike\" : {\n        \"aws:SourceArn\" : \"arn:aws:mediatailor:us-west-2:111122223333:playbackConfiguration/*\"\n      }\n    }\n  } ]\n}"
}
```

To change a feed's policy, edit the returned document and attach it with `PutFeedPolicy`. The 2,048-character limit includes spaces and line breaks, so a returned document can be too long to attach unchanged. If it is, remove the spaces and line breaks between its elements before you attach it. Removing them doesn't change the policy.

## Deleting a policy (DeleteFeedPolicy)
<a name="feed-policies-cli-delete"></a>

Use `DeleteFeedPolicy` to remove the resource-based policy from a feed. After you delete the policy, accounts and services that the policy previously authorized can no longer access the feed.

```
aws elementalinference delete-feed-policy \
  --id <{{feed-id}}>
```