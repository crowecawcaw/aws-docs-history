

# Tag a Data Hub dataset to control access

A tag is a label that you assign to an AWS resource. Each tag has a key and an optional value. Tags on a dataset are standard AWS tags with your own keys. The `aws:ResourceTag`, `aws:RequestTag`, and `aws:TagKeys` condition keys in an IAM policy match on them. Use tags to scope access to a dataset without naming its ARN.

**To tag a Data Hub dataset**

1. Open the [AWS Billing and Cost Management console](https://console.aws.amazon.com/billing/home#/bills) in the account that holds the dataset, and choose **Data Hub** in the navigation pane.

1. On the **Data Hub** page, choose the dataset name.

1. On the **Tags** card, choose **Manage tags**.

1. Choose **Add new tag**. Enter a key and, optionally, a value.

1. Choose **Save changes**.

**Note**  
You can add tags when you create the dataset and change them afterward. The `aws:` prefix is reserved, so a request with a key that starts with `aws:` fails, and a create request with such a key creates no dataset. A tag key holds 1 to 128 characters, a value up to 256, and a dataset can have up to 50 tags.