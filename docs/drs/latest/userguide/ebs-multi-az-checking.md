

# Checking Multi-AZ support

To check that a source server has Multi-AZ support, use the AWS Elastic Disaster Recovery console or the AWS CLI.

**To check Multi-AZ support (console)**

1. Open the AWS Elastic Disaster Recovery console.

1. In the navigation pane, choose **Source servers**.

1. Choose the source server.

1. Choose the **Server info** tab.

1. Verify that **Multi-AZ enabled** shows **Yes**. If the field is not shown, the source server does not have Multi-AZ support.

**To check Multi-AZ support (AWS CLI)**
+ Run the following AWS CLI command. Replace `s-{{EXAMPLE1}}` with the ID of your source server.

  ```bash
  aws drs describe-source-servers \
      --filters '{"sourceServerIDs": ["s-{{EXAMPLE1}}"]}' \
      --query 'items[0].multiAzEnabledType'
  ```

  If the source server has Multi-AZ support, the command prints `"MULTI_AZ_ENABLED_VOLUME"`. Otherwise, it prints `null`.