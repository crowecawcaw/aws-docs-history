

# Amazon Personalize endpoints and quotas

The following sections contain information about Amazon Personalize guidelines, quotas, and endpoints. For adjustable quotas, you can request a quota increase using the [Service Quotas console](https://console.aws.amazon.com/servicequotas/). For more information, see [Requesting a quota increase](#requesting-limit-increase). 

**Topics**
+ [Amazon Personalize endpoints and regions](#regions)
+ [Compliance](#compliance)
+ [Service quotas](#limits-table)
+ [Requesting a quota increase](#requesting-limit-increase)

## Amazon Personalize endpoints and regions
<a name="regions"></a>

For a list of Amazon Personalize endpoints by region, see [AWS regions and endpoints](https://docs.aws.amazon.com/general/latest/gr/personalize.html) in the *Amazon Web Services General Reference*.

## Compliance
<a name="compliance"></a>

For information about Amazon Personalize compliance programs, see [AWS compliance](https://aws.amazon.com/compliance/), [AWS compliance programs](https://aws.amazon.com/compliance/programs/), and [AWS services in scope by compliance program](https://aws.amazon.com/compliance/services-in-scope).

## Service quotas
<a name="limits-table"></a>

Your AWS account has the following quotas for Amazon Personalize.


<table>
<thead>
  <tr><th>Resource</th><th>Quota</th></tr>
</thead>
<tbody>
  <tr><th colspan="2"><b>Item interactions</b></th></tr>
  <tr><td>Minimum number of unique item interactions required to create a solution version or recommender. For a custom solution, you must have this many records after any filtering by event type or event value before training. </td><td>1000</td></tr>
  <tr><td>For User-Personalization-v2 and Personalized-Ranking-v2 recipes, the maximum number of item interactions that are considered by a model during training.</td><td>3 billion</td></tr>
  <tr><td>For all domain use cases and custom recipes other than User-Personalization-v2 or Personalized-Ranking-v2, the maximum number of item interactions that are considered by a model during training.</td><td>500 million (adjustable)</td></tr>
  <tr><td>Maximum number of distinct event types combined with total number of optional metadata columns in an Item interactions dataset.</td><td>10</td></tr>
  <tr><td>Maximum number of metadata columns, excluding reserved fields, in an Item interactions dataset.</td><td>5</td></tr>
  <tr><td>Maximum number of characters for categorical data and impression values.</td><td>1000</td></tr>
  <tr><td>Maximum amount of bulk item interactions data per dataset import job with FULL import mode.</td><td>100 GB (increases to 1TB with any increase to <i>Item interactions considered by a model</i>)</td></tr>
  <tr><td>Maximum amount of bulk item interactions data per dataset import job with INCREMENTAL import mode.</td><td>1 GB</td></tr>
  <tr><td>Minimum number of item interactions records per dataset import job with FULL or INCREMENTAL import mode.</td><td>1000</td></tr>
  <tr><th colspan="2"><b>Users</b></th></tr>
  <tr><td>Minimum number of unique users in item interactions data, with at minimum 2 item interactions each, required to create a domain recommender or custom solution version.</td><td>25</td></tr>
  <tr><td>Minimum percentage of total users that must have at minimum 2 item interactions or more before you can create a domain recommender or custom solution version.</td><td>1 percent</td></tr>
  <tr><td>Maximum number of metadata fields for a Users dataset.</td><td>25</td></tr>
  <tr><td>Maximum number of characters for USER_ID data values.</td><td>256</td></tr>
  <tr><td>Maximum number of characters for categorical data values.</td><td>1000 characters</td></tr>
  <tr><td>Maximum amount of bulk user data per dataset import job with FULL import mode.</td><td>100 GB</td></tr>
  <tr><td>Maximum amount of bulk user data per dataset import job with INCREMENTAL import mode.</td><td>1 GB</td></tr>
  <tr><th colspan="2"><b>Items</b></th></tr>
  <tr><td>For User-Personalization-v2 or Personalized-Ranking-v2, the maximum number of items that are considered by a model during training. These items are from both the Items and Item interactions dataset.</td><td>5 million</td></tr>
  <tr><td>For all domain use cases and custom recipes other than User-Personalization-v2 and Personalized-Ranking-v2, the maximum number of items that are considered by a model during training and generating recommendations.</td><td>750,000</td></tr>
  <tr><td>Maximum number of metadata fields for an Items dataset.</td><td>100</td></tr>
  <tr><td>Maximum number of characters for ITEM_ID data values.</td><td>256</td></tr>
  <tr><td>Maximum number of characters for categorical and non-categorical string data values.</td><td>1000 characters</td></tr>
  <tr><td>Maximum number of textual fields for an Items dataset.</td><td>1</td></tr>
  <tr><td>Maximum number of characters for textual data values for Chinese and Japanese languages.</td><td>7,000 characters</td></tr>
  <tr><td>Maximum number of characters for textual data values for all other languages.</td><td>20,000 characters</td></tr>
  <tr><td>Maximum amount of bulk items data per dataset import job with BULK import mode.</td><td>100 GB</td></tr>
  <tr><td>Maximum amount of bulk item data per dataset import job with INCREMENTAL import mode.</td><td>1 GB</td></tr>
  <tr><th colspan="2"><b>Actions</b></th></tr>
  <tr><td>Maximum number of actions that are considered by a model during training and generating recommendations.</td><td>1000</td></tr>
  <tr><td>Maximum number of metadata fields for an Actions dataset.</td><td>10</td></tr>
  <tr><td>Maximum number of characters for ACTION_ID data values.</td><td>256</td></tr>
  <tr><td>Maximum number of characters for categorical data values.</td><td>1000 characters</td></tr>
  <tr><td>Maximum amount of bulk actions data per dataset import job with BULK import mode.</td><td>100 GB</td></tr>
  <tr><td>Maximum amount of bulk actions data per dataset import job with INCREMENTAL import mode.</td><td>1 GB</td></tr>
  <tr><th colspan="2"><b>Action interactions</b></th></tr>
  <tr><td>Maximum number of action interactions that are considered by a model during training.</td><td>500 million</td></tr>
  <tr><td>Maximum number of metadata columns, excluding reserved fields, in a Action interactions dataset.</td><td>5</td></tr>
  <tr><td>Maximum amount of bulk interactions data per dataset import job with FULL import mode.</td><td>100 GB (increases to 1TB with any increase to <i>Action item interactions considered by a model</i>)</td></tr>
  <tr><td>Maximum amount of bulk interactions data per dataset import job with INCREMENTAL import mode.</td><td>1 GB</td></tr>
  <tr><th colspan="2"><b>Individual record import APIs</b></th></tr>
  <tr><td>Maximum rate of <code>PutEvents</code> requests per dataset group.</td><td>1000/second</td></tr>
  <tr><td>Maximum number of events in a <code>PutEvents</code> call.</td><td>10</td></tr>
  <tr><td>Maximum size of an event.</td><td>10 KB</td></tr>
  <tr><td>Maximum rate of <code>PutActionInteractions</code> requests per dataset group.</td><td>1000/second</td></tr>
  <tr><td>Maximum number of action interaction events in a <code>PutActionInteractions</code> call.</td><td>10</td></tr>
  <tr><td>Maximum size of an action interaction event.</td><td>10 KB</td></tr>
  <tr><td>Maximum rate of <code>PutItems</code> requests per dataset group.</td><td>10/second</td></tr>
  <tr><td>Maximum number of items in a <code>PutItems</code> call.</td><td>10</td></tr>
  <tr><td>Maximum rate of <code>PutUsers</code> requests per dataset group.</td><td>10/second</td></tr>
  <tr><td>Maximum number of users in a <code>PutUsers</code> call.</td><td>10</td></tr>
  <tr><td>Maximum rate of <code>PutActions</code> requests per dataset group.</td><td>10/second</td></tr>
  <tr><td>Maximum number of users in a <code>PutActions</code> call.</td><td>10</td></tr>
  <tr><th colspan="2"><b>Legacy recipes</b></th></tr>
  <tr><td>Maximum amount of combined data for Users and Items datasets for HRNN-metadata and HRNN-Coldstart recipes.</td><td>5 GB</td></tr>
  <tr><td>Maximum number of cold start items the HRNN-Coldstart recipe supports to train a model (create a solution version).</td><td>80000</td></tr>
  <tr><td>Minimum number of cold start items the HRNN-Coldstart recipe requires to train a model (create a solution version).</td><td>100</td></tr>
  <tr><th colspan="2"><b>Filters</b></th></tr>
  <tr><td>Total number of filters per dataset group.</td><td>30 (adjustable)</td></tr>
  <tr><td>Maximum number of distinct dataset fields for a filter.</td><td>10</td></tr>
  <tr><td>Total number of distinct dataset fields across all filters in a dataset group.</td><td>20</td></tr>
  <tr><td>Maximum number of item interactions per user per event type considered by a filter.</td><td>100 interactions (adjustable)</td></tr>
  <tr><td>Maximum number of action interactions per user per event type considered by a filter.</td><td>300 action interactions (adjustable)</td></tr>
  <tr><th colspan="2"><b>GetRecommendations / GetPersonalizedRanking / GetActionRecommendations requests</b></th></tr>
  <tr><td>Maximum transaction rate for <code>GetRecommendations</code>, <code>GetActionRecommendations</code> and <code>GetPersonalizedRanking</code> requests.</td><td>2500/sec</td></tr>
  <tr><td>Maximum number of <code>GetRecommendations</code> requests per second per campaign.</td><td>500/sec</td></tr>
  <tr><td>Maximum number of <code>GetActionRecommendations</code> requests per second per campaign.</td><td>500/sec</td></tr>
  <tr><td>Maximum number of <code>GetPersonalizedRanking</code> requests per second per campaign.</td><td>500/sec.</td></tr>
  <tr><td>Maximum number of metadata columns per <code>GetRecommendations</code> or <code>GetPersonalizedRanking</code> request.</td><td>10</td></tr>
  <tr><td>Maximum number of recommendation results for a <code>GetRecommendation</code> request without metadata.</td><td>500</td></tr>
  <tr><td>Maximum number of recommendation results for a <code>GetRecommendation</code> request with metadata.</td><td>50</td></tr>
  <tr><td>Maximum number of items for ranking in a <code>GetPersonalizedRanking</code> request without metadata.</td><td>500</td></tr>
  <tr><td>Maximum number of items for ranking in a <code>GetPersonalizedRanking</code> request with metadata.</td><td>50</td></tr>
  <tr><th colspan="2"><b>Metric attribution quotas</b></th></tr>
  <tr><td>Maximum number of metrics for a metric attribution</td><td>10</td></tr>
  <tr><td>Maximum number of unique event attribution sources</td><td>100</td></tr>
  <tr><th colspan="2"><b>Batch inference jobs</b></th></tr>
  <tr><td>Maximum number of input files for a batch inference job.</td><td>1000</td></tr>
  <tr><td>Maximum size of batch inference job input.</td><td>1 GB</td></tr>
  <tr><td>Maximum number of records per input file for a batch inference job without themes.</td><td>50 million</td></tr>
  <tr><td>Maximum number of records per input file for a batch inference job with themes.</td><td>100</td></tr>
  <tr><th colspan="2"><b>Batch segment jobs</b></th></tr>
  <tr><td>Maximum number of input files for a batch segment job.</td><td>1000</td></tr>
  <tr><td>Maximum size of batch segment job input.</td><td>1 GB</td></tr>
  <tr><td>Maximum number of queries per input file for Item-Affinity recipe.</td><td>500</td></tr>
  <tr><td>Maximum number of queries per input file for Item-Attribute-Affinity recipe.</td><td>10</td></tr>
  <tr><td>Maximum number of users per segment</td><td>5 million</td></tr>
  <tr><th colspan="2"><b>Data deletion jobs</b></th></tr>
  <tr><td>Maximum number of data deletion jobs for a dataset group with a status of PENDING. </td><td>5 (adjustable)</td></tr>
  <tr><td>Maximum total size of your data deletion input file or files </td><td>100 MB</td></tr>
</tbody>
</table>


Your AWS account has the following quotas for each region.


| Resource | Quota | 
| --- | --- | 
| Total number of active schemas. | 500 | 
| Total number of active dataset groups. | 5 (adjustable) | 
| Total number of pending or in progress dataset import jobs. | 5 | 
| Total number of pending or in progress batch inference jobs. | 5 (adjustable) | 
| Total number of pending or in progress batch segment jobs. | 5 | 
| Total number of pending or in progress solution versions. | 20 (adjustable) | 

Each dataset group has the following quotas.


| Resource | Quota | 
| --- | --- | 
| Total number of active solutions. | 10 (adjustable) | 
| Total number of active campaigns. | 5 (adjustable) | 
| Total number of recommenders. | 5 | 
| Total number of filters. | 30 (adjustable) | 
| Total number of distinct dataset fields across all filters. | 20 | 
| Total number of data deletion jobs for a dataset group with a status of PENDING. | 5 | 

## Requesting a quota increase
<a name="requesting-limit-increase"></a>

 For adjustable quotas, you can request a quota increase using the [Service Quotas console](https://console.aws.amazon.com/servicequotas/). The following Amazon Personalize quotas are adjustable: 
+ Maximum number of item interactions that are considered by a model during training.
+ Active campaigns per dataset group 
+ Active dataset groups
+ Active filters per dataset group 
+ Active solutions per dataset group 
+ Amount of data per incremental import
+ Maximum number of item interactions per user per event type considered by a filter
+ Total number of pending or in progress batch inference jobs 
+ Total number of pending or in progress solution versions 
+ Maximum rate of `PutEvents` or `PutActionInteraction` requests 

 To request a quota increase, use the [Service Quotas console](https://console.aws.amazon.com/servicequotas/) and follow the steps in the [Requesting a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) section of the *Service Quotas User Guide*. 