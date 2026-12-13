

# Getting started with receiving and routing email

Set up [Mail Manager](eb.md) in Amazon Simple Email Service (Amazon SES), which lets you receive email, filter it, and route it to mailboxes, storage, or your applications. By the end of this page, you have an ingress endpoint that accepts email from your applications and mail servers, and each message is saved in an archive where you can find and read it. You pay for the email that you process and store.

After you set up Mail Manager, you can add more to it: [deliver or store the email](eb-rules-actions.md) somewhere else, scan it with [Email Add Ons](eb-addons.md), or [receive email from the internet](eb-ingress-open.md) for your domain.

## Before you begin
<a name="getting-started-mm-before"></a>
+ An AWS account. For more information, see [Getting started with an AWS account](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html).
+ The AWS CLI, installed and signed in, if you follow the AWS CLI steps. For instructions, see [Setting up the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-quickstart.html).
+ Permission to use SES. For more information, see [Identity and access management in Amazon SES](control-user-access.md).

Mail Manager resources belong to one AWS Region. To see the Region that your AWS CLI already uses, run `aws configure get region`.

If you use the AWS CLI, set this variable once, and replace `<YOUR_REGION>` with the Region for your Mail Manager resources, such as `us-east-1`. Run every command on this page in the same terminal window, because each step saves an ID that later steps use:

```bash
export AWS_REGION="<YOUR_REGION>"
```

