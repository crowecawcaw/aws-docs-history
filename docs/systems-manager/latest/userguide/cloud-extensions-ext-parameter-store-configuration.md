

# Configuration options for the Parameter Store extension in AWS Systems Manager Cloud Extensions

Configure the cache time to live (TTL) and the cache size of the Parameter Store extension, and choose values for your workload. The settings of an extension belong to its profile entry. The Parameter Store extension has two settings. Both settings are optional. The Cloud Extensions API rejects a value that is outside the range of a setting when you create or update the profile entry.

**Topics**
+ [Descriptions of settings](#cloud-extensions-ext-parameter-store-configuration-descriptions-of-settings)
+ [What each setting does in practice](#cloud-extensions-ext-parameter-store-configuration-what-each-setting-does-in-practice)
+ [Choosing values for the settings](#cloud-extensions-ext-parameter-store-configuration-choosing-values-for-the-settings)
+ [Changing the settings with the AWS CLI](#cloud-extensions-ext-parameter-store-configuration-changing-the-settings-with-the-aws-cli)

## Descriptions of settings
<a name="cloud-extensions-ext-parameter-store-configuration-descriptions-of-settings"></a>

**Cache TTL** (`ttlSeconds`)
+ Display name: Cache TTL (seconds)
+ Type: Whole number of seconds
+ Default: 120 seconds
+ Range: 0 to 3,600 seconds
+ Description: How long the extension serves a fetched value or a stored error before it checks Parameter Store again. This duration is the time to live (TTL). The extension handles the result of the check as follows:
  + If Parameter Store reports that the parameter or version wasn't found or denies access, the extension drops the cached value. The extension also drops the value when Parameter Store reports an unusable AWS Key Management Service (AWS KMS) key or a request that isn't valid. The extension returns the error and caches the error for one TTL.
  + If Parameter Store throttles the request, returns a server error, or isn't reachable, the extension serves the cached value for another TTL. The extension does the same when the request times out, Parameter Store is unavailable, or the call is canceled. If the cache holds no value, the extension returns the error and doesn't cache the failure.
  + If the extension can't get credentials, or if Parameter Store rejects the credentials or the signature of the call, the extension returns the error. The extension doesn't serve the cached value, and it leaves the entry as it was. The next read calls Parameter Store again.
  + A value of 0 makes the extension check Parameter Store on every read. The extension doesn't cache errors. The extension still serves the last good value when a check fails for the transient reasons in the second item. A definite answer from the first item drops the last good value, so a later transient failure returns the error. A value of 0 doesn't turn caching off.

**Cache size** (`maxCacheEntries`)
+ Display name: Cache size (entries)
+ Type: Whole number of entries
+ Default: 3,000 entries
+ Range: 0 to 4,000 entries
+ Description: The maximum number of entries that the cache holds. This count includes values and stored errors. When the cache is full, the extension drops the entry that you read least recently. A value of 0 turns the cache off. Every read then calls Parameter Store, and the extension has no stale value to fall back on. A new release of the extension starts with an empty cache.

## What each setting does in practice
<a name="cloud-extensions-ext-parameter-store-configuration-what-each-setting-does-in-practice"></a>
+ **Cache key** – The extension keys each entry by the `WithDecryption` value and the name. The extension uses the name exactly as you send it. A name and its ARN are separate entries. A name with `:3` and the same name without a selector are separate entries. The two operations share entries.
+ **Freshness** – A value is fresh for the number of seconds in **Cache TTL**. The count starts when the extension starts the call to Parameter Store that fetched the value.
+ **Concurrent misses** – When several reads miss the cache for the same key at the same time, they wait for one call to Parameter Store.
+ **Change of the Cache TTL** – A shorter TTL makes every entry stale within one new TTL. With a value of 0, every entry is stale at once. A longer TTL applies only to values that the extension fetches later.
+ **Change of the Cache size** – A smaller size makes the extension drop the entries that you read least recently, until the cache is within the new limit.
+ **New release** – The cache starts empty and fills as your application reads parameters. The extension doesn't prefetch parameters.

## Choosing values for the settings
<a name="cloud-extensions-ext-parameter-store-configuration-choosing-values-for-the-settings"></a>

The following table suggests settings for common goals.


| Goal | Suggested settings | 
| --- | --- | 
| Default, balanced | **Cache TTL** 120, **Cache size** 3,000 | 
| Changes must show up fast | **Cache TTL** 5 to 30 | 
| Always check Parameter Store, but survive outages | **Cache TTL** 0 | 
| No caching at all | **Cache size** 0 | 
| Large values of about 8 KB, or long names | **Cache size** 3,000 or less | 

## Changing the settings with the AWS CLI
<a name="cloud-extensions-ext-parameter-store-configuration-changing-the-settings-with-the-aws-cli"></a>

To see the settings that the extension declares, with their IDs, types, default values, and constraints, run the following command:

```bash
aws cloudextensions get-extension \
  --identifier aws:parameterstore \
  --query 'configuration.settings'
```

To set the values, use the `--settings` option when you create or update the profile entry. Use the setting IDs from the output of the previous command:

```bash
aws cloudextensions update-profile-entry \
  --profile-identifier my-application \
  --identifier {{profile-entry-id}} \
  --settings file://parameter-store-settings.json
```

The following example file sets a TTL of 30 seconds and a cache size of 500 entries:

```json
{ "ttlSeconds": 30, "maxCacheEntries": 500 }
```

The `--settings` option changes only the settings that the file names. The other settings keep their current values.

Cloud Extensions validates the values against the setting definitions of the extension when you create or update the profile entry. A value outside the range fails with a `ValidationException` that names the setting and its range, such as `settings.ttlSeconds` and `between(0,3600)`. To see the values that the extension uses, including default values, read the `effectiveSettings` field of the profile entry.