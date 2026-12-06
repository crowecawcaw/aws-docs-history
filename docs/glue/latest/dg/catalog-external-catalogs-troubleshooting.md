

# Troubleshooting external catalog integrations

This topic lists common problems with external catalog integrations and how to fix them. Each entry shows the symptom or the error text, the cause, and the fix.

## CreateCatalog fails because the data source isn't registered
<a name="catalog-external-catalogs-troubleshooting-not-registered"></a>

**Symptom:** The `CreateCatalog` operation fails with the following error.

```
The data source [<connection-arn>] is not registered.
```

**Cause:** You must register the connection with Lake Formation for federation before you can create a catalog on it.

**Fix:** Register the connection with Lake Formation by running `register-resource` with `WithFederation` set to `true`, and then create the catalog again. For more information, see [Integrating with external catalogs](catalog-external-catalogs.md).

## Crawler operation returns InvalidInputException
<a name="catalog-external-catalogs-troubleshooting-locked"></a>

**Symptom:** An operation such as `UpdateCrawler` or `DeleteCrawler` on a managed crawler fails with the following error.

```
System-managed crawlers cannot be modified through <OperationName>. Manage synchronization through the Glue Catalog APIs (UpdateCatalog or DeleteCatalog) instead.
```

**Cause:** The crawler is a managed crawler, which is locked. You can't update it, delete it, or change its schedule directly. This behavior is expected.

**Fix:** Manage the crawler through the catalog. To change the schedule, update `RefreshIntervalMinutes` with `UpdateCatalog`. To remove the crawler, turn off sync or delete the catalog with `DeleteCatalog`. For more information, see [Working with managed crawlers](catalog-external-catalogs-managed-crawlers.md).

## Managed crawler status is FAILED
<a name="catalog-external-catalogs-troubleshooting-failed"></a>

**Symptom:** The `ManagedCrawlerDetails` status in `GetCatalog` is `FAILED`.

**Cause:** AWS Glue couldn't provision or run the managed crawler, often because of a problem with the crawler role.

**Fix:** Read the error in `ManagedCrawlerDetails`, and then confirm that the crawler role meets the following requirements:
+ The role trusts `glue.amazonaws.com`.
+ The role is in your account.
+ The role has the Lake Formation `DESCRIBE` permission on the catalog.
+ The caller that set the `SyncConfiguration` has the `iam:PassRole` permission on the crawler role.

## Crawler operation rejects the crawler ARN
<a name="catalog-external-catalogs-troubleshooting-arn"></a>

**Symptom:** A crawler operation fails when you pass the full crawler ARN from `ManagedCrawlerDetails`.

**Cause:** Crawler operations take the crawler name, not the ARN.

**Fix:** Use the crawler name, which is the part of the ARN after `crawler/`. For more information, see [Working with managed crawlers](catalog-external-catalogs-managed-crawlers.md).

## Lineage sync rejects the Snowflake host
<a name="catalog-external-catalogs-troubleshooting-lineage-host"></a>

**Symptom:** Lineage sync fails for a Snowflake connection.

**Cause:** The connection uses the account locator host, which lineage sync doesn't accept.

**Fix:** Use a connection whose host is in the `orgname-accountname.snowflakecomputing.com` format. For more information, see [Integrating with Snowflake Horizon Catalog](catalog-external-catalogs-snowflake.md).