**Tip**  
To run every AWS CLI step at once, use the script under [Run every step as one script](#getting-started-mm-script).

## Step 1: Create a traffic policy
<a name="getting-started-mm-traffic-policy"></a>

A [traffic policy](eb-filters.md) decides which email Mail Manager accepts. It has a default action, allow or deny, and policy statements that allow or deny email by its recipient address, the IP address of the sender, or the encryption of the connection. This step creates a traffic policy that accepts email sent over a connection encrypted with Transport Layer Security (TLS) version 1.2 or later, and denies everything else.

------
#### [ AWS CLI ]

Create the traffic policy with the following AWS CLI command:

```bash
TRAFFIC_POLICY_ID=$(aws mailmanager create-traffic-policy \
  --traffic-policy-name getting-started-policy \
  --default-action DENY \
  --policy-statements '[{"Action":"ALLOW","Conditions":[{"TlsExpression":{"Evaluate":{"Attribute":"TLS_PROTOCOL"},"Operator":"MINIMUM_TLS_VERSION","Value":"TLS1_2"}}]}]' \
  --query TrafficPolicyId --output text)
echo "$TRAFFIC_POLICY_ID"
```

The output is the traffic policy ID, which starts with `tp-`.

------
#### [ Console ]

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. Under **Mail Manager**, choose **Traffic policies**, and then choose **Create traffic policy**. Enter `getting-started-policy` as the name. Keep **Deny** for **Default action**.

1. Choose **Add new policy statement**, and choose **Allow** as its action. For the condition, select **TLS protocol version**, **Minimum version**, and **TLS 1.2**.

1. Choose **Create traffic policy**.

------

### Optional: Accept email by recipient domain or sender IP address
<a name="getting-started-mm-traffic-policy-conditions"></a>

A policy statement can match the recipient's address or the sender's IP address. For example, you can allow only email that is addressed to your domain, or only email from IP addresses that you trust. To add a policy statement, see [Creating traffic policies and policy statements in the SES console](eb-filters.md#eb-filters-create-console). For the conditions that you can use, see the [policy statement conditions](eb-filters.md#filter-conditions) reference.

### Optional: Scan email with Email Add Ons
<a name="getting-started-mm-traffic-policy-addons"></a>

[Email Add Ons](eb-addons.md) are security products from other vendors that check the sender or scan the content of your email. A traffic policy can deny email based on the result. To subscribe to one and use it in a policy statement, see [Using Email Add Ons in a traffic policy](eb-filters.md#eb-filters-addons).

**Important**  
An Email Add On is charged for the messages that it checks. For pricing, see [Amazon SES Pricing](https://aws.amazon.com/ses/pricing/).

For more information, see the following topics:
+ [How traffic policy evaluation works](eb-filters.md#eb-filters-how-it-works)
+ [Policy statement conditions](eb-filters.md#filter-conditions)
+ [Traffic policy examples](eb-filters.md#eb-filters-examples)

## Step 2: Create an archive
<a name="getting-started-mm-archive"></a>

An [archive](eb-archiving.md) stores copies of email so that you can search for a message and read it. You pay for the amount of email that it stores. This step creates an archive that keeps each message for six months.

------
#### [ AWS CLI ]

Create the archive with the following AWS CLI commands. The name ends with the date and time, because an archive name can't be used again for 30 days after you delete the archive:

```bash
ARCHIVE_NAME="getting-started-$(date +%Y%m%d-%H%M%S)"

ARCHIVE_ID=$(aws mailmanager create-archive \
  --archive-name "$ARCHIVE_NAME" \
  --retention RetentionPeriod=SIX_MONTHS \
  --query ArchiveId --output text)
echo "$ARCHIVE_ID"
```

The output is the archive ID, which starts with `a-`.

------
#### [ Console ]

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. Under **Mail Manager**, choose **Email archiving**, and then choose the **Manage archives** tab.

1. Choose **Create archive**. For **Archive name**, enter a name that starts with `getting-started-`, such as `getting-started-20260115`. An archive name can't be used again for 30 days after you delete the archive. For **Retention period**, choose **6 months**. Then choose **Create archive**.

------

For more information, see the following topics:
+ [How email enters an archive](eb-archiving.md#eb-archiving-how-it-works)
+ [Searching, exporting, and managing archives](eb-archiving.md#eb-archiving-console)

## Step 3: Create a rule set
<a name="getting-started-mm-rule-set"></a>

A [rule set](eb-rules.md) defines how Mail Manager processes the email that it accepts. It is a list of rules, and each rule has conditions that select email and actions to run on that email. This step creates a rule set with one rule that saves every message to the archive from Step 2.

------
#### [ AWS CLI ]

Create the rule set with the following AWS CLI command:

```bash
RULE_SET_ID=$(aws mailmanager create-rule-set \
  --rule-set-name getting-started-rules \
  --rules "[{\"Name\":\"archive-all\",\"Actions\":[{\"Archive\":{\"TargetArchive\":\"$ARCHIVE_ID\"}}]}]" \
  --query RuleSetId --output text)
echo "$RULE_SET_ID"
```

The output is the rule set ID, which starts with `rs-`.

------
#### [ Console ]

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. Under **Mail Manager**, choose **Rule sets**, and then choose **Create rule set**. Enter `getting-started-rules` as the name, and choose **Create rule set**.

1. On the page for the new rule set, choose **Edit**, and then choose **Create new rule**. Enter `archive-all` as the rule name.

1. Choose **Add new action**, and then choose **Archive**. Select the archive that you created in Step 2.

1. Choose **Save rule set**.

------

### Optional: Deliver or store email somewhere else
<a name="getting-started-mm-rule-set-actions"></a>

A rule can run several actions on the same message. To add actions to the rule that you created, see [Create and manage rule sets](eb-rules-setup.md). You can add the following actions:
+ [Send to internet](eb-rules-actions.md#eb-rules-actions-send): deliver the message to its recipients through SES.
+ [SMTP relay](eb-rules-actions.md#eb-rules-actions-relay): pass the message to Google Workspace, Microsoft 365, or your own mail server.
+ [Deliver to mailbox](eb-rules-actions.md#eb-rules-actions-deliver-to-mailbox): put the message in an Amazon WorkMail mailbox.
+ [Write to S3](eb-rules-actions.md#eb-rules-actions-write-to-s3): save the message to an Amazon S3 bucket.
+ [Invoke Lambda function](eb-rules-actions.md#eb-rules-actions-invoke-lambda): run your own code on the message.

**Important**  
Actions that use another AWS service, such as Amazon S3 or AWS Lambda, are charged by that service for what you use. For pricing, see the pricing page of that service.

For more information, see the following topics:
+ [How rule sets process email](eb-rules.md#eb-rules-how-it-works)
+ [Rule conditions](eb-rules.md#rule-conditions)
+ [Rule actions](eb-rules-actions.md)

## Step 4: Create an ingress endpoint
<a name="getting-started-mm-ingress"></a>

An [ingress endpoint](eb-ingress.md) is the server address that receives email for you. It applies a traffic policy to each incoming message, and then runs a rule set on the messages that it accepts. This step creates an [authenticated ingress endpoint](eb-ingress-auth.md), where your applications and mail servers sign in with a password to send email, and it assigns the traffic policy and rule set that you created.

------
#### [ AWS CLI ]

Create a password for the endpoint, and then create the ingress endpoint, with the following AWS CLI commands:

```bash
SMTP_PASSWORD="Mm1-$(openssl rand -hex 16)"

INGRESS_POINT_ID=$(aws mailmanager create-ingress-point \
  --ingress-point-name getting-started-ingress \
  --type AUTH \
  --ingress-point-configuration "SmtpPassword=$SMTP_PASSWORD" \
  --rule-set-id "$RULE_SET_ID" \
  --traffic-policy-id "$TRAFFIC_POLICY_ID" \
  --query IngressPointId --output text)
echo "$INGRESS_POINT_ID"
```

The output is the ingress endpoint ID, which starts with `inp-`. The password exists only in the `SMTP_PASSWORD` variable of this terminal window, and you can't read it back from Mail Manager later. Save it in a password manager now. To show it, run `echo "$SMTP_PASSWORD"`.

Then check that the endpoint is ready, and get its address, with the following AWS CLI command:

```bash
aws mailmanager get-ingress-point --ingress-point-id "$INGRESS_POINT_ID" \
  --query '{Status:Status,Address:ARecord}'
```

```json
{
    "Status": "ACTIVE",
    "Address": "890123abcdef.ghijk.mail-manager-smtp.amazonaws.com"
}
```

The endpoint is ready when `Status` is `ACTIVE`. While it is `PROVISIONING`, run the command again.

------
#### [ Console ]

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. Under **Mail Manager**, choose **Ingress endpoints**, and then choose **Create ingress endpoint**. Enter `getting-started-ingress` as the name.

1. For **Type**, choose **Authenticated**. Keep **SMTP password** for **Authentication type**, and enter a password in the **SMTP password** field. The password must have 8–64 characters, with at least one uppercase letter, one lowercase letter, one number, and one special character. Save it in a password manager: you can't read it back from Mail Manager later.

1. Select `getting-started-rules` as the rule set and `getting-started-policy` as the traffic policy. Keep the other settings, and choose **Create ingress endpoint**.

1. On the page for the new endpoint, reload the page until **Ingress endpoint status** shows that the endpoint is active. Copy the **ARecord** value, which is the address of the endpoint, and the **Username** value. You need both for Step 5.

------

### Optional: Receive email from the internet for your domain
<a name="getting-started-mm-ingress-open"></a>

An [open ingress endpoint](eb-ingress-open.md) accepts email from any mail server on the internet. With a mail exchanger (MX) record in your domain's Domain Name System (DNS) settings, it receives the email that people send to your domain. To set one up, see [Receiving email through public endpoints](eb-ingress.md#eb-ingress-a-record).

**Important**  
An open ingress endpoint is charged every month for as long as it exists, even when it receives no email. For pricing, see [Amazon SES Pricing](https://aws.amazon.com/ses/pricing/).

For more information, see the following topics:
+ [Ingress endpoint types](eb-ingress.md#eb-ingress-types)
+ [Authenticated ingress endpoints](eb-ingress-auth.md)
+ [TLS policies for ingress endpoints](eb-ingress.md#eb-ingress-tls-policy)

## Step 5: Send a test email
<a name="getting-started-mm-send"></a>

Applications and mail servers send email to an ingress endpoint with Simple Mail Transfer Protocol (SMTP). This step sends one message to your endpoint with `curl`, which comes with most operating systems.

First, set the three values that `curl` needs:

------
#### [ AWS CLI ]

Get the address of your endpoint with the following AWS CLI command. The ingress endpoint ID and the password are already set from Step 4:

```bash
ADDRESS=$(aws mailmanager get-ingress-point --ingress-point-id "$INGRESS_POINT_ID" \
  --query ARecord --output text)
```

------
#### [ Console ]

In a terminal window, set the values that you copied in Step 4. Replace `<YOUR_USERNAME>` with the **Username** value, which starts with `inp-`, and `<YOUR_ARECORD>` with the **ARecord** value. The last command asks for the password, so that it isn't saved in your command history:

```bash
INGRESS_POINT_ID="<YOUR_USERNAME>"
ADDRESS="<YOUR_ARECORD>"
printf 'SMTP password: '; read -r -s SMTP_PASSWORD
```

------

Then write a short message to a file, and send it with the following commands:

```bash
printf 'From: sender@example.com\nTo: test@example.com\nSubject: Hello Mail Manager\n\nIt works.\n' > message.txt

curl --silent --show-error --connect-timeout 20 --ssl-reqd \
  --url "smtp://$ADDRESS:587" \
  --user "$INGRESS_POINT_ID:$SMTP_PASSWORD" \
  --mail-from sender@example.com \
  --mail-rcpt test@example.com \
  --upload-file message.txt
```

The `curl` command prints nothing when the endpoint accepts the message. If it reports one of the following errors, do the following:
+ Login denied: check the user name and the password.
+ Could not resolve host: the address of the new endpoint wasn't ready yet. Your computer can take several minutes to look it up again. Then run the command again.
+ Timeout: your network blocks outgoing email connections. Run the command from another network.

### Optional: Send from your application or mail server
<a name="getting-started-mm-send-settings"></a>

To send email to the endpoint from an application or a mail server, enter the following SMTP settings there:


| Setting | Value | 
| --- | --- | 
| Server | The address of your ingress endpoint | 
| Port | `587` | 
| Encryption | STARTTLS | 
| User name | The ingress endpoint ID, which starts with `inp-` | 
| Password | The SMTP password from Step 4 | 

**Important**  
This setup archives each message and doesn't deliver it to its recipients. To deliver email, first add a delivery action to the rule set. See [Optional: Deliver or store email somewhere else](#getting-started-mm-rule-set-actions).

For more information, see [Connecting to an authenticated ingress point](eb-ingress-auth.md#eb-ingress-auth-connection).

## Step 6: Find the email in the archive
<a name="getting-started-mm-test"></a>

The rule from Step 3 saved the message to your archive. This step searches the archive for it. A new message can take a few minutes to appear.

------
#### [ AWS CLI ]

Search the archive for email from the last hour with the following AWS CLI commands:

```bash
SEARCH_ID=$(aws mailmanager start-archive-search \
  --archive-id "$ARCHIVE_ID" \
  --from-timestamp "$(( $(date +%s) - 3600 ))" \
  --to-timestamp "$(date +%s)" \
  --max-results 10 \
  --query SearchId --output text)

aws mailmanager get-archive-search --search-id "$SEARCH_ID" --query Status.State --output text
```

The output is the state of the search. If it is `QUEUED` or `RUNNING`, run the last command again. When it is `COMPLETED`, get the results with the following AWS CLI command:

```bash
aws mailmanager get-archive-search-results --search-id "$SEARCH_ID" \
  --query 'Rows[].{From:From,To:To,Subject:Subject,MessageId:ArchivedMessageId}'
```

```json
[
    {
        "From": "sender@example.com",
        "To": "test@example.com",
        "Subject": "Hello Mail Manager",
        "MessageId": "0123456789abcdef"
    }
]
```

If the list is empty, run the three commands again.

------
#### [ Console ]

1. Sign in to the AWS Management Console and open the Amazon SES console at [https://console.aws.amazon.com/ses/](https://console.aws.amazon.com/ses/).

1. Under **Mail Manager**, choose **Email archiving**. On the **Search archive** tab, select your archive for **Archive**, keep the date range, and choose **Search**.

1. To read the message, select it in the results and choose **View details**. If the results are empty, search again.

------

Your message in the results means that the setup works: the endpoint accepted the message, and the rule archived it.

**Important**  
This rule set archives email. To also deliver each message to its recipients, add a delivery action before you send real email through the endpoint. See [Optional: Deliver or store email somewhere else](#getting-started-mm-rule-set-actions).

## Run every step as one script
<a name="getting-started-mm-script"></a>

Save this script as `setup-mail-manager.sh` and run `bash setup-mail-manager.sh`. It uses the Region that your AWS CLI is set to and runs Steps 1–6 in order. It prints the address and the user name of your endpoint, and it saves them with the password in the file `mail-manager-credentials.txt`, which only you can read. If a run stops before it creates the ingress endpoint, run the script again: it keeps what already exists. If it stops at the test email, send the email with the commands in Step 5.

### setup-mail-manager.sh
<a name="getting-started-mm-script-code"></a>

```bash
#!/usr/bin/env bash
# Set up Amazon SES Mail Manager with the resources on this page.
set -euo pipefail
# Optional: labels these requests so that you can trace them in CloudTrail. You can delete this line.
export AWS_SDK_UA_APP_ID=${AWS_SDK_UA_APP_ID:-AWSDocs-SES-GettingStarted-MailManager}

export AWS_REGION=${AWS_REGION:-${AWS_DEFAULT_REGION:-$(aws configure get region)}}
if [ -z "$AWS_REGION" ]; then
  echo "Stopped: an AWS Region is required. Set AWS_REGION and run this script again." >&2
  exit 1
fi
echo "Setting up Mail Manager in $AWS_REGION."

# Find a resource from an earlier run by name, so that a rerun keeps what already exists.
find_id() {  # list command, JMESPath query
  aws mailmanager "$1" --query "$2" --output text
}

# The endpoint password can't be read back, so stop if the endpoint already exists.
if [ -n "$(find_id list-ingress-points "IngressPoints[?IngressPointName=='getting-started-ingress'].IngressPointId")" ]; then
  echo "Stopped: getting-started-ingress already exists in $AWS_REGION. To start again, follow Clean up resources first." >&2
  exit 1
fi

# Step 1: a traffic policy that accepts email over TLS 1.2 or later and refuses everything else.
printf 'Step 1 of 6: Creating a traffic policy... '
TRAFFIC_POLICY_ID=$(find_id list-traffic-policies "TrafficPolicies[?TrafficPolicyName=='getting-started-policy'].TrafficPolicyId | [0]")
if [ "$TRAFFIC_POLICY_ID" = "None" ]; then
  TRAFFIC_POLICY_ID=$(aws mailmanager create-traffic-policy --traffic-policy-name getting-started-policy \
    --default-action DENY \
    --policy-statements '[{"Action":"ALLOW","Conditions":[{"TlsExpression":{"Evaluate":{"Attribute":"TLS_PROTOCOL"},"Operator":"MINIMUM_TLS_VERSION","Value":"TLS1_2"}}]}]' \
    --query TrafficPolicyId --output text)
fi
echo "$TRAFFIC_POLICY_ID"

# Step 2: an archive that keeps each message for six months. The name ends with the date and
# time, because an archive name can't be used again for 30 days after the archive is deleted.
printf 'Step 2 of 6: Creating an archive... '
ARCHIVE_ID=$(find_id list-archives "Archives[?starts_with(ArchiveName, 'getting-started-') && ArchiveState=='ACTIVE'].ArchiveId | [0]")
if [ "$ARCHIVE_ID" = "None" ]; then
  ARCHIVE_ID=$(aws mailmanager create-archive --archive-name "getting-started-$(date +%Y%m%d-%H%M%S)" \
    --retention RetentionPeriod=SIX_MONTHS --query ArchiveId --output text)
fi
echo "$ARCHIVE_ID"

# Step 3: a rule set with one rule that saves every message to the archive.
printf 'Step 3 of 6: Creating a rule set... '
RULE_SET_ID=$(find_id list-rule-sets "RuleSets[?RuleSetName=='getting-started-rules'].RuleSetId | [0]")
if [ "$RULE_SET_ID" = "None" ]; then
  RULE_SET_ID=$(aws mailmanager create-rule-set --rule-set-name getting-started-rules \
    --rules "[{\"Name\":\"archive-all\",\"Actions\":[{\"Archive\":{\"TargetArchive\":\"$ARCHIVE_ID\"}}]}]" \
    --query RuleSetId --output text)
fi
echo "$RULE_SET_ID"

# Step 4: an ingress endpoint that asks for a password. An authenticated endpoint has no monthly charge.
printf 'Step 4 of 6: Creating an ingress endpoint... '
SMTP_PASSWORD="Mm1-$(openssl rand -hex 16)"
INGRESS_POINT_ID=$(aws mailmanager create-ingress-point --ingress-point-name getting-started-ingress \
  --type AUTH --ingress-point-configuration "SmtpPassword=$SMTP_PASSWORD" \
  --rule-set-id "$RULE_SET_ID" --traffic-policy-id "$TRAFFIC_POLICY_ID" \
  --query IngressPointId --output text)
for i in $(seq 60); do
  STATUS=$(aws mailmanager get-ingress-point --ingress-point-id "$INGRESS_POINT_ID" --query Status --output text) || STATUS=
  [ "$STATUS" = "ACTIVE" ] && break
  sleep 5
done
if [ "$STATUS" != "ACTIVE" ]; then
  echo "Stopped: the ingress endpoint is not active after 5 minutes." >&2
  exit 1
fi
ADDRESS=$(aws mailmanager get-ingress-point --ingress-point-id "$INGRESS_POINT_ID" --query ARecord --output text)
echo "$INGRESS_POINT_ID"
# Save the endpoint details in a file that only you can read. The password can't be read back later.
( umask 077; printf 'Endpoint address: %s\nSMTP user name: %s\nSMTP password: %s\n' \
  "$ADDRESS" "$INGRESS_POINT_ID" "$SMTP_PASSWORD" > mail-manager-credentials.txt )
echo
echo "  Endpoint address: $ADDRESS"
echo "  SMTP user name:   $INGRESS_POINT_ID"
echo "  The SMTP password is saved in mail-manager-credentials.txt, readable only by you."
echo "  Move it to a password manager, and then delete the file."
echo

# Step 5: send a test message to the endpoint with SMTP.
printf 'Step 5 of 6: Sending a test email... '
MESSAGE=$(mktemp)
printf 'From: sender@example.com\nTo: test@example.com\nSubject: Hello Mail Manager\n\nIt works.\n' > "$MESSAGE"
send_test() {
  curl --silent --show-error --connect-timeout 20 --ssl-reqd --url "smtp://$ADDRESS:587" \
    --user "$INGRESS_POINT_ID:$SMTP_PASSWORD" --mail-from sender@example.com --mail-rcpt test@example.com \
    --upload-file "$MESSAGE" 2> "$MESSAGE.err"
}
# A new endpoint's address takes a few seconds to appear in DNS, and a lookup that fails is
# remembered for several minutes. So wait first, and try again only for that error (curl exit code 6).
sleep 15
RC=0; send_test || RC=$?
for i in $(seq 6); do
  [ "$RC" = "6" ] || break
  sleep 10
  RC=0; send_test || RC=$?
done
if [ "$RC" != "0" ]; then
  cat "$MESSAGE.err" >&2
  rm -f "$MESSAGE" "$MESSAGE.err"
  echo "Setup is complete, but the test email wasn't sent. If curl reported a timeout, your network blocks" >&2
  echo "outgoing email connections. Send the test email from another network with the command in Step 5." >&2
  exit 1
fi
rm -f "$MESSAGE" "$MESSAGE.err"
echo "done"

# Step 6: look for the message in the archive, for up to 5 minutes.
printf 'Step 6 of 6: Finding the email in the archive... '
for i in $(seq 30); do
  SEARCH_ID=$(aws mailmanager start-archive-search --archive-id "$ARCHIVE_ID" \
    --from-timestamp "$(( $(date +%s) - 3600 ))" --to-timestamp "$(date +%s)" --max-results 10 \
    --query SearchId --output text)
  for j in $(seq 30); do
    STATE=$(aws mailmanager get-archive-search --search-id "$SEARCH_ID" --query Status.State --output text) || STATE=
    [ "$STATE" = "COMPLETED" ] && break
    sleep 2
  done
  FOUND=0
  if [ "$STATE" = "COMPLETED" ]; then
    FOUND=$(aws mailmanager get-archive-search-results --search-id "$SEARCH_ID" --query 'length(Rows)' --output text)
  fi
  [ "$FOUND" != "0" ] && break
  sleep 10
done
if [ "$FOUND" = "0" ]; then
  echo "The endpoint accepted the test email, but it isn't in the archive after 5 minutes. Search again later with the commands in Step 6." >&2
  exit 1
fi
echo "done"
echo "Setup complete. Mail Manager accepted the test email and saved it to archive $ARCHIVE_ID."
```

## What's in your account when you finish
<a name="getting-started-mm-result"></a>


| Item | State after setup | 
| --- | --- | 
| [Traffic policy](eb-filters.md) | `getting-started-policy`, which accepts email over TLS 1.2 or later and denies everything else | 
| [Archive](eb-archiving.md) | An archive with a name that starts with `getting-started-`, which keeps email for six months | 
| [Rule set](eb-rules.md) | `getting-started-rules`, with one rule that archives every message | 
| [Ingress endpoint](eb-ingress.md) | `getting-started-ingress`, authenticated and active | 

## Clean up resources
<a name="getting-started-mm-clean-up"></a>

To avoid ongoing charges, delete the resources that you created on this page when you no longer need them. For current pricing, see [Amazon SES Pricing](https://aws.amazon.com/ses/pricing/). In the Amazon SES console, delete them under **Mail Manager** in this order: the ingress endpoint, the rule set, the traffic policy, and then the archive. Each delete dialog asks you to type `confirm`.

### Delete the resources with the AWS CLI
<a name="getting-started-mm-clean-up-steps"></a>

Run all the commands in this section in the same terminal window. They work in a new window, because the first commands look up the IDs. First, look up the IDs of the resources by name with the following AWS CLI commands:

```bash
INGRESS_POINT_ID=$(aws mailmanager list-ingress-points --output text \
  --query "IngressPoints[?IngressPointName=='getting-started-ingress'].IngressPointId")
RULE_SET_ID=$(aws mailmanager list-rule-sets --output text \
  --query "RuleSets[?RuleSetName=='getting-started-rules'].RuleSetId")
TRAFFIC_POLICY_ID=$(aws mailmanager list-traffic-policies --output text \
  --query "TrafficPolicies[?TrafficPolicyName=='getting-started-policy'].TrafficPolicyId")
ARCHIVE_ID=$(aws mailmanager list-archives --output text \
  --query "Archives[?starts_with(ArchiveName, 'getting-started-') && ArchiveState=='ACTIVE'].ArchiveId | [0]")
echo "$INGRESS_POINT_ID $RULE_SET_ID $TRAFFIC_POLICY_ID $ARCHIVE_ID"
```

The output is four IDs. Delete the ingress endpoint first with the following AWS CLI commands, because it uses the other resources:

```bash
aws mailmanager delete-ingress-point --ingress-point-id "$INGRESS_POINT_ID"

aws mailmanager list-ingress-points --query 'IngressPoints[].IngressPointName'
```

The second command lists your ingress endpoints. Run it again until `getting-started-ingress` is no longer in the list, which takes less than a minute. Then delete the rule set, the traffic policy, and the archive with the following AWS CLI commands. The last command removes the test message file, and the credentials file if you ran the script:

```bash
aws mailmanager delete-rule-set --rule-set-id "$RULE_SET_ID"

aws mailmanager delete-traffic-policy --traffic-policy-id "$TRAFFIC_POLICY_ID"

aws mailmanager delete-archive --archive-id "$ARCHIVE_ID"

rm -f message.txt mail-manager-credentials.txt
```

The delete commands return no output when they succeed. The archive and the email in it are removed 30 days after you delete the archive. Until then, the archive is listed as pending deletion.

## Next steps
<a name="getting-started-mm-next-steps"></a>
+ Find the setup that matches what you want to do: [Choosing a Mail Manager use case](eb-getting-started.md#eb-getting-started-use-cases).
+ Learn how the parts of Mail Manager work together: [How Mail Manager works](eb-getting-started.md).
+ See what happened to each message: [Mail Manager logging](eb-logging.md).
+ Send email from your application through SES: [Getting started with sending email](getting-started-sending.md).