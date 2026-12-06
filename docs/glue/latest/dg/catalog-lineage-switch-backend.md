

# Moving from another OpenLineage backend

If you already send OpenLineage events to another backend, such as Marquez or Amazon DataZone, you can switch to AWS Glue Data Catalog by changing the transport. Your producers and event content stay the same.

## From Amazon DataZone
<a name="catalog-lineage-switch-backend-from-amazon-datazone"></a>

To switch from Amazon DataZone, do the following:

1. Change the transport type from `amazon_datazone_api` to `amazon_glue_api`, and remove the domain ID setting:

   ```properties
   # Before
   spark.openlineage.transport.type=amazon_datazone_api
   spark.openlineage.transport.domainId=dzd_example
   # After
   spark.openlineage.transport.type=amazon_glue_api
   spark.openlineage.transport.region=us-east-1
   ```

1. Grant `glue:PostLineageEvent` to the role that sends events. `datazone:PostLineageEvent` isn't used.

## From an HTTP backend (such as Marquez)
<a name="catalog-lineage-switch-backend-from-an-http-backend-such-as-marquez"></a>

To switch from an HTTP backend, do the following:

1. Change the transport type from `http` to `amazon_glue_api` and set the Region.

1. Grant `glue:PostLineageEvent` to the credentials the client uses.

## Run both backends during the move
<a name="catalog-lineage-switch-backend-run-both-backends-during-the-move"></a>

To send events to both backends while you validate, set the transport type to `composite` and list `amazon_glue_api` and your current transport under `transports`. The client then sends each event to every transport in the list.

## What changes
<a name="catalog-lineage-switch-backend-what-changes"></a>

Note the following changes:
+ **Graph scope.** AWS Glue keeps one graph for each account and Region, not one for each domain or namespace.
+ **History.** Events that you sent to another backend aren't copied to AWS Glue Data Catalog, except for the SageMaker Unified Studio migration.
+ **Dataset names.** Tables in the Data Catalog resolve to Glue table ARNs. Check that your producers use the AWS Glue naming.