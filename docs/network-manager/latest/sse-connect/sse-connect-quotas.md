

# Quotas for Amazon VPC SSE connect

Your AWS account has the following quotas (previously referred to as *limits*) related to SSE connect.

## General
<a name="sse-connect-quotas-general"></a>


**SSE connect general quotas**  

| Name | Default | Adjustable | 
| --- | --- | --- | 
| SSE connects per account | 10 | Contact your Solutions Architect (SA) or Technical Account Manager (TAM) for further assistance. | 
| SSE connects per SSE provider per account | 1 | No | 
| Prefixes per SSE connect | 1,000 | Contact your Solutions Architect (SA) or Technical Account Manager (TAM) for further assistance. | 

Availability also depends on the Regions supported by your SSE provider. Use `ListSSERegions` to retrieve the current Region list.

## Additional quota resources
<a name="sse-connect-quotas-additional"></a>

Quotas for the networks that you attach also apply. For more information, see the following:
+ [AWS Transit Gateway quotas](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html) in the *AWS Transit Gateway User Guide*
+ [AWS Cloud WAN quotas](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-quotas.html) in the *AWS Cloud WAN User Guide*