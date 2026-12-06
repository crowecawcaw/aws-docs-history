

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Tagging campaigns

Tag a campaign to organize your campaigns and to control access with tag-based IAM policies. The campaign is the only Marketing API resource that you can tag, because it is the only one with an ARN. The ARN has this form:

```
arn:aws:partnercentral:us-east-1:{{account-id}}:catalog/{{catalog}}/campaign/{{campaign-id}}
```

The Marketing API supports the standard AWS tagging operations on a campaign:
+ **`TagResource`** — adds or replaces tags on a campaign. Supplying a key that already exists replaces its value.
+ **`UntagResource`** — removes tags from a campaign by key.
+ **`ListTagsForResource`** — returns the tags currently applied to a campaign.

A campaign holds up to 200 tags. A tag key that begins with `aws:` is reserved for AWS and is rejected. To tag a campaign as you create it, pass `Tags` to `CreateCampaign`.

The following JSON request body adds one tag to a campaign:

```json
{
    "ResourceArn": "arn:aws:partnercentral:us-east-1:111122223333:catalog/AWS/campaign/abc123def456",
    "Tags": [
        { "Key": "department", "Value": "marketing" }
    ]
}
```