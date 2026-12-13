

# Configuration options for the AWS AppConfig extension in AWS Systems Manager Cloud Extensions

Configure the poll interval, the AWS Region, and the prefetch list of the AWS AppConfig extension in its profile entry. The AWS AppConfig extension has three settings. All three settings are optional. The Cloud Extensions API rejects a value that doesn't meet the definition of a setting when you create or update the profile entry.

**Topics**
+ [Descriptions of settings](#cloud-extensions-ext-appconfig-configuration-descriptions-of-settings)
+ [What each setting does in practice](#cloud-extensions-ext-appconfig-configuration-what-each-setting-does-in-practice)
+ [Choosing values for the settings](#cloud-extensions-ext-appconfig-configuration-choosing-values-for-the-settings)
+ [Changing the settings with the AWS CLI](#cloud-extensions-ext-appconfig-configuration-changing-the-settings-with-the-aws-cli)

## Descriptions of settings
<a name="cloud-extensions-ext-appconfig-configuration-descriptions-of-settings"></a>

**Poll interval** (`pollInterval`)
+ Display name: Poll interval (seconds)
+ Type: Whole number of seconds
+ Default: 45 seconds
+ Range: 1 to 86,400 seconds
+ Description: How often, in seconds, the extension checks AWS AppConfig for a configuration update. The extension polls each configuration that it holds. Requests keep getting the cached configuration between polls and while a poll runs.

**AWS region** (`region`)
+ Display name: AWS region
+ Type: String, 1 to 64 characters
+ Default: The AWS Region of the runtime
+ Description: The AWS Region in which the extension calls AWS AppConfig. Every configuration that the profile entry reads comes from this Region. The Cloud Extensions API accepts any value of 1 to 64 characters. If the value isn't the code of an AWS Region, such as `us-east-1`, the extension can't reach AWS AppConfig. Requests for configurations that aren't cached then return `500 InternalServerException` with the message `Unable to call AWS AppConfig`.

**Prefetch list** (`prefetchList`)
+ Display name: Prefetch list
+ Type: List of up to 100 items. Each item has an `application` (1 to 64 characters), an `environment` (1 to 64 characters), and a `configuration` (1 to 128 characters). Each is a name or an ID.
+ Default: Empty
+ Description: Configurations that the extension retrieves from AWS AppConfig in the background after it starts or receives a settings update. The extension answers a request that arrives after the retrieval from the cache. A request that arrives before the retrieval finishes waits for it. In a Lambda function, the first request after a cold start can arrive before the retrieval finishes. For more information, see [Polls in Lambda functions](cloud-extensions-ext-appconfig-how-it-works.md#cloud-extensions-ext-appconfig-how-it-works-polls-in-lambda-functions).

## What each setting does in practice
<a name="cloud-extensions-ext-appconfig-configuration-what-each-setting-does-in-practice"></a>
+ **Cache key** – The extension keys each entry by the application, environment, and configuration exactly as you send them. The two operations share one entry and one poll for each configuration.
+ **First request** – A request for a configuration that isn't cached waits for the first retrieval from AWS AppConfig. The extension answers later requests from the cache.
+ **Freshness** – A new deployment reaches your application within about one **Poll interval**. In a Lambda function, the extension polls only during invocations. A request at the start of an invocation can get the previous configuration. For more information, see [Polls in Lambda functions](cloud-extensions-ext-appconfig-how-it-works.md#cloud-extensions-ext-appconfig-how-it-works-polls-in-lambda-functions).
+ **Change of the Poll interval** – The extension schedules its polls with the new interval. It keeps the cached configurations.
+ **Change of the AWS region** – The extension empties its cache, and the next request for each configuration retrieves it from the new Region.
+ **Change of the Prefetch list** – The extension retrieves the configurations that you added.
+ **New release** – The new version of the extension takes over the cached configurations and the polls of the previous version.

## Choosing values for the settings
<a name="cloud-extensions-ext-appconfig-configuration-choosing-values-for-the-settings"></a>


| Goal | Suggested settings | 
| --- | --- | 
| Default, balanced | **Poll interval** 45 | 
| Changes must show up fast | **Poll interval** 5 to 15 | 
| Fewer calls to AWS AppConfig | A longer **Poll interval**, such as 300 | 
| Configurations in the cache soon after a start | List the configurations in **Prefetch list** | 
| Configurations in another Region | **AWS region** set to that Region | 

## Changing the settings with the AWS CLI
<a name="cloud-extensions-ext-appconfig-configuration-changing-the-settings-with-the-aws-cli"></a>

To see the settings that the extension declares, with their IDs, types, default values, and constraints, run the following command:

```bash
aws cloudextensions get-extension \
  --identifier aws:appconfig \
  --query 'configuration.settings'
```

To set the values, use the `--settings` option when you create or update the profile entry. Use the setting IDs from the output of the previous command:

```bash
aws cloudextensions update-profile-entry \
  --profile-identifier my-application \
  --identifier {{profile-entry-id}} \
  --settings file://appconfig-settings.json
```

The following example file sets a poll interval of 15 seconds, the Region `us-west-2`, and one configuration to prefetch:

```json
{
  "pollInterval": 15,
  "region": "us-west-2",
  "prefetchList": [
    { "application": "test-demo-app", "environment": "demo", "configuration": "checkout-flags" }
  ]
}
```

The `--settings` option changes only the settings that the file names. The other settings keep their current values. To return a setting to its default value, set it to `null`. For example, `{"region": null}` makes the extension use the AWS Region of the runtime again. To clear the **Prefetch list**, you can also set `prefetchList` to an empty list, `[]`.

Cloud Extensions validates the values against the setting definitions of the extension when you create or update the profile entry. A value that doesn't meet a definition fails with a `ValidationException` that names the setting and its constraint, such as `settings.pollInterval` and `between(1,86400)`.

To see the values that the extension uses, read the `effectiveSettings` field of the profile entry. The field always lists the **Poll interval**, with its default value if you didn't set it. The field lists the **AWS region** and the **Prefetch list** only after you set them.