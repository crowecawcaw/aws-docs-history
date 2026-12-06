

The AWS Partner Central API Reference was restructured. For more information about the supported API operations, see the [AWS Partner Central API Reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/Welcome.html).

# Quotas for the AWS Partner Central Marketing API

AWS Partner Central Marketing API enforces quotas to ensure fair usage and to protect the service from misuse. The Marketing API powers Demand Center. The following quotas apply to your account.

## Resource quotas
<a name="marketing-resource-quotas"></a>

The following table lists the account-level resource quotas for the Marketing API.


**Resource quotas**  

| Name | Default | Adjustable | Description | 
| --- | --- | --- | --- | 
| Campaigns per account in AWS catalog | 500 | Yes | The maximum number of campaigns you can have at one time in the AWS catalog. | 
| Campaigns per account in Sandbox catalog | 500 | Yes | The maximum number of campaigns you can have at one time in the Sandbox catalog. | 

## Understanding and managing quotas
<a name="marketing-understanding-and-managing-quotas"></a>

### Rate limiting
<a name="marketing-rate-limiting"></a>

When an API rate limit is reached, the service responds with a ThrottlingException. To better handle rate limiting, AWS recommends implementing exponential backoff and retry strategies in your application.

### Requesting a quota increase
<a name="marketing-requesting-a-quota-increase"></a>

If the default quotas don't meet your requirements, you can request a quota increase. For more information, see [Requesting a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) in the *Service Quotas User Guide*. The Service Quotas console is a browser-based interface that you can use to view and manage your service quotas. You can access Service Quotas from any AWS Management Console page by choosing it on the top navigation bar, or by searching for Service Quotas in the AWS Management Console. If you exceed a quota, the service returns a ServiceQuotaExceededException.