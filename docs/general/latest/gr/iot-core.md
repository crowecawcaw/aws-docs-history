

# AWS IoT Core endpoints and quotas

To connect programmatically to an AWS service, you use an endpoint. AWS services offer the following endpoint types in some or all of the AWS Regions that the service supports: IPv4 endpoints, dual-stack endpoints, and FIPS endpoints. Some services provide global endpoints. For more information, see [AWS service endpoints](rande.md).

Service quotas, also referred to as limits, are the maximum number of service resources or operations for your AWS account. For more information, see [AWS service quotas](aws_service_limits.md).

The following are the service endpoints and service quotas for this service.

## Service endpoints
<a name="iot-core_region"></a>

The following sections describe the service endpoints for AWS IoT Core.

**Note**  
You can use these endpoints to perform the operations in the [AWS IoT API Reference](https://docs.aws.amazon.com/iot/latest/apireference/). The endpoints in the following sections are different from the device endpoints, which provide devices an MQTT publish/subscribe interface and a subset of the API operations. For more information about the data, credential access, and job management endpoints used by devices, see [AWS IoT device endpoints](https://docs.aws.amazon.com/iot/latest/developerguide/connect-to-iot.html#iot-device-endpoint-intro).  
For information about connecting to and using the AWS IoT endpoints, see [Connecting devices to AWS IoT](https://docs.aws.amazon.com/iot/latest/developerguide/connect-to-iot.html) in the *AWS IoT Developer Guide*.

**Topics**
+ [AWS IoT Core - control plane endpoints](#iot-core-control-plane-endpoints)
+ [AWS IoT Core - data plane endpoints](#iot-core-data-plane-endpoints)
+ [AWS IoT Core - credential provider endpoints](#iot-core-credential-provider-endpoints)
+ [AWS IoT FIPS endpoints](#iot-core-fips-endpoints)

### AWS IoT Core - control plane endpoints
<a name="iot-core-control-plane-endpoints"></a>

The following table contains AWS Region-specific endpoints for AWS IoT Core - control plane operations. For information about the operations supported by the AWS IoT Core - control plane endpoints, see [AWS IoT operations](https://docs.aws.amazon.com/iot/latest/apireference/API_Operations_AWS_IoT.html) in the *AWS IoT API Reference*.


| Region Name | Region | Endpoint | Protocol | 
| --- | --- | --- | --- | 
| US East (Ohio) | us-east-2 |  iot.us-east-2.amazonaws.com <br /> iot-fips.us-east-2.api.aws <br /> iot-fips.us-east-2.amazonaws.com <br /> iot.us-east-2.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| US East (N. Virginia) | us-east-1 |  iot.us-east-1.amazonaws.com <br /> iot-fips.us-east-1.api.aws <br /> iot-fips.us-east-1.amazonaws.com <br /> iot.us-east-1.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| US West (N. California) | us-west-1 |  iot.us-west-1.amazonaws.com <br /> iot-fips.us-west-1.api.aws <br /> iot-fips.us-west-1.amazonaws.com <br /> iot.us-west-1.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| US West (Oregon) | us-west-2 |  iot.us-west-2.amazonaws.com <br /> iot-fips.us-west-2.api.aws <br /> iot-fips.us-west-2.amazonaws.com <br /> iot.us-west-2.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| Asia Pacific (Hong Kong) | ap-east-1 |  iot.ap-east-1.amazonaws.com <br /> iot.ap-east-1.api.aws  | HTTPS<br />HTTPS | 
| Asia Pacific (Malaysia) | ap-southeast-5 |  iot.ap-southeast-5.amazonaws.com <br /> iot.ap-southeast-5.api.aws  | HTTPS<br />HTTPS | 
| Asia Pacific (Mumbai) | ap-south-1 |  iot.ap-south-1.amazonaws.com <br /> iot.ap-south-1.api.aws  | HTTPS<br />HTTPS | 
| Asia Pacific (Seoul) | ap-northeast-2 |  iot.ap-northeast-2.amazonaws.com <br /> iot.ap-northeast-2.api.aws  | HTTPS<br />HTTPS | 
| Asia Pacific (Singapore) | ap-southeast-1 |  iot.ap-southeast-1.amazonaws.com <br /> iot.ap-southeast-1.api.aws  | HTTPS<br />HTTPS | 
| Asia Pacific (Sydney) | ap-southeast-2 |  iot.ap-southeast-2.amazonaws.com <br /> iot.ap-southeast-2.api.aws  | HTTPS<br />HTTPS | 
| Asia Pacific (Tokyo) | ap-northeast-1 |  iot.ap-northeast-1.amazonaws.com <br /> iot.ap-northeast-1.api.aws  | HTTPS<br />HTTPS | 
| Canada (Central) | ca-central-1 |  iot.ca-central-1.amazonaws.com <br /> iot-fips.ca-central-1.api.aws <br /> iot-fips.ca-central-1.amazonaws.com <br /> iot.ca-central-1.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| Europe (Frankfurt) | eu-central-1 |  iot.eu-central-1.amazonaws.com <br /> iot.eu-central-1.api.aws  | HTTPS<br />HTTPS | 
| Europe (Ireland) | eu-west-1 |  iot.eu-west-1.amazonaws.com <br /> iot.eu-west-1.api.aws  | HTTPS<br />HTTPS | 
| Europe (London) | eu-west-2 |  iot.eu-west-2.amazonaws.com <br /> iot.eu-west-2.api.aws  | HTTPS<br />HTTPS | 
| Europe (Milan) | eu-south-1 |  iot.eu-south-1.amazonaws.com  | HTTPS | 
| Europe (Paris) | eu-west-3 |  iot.eu-west-3.amazonaws.com <br /> iot.eu-west-3.api.aws  | HTTPS<br />HTTPS | 
| Europe (Spain) | eu-south-2 |  iot.eu-south-2.amazonaws.com <br /> iot.eu-south-2.api.aws  | HTTPS<br />HTTPS | 
| Europe (Stockholm) | eu-north-1 |  iot.eu-north-1.amazonaws.com <br /> iot.eu-north-1.api.aws  | HTTPS<br />HTTPS | 
| Israel (Tel Aviv) | il-central-1 |  iot.il-central-1.amazonaws.com  | HTTPS | 
| Middle East (Bahrain) | me-south-1 |  iot.me-south-1.amazonaws.com <br /> iot.me-south-1.api.aws  | HTTPS<br />HTTPS | 
| Middle East (UAE) | me-central-1 |  iot.me-central-1.amazonaws.com <br /> iot.me-central-1.api.aws  | HTTPS<br />HTTPS | 
| South America (São Paulo) | sa-east-1 |  iot.sa-east-1.amazonaws.com <br /> iot.sa-east-1.api.aws  | HTTPS<br />HTTPS | 
|  AWS GovCloud (US-East) | us-gov-east-1 |  iot.us-gov-east-1.amazonaws.com <br /> iot-fips.us-gov-east-1.api.aws <br /> iot-fips.us-gov-east-1.amazonaws.com <br /> iot.us-gov-east-1.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
|  AWS GovCloud (US-West) | us-gov-west-1 |  iot.us-gov-west-1.amazonaws.com <br /> iot-fips.us-gov-west-1.api.aws <br /> iot-fips.us-gov-west-1.amazonaws.com <br /> iot.us-gov-west-1.api.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 

### AWS IoT Core - data plane endpoints
<a name="iot-core-data-plane-endpoints"></a>

The AWS IoT Core - data plane endpoints are specific to each AWS account and AWS Region. To find the AWS IoT Core - data plane endpoint for your AWS account and AWS Region, use the [**describe-endpoint**](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/iot/describe-endpoint.html) CLI command shown here, or the [`DescribeEndpoint`](https://docs.aws.amazon.com/iot/latest/apireference/API_DescribeEndpoint.html) REST API.

```
aws iot describe-endpoint --endpoint-type iot:Data-ATS
```

This command returns your data plane API endpoint in the following format:

```
{{account-specific-prefix}}-ats.iot.{{aws-region}}.amazonaws.com
```

For information about the actions supported by the AWS IoT Core - data plane endpoints, see [AWS IoT data plane operations](https://docs.aws.amazon.com/iot/latest/apireference/API_Operations_AWS_IoT_Data_Plane.html) in the *AWS IoT API Reference*.

The following table contains generic representations of the AWS account-specific endpoints for each AWS Region that AWS IoT Core supports. In the **Endpoint** column, the `{{account-specific-prefix}}` from your account-specific endpoint replaces `data` shown in the generic endpoint representation.


| Region Name | Region | Endpoint | Protocol | 
| --- | --- | --- | --- | 
| US East (Ohio) | us-east-2 |  data-ats.iot.us-east-2.amazonaws.com <br /> data.iot-fips.us-east-2.amazonaws.com  | HTTPS<br />HTTPS | 
| US East (N. Virginia) | us-east-1 |  data-ats.iot.us-east-1.amazonaws.com <br /> data.iot-fips.us-east-1.amazonaws.com  | HTTPS<br />HTTPS | 
| US West (N. California) | us-west-1 |  data-ats.iot.us-west-1.amazonaws.com <br /> data.iot-fips.us-west-1.amazonaws.com  | HTTPS<br />HTTPS | 
| US West (Oregon) | us-west-2 |  data-ats.iot.us-west-2.amazonaws.com <br /> data.iot-fips.us-west-2.amazonaws.com  | HTTPS<br />HTTPS | 
| Asia Pacific (Hong Kong) | ap-east-1 |  data-ats.iot.ap-east-1.amazonaws.com  | HTTPS | 
| Asia Pacific (Malaysia) | ap-southeast-5 |  data-ats.iot.ap-southeast-5.amazonaws.com  | HTTPS | 
| Asia Pacific (Mumbai) | ap-south-1 |  data-ats.iot.ap-south-1.amazonaws.com  | HTTPS | 
| Asia Pacific (Seoul) | ap-northeast-2 |  data-ats.iot.ap-northeast-2.amazonaws.com  | HTTPS | 
| Asia Pacific (Singapore) | ap-southeast-1 |  data-ats.iot.ap-southeast-1.amazonaws.com  | HTTPS | 
| Asia Pacific (Sydney) | ap-southeast-2 |  data-ats.iot.ap-southeast-2.amazonaws.com  | HTTPS | 
| Asia Pacific (Tokyo) | ap-northeast-1 |  data-ats.iot.ap-northeast-1.amazonaws.com  | HTTPS | 
| Canada (Central) | ca-central-1 |  data-ats.iot.ca-central-1.amazonaws.com <br /> data.iot-fips.ca-central-1.amazonaws.com  | HTTPS<br />HTTPS | 
| Europe (Frankfurt) | eu-central-1 |  data-ats.iot.eu-central-1.amazonaws.com  | HTTPS | 
| Europe (Ireland) | eu-west-1 |  data-ats.iot.eu-west-1.amazonaws.com  | HTTPS | 
| Europe (London) | eu-west-2 |  data-ats.iot.eu-west-2.amazonaws.com  | HTTPS | 
| Europe (Milan) | eu-south-1 |  data-ats.iot.eu-south-1.amazonaws.com  | HTTPS | 
| Europe (Paris) | eu-west-3 |  data-ats.iot.eu-west-3.amazonaws.com  | HTTPS | 
| Europe (Spain) | eu-south-2 |  data-ats.iot.eu-south-2.amazonaws.com  | HTTPS | 
| Europe (Stockholm) | eu-north-1 |  data-ats.iot.eu-north-1.amazonaws.com  | HTTPS | 
| Israel (Tel Aviv) | il-central-1 |  data-ats.iot.il-central-1.amazonaws.com  | HTTPS | 
| Middle East (Bahrain) | me-south-1 |  data-ats.iot.me-south-1.amazonaws.com  | HTTPS | 
| Middle East (UAE) | me-central-1 |  data-ats.iot.me-central-1.amazonaws.com  | HTTPS | 
| South America (São Paulo) | sa-east-1 |  data-ats.iot.sa-east-1.amazonaws.com  | HTTPS | 
|  AWS GovCloud (US-East) | us-gov-east-1 |  data-ats.iot.us-gov-east-1.amazonaws.com <br /> data.iot-fips.us-gov-east-1.amazonaws.com  | HTTPS<br />HTTPS | 
|  AWS GovCloud (US-West) | us-gov-west-1 |  data-ats.iot.us-gov-west-1.amazonaws.com <br /> data.iot-fips.us-gov-west-1.amazonaws.com  | HTTPS<br />HTTPS | 

### AWS IoT Core - credential provider endpoints
<a name="iot-core-credential-provider-endpoints"></a>

**Note**  
If you are an existing user of AWS IoT Core credential provider and your endpoint was previously created, the endpoint likely only supports IPv4 address by default. For dual-stack support (to support both IPv4 and IPv6 connectivity) for your credential provider endpoint, contact [AWS Support](https://docs.aws.amazon.com/awssupport/latest/user/getting-started.html).  
New credential provider endpoints support both IPv4 and IPv6 (dual-stack) by default.  
To find out whether your endpoint currently supports IPv6, you can run the following command:   
**For Linux** – `dig +short AAAA {{account-specific-prefix}}.credentials.iot.{{aws-region}}.amazonaws.com` 
**For Windows** – `nslookup -type=AAAA {{account-specific-prefix}}.credentials.iot.{{aws-region}}.amazonaws.com` 
If this command returns no results, your endpoint does not currently support IPv6.

The AWS IoT Core credential provider endpoints are specific to each AWS account and AWS Region. To find the credential provider endpoint for your AWS account and AWS Region, use the [**describe-endpoint**](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/iot/describe-endpoint.html) CLI command shown here, or the [`DescribeEndpoint`](https://docs.aws.amazon.com/iot/latest/apireference/API_DescribeEndpoint.html) REST API.

```
aws iot describe-endpoint --endpoint-type iot:CredentialProvider
```

This command returns your credential provider API endpoint in the following format:

```
{{account-specific-prefix}}.credentials.iot.{{aws-region}}.amazonaws.com
```

The following table contains generic representations of the AWS account-specific endpoints for each AWS Region that AWS IoT Core supports. In the **Endpoint** column, the `{{account-specific-prefix}}` from your account-specific endpoint replaces `prefix` shown in the generic endpoint representation.


| Region Name | Region | Endpoint | Protocol | 
| --- | --- | --- | --- | 
| US East (Ohio) | us-east-2 | {{prefix}}.credentials.iot.us-east-2.amazonaws.com<br />data.credentials.iot-fips.us-east-2.amazonaws.com | HTTPS | 
| US East (N. Virginia) | us-east-1 | {{prefix}}.credentials.iot.us-east-1.amazonaws.com<br />data.credentials.iot-fips.us-east-1.amazonaws.com | HTTPS | 
| US West (N. California) | us-west-1 | {{prefix}}.credentials.iot.us-west-1.amazonaws.com<br />data.credentials.iot-fips.us-west-1.amazonaws.com | HTTPS | 
| US West (Oregon) | us-west-2 | {{prefix}}.credentials.iot.us-west-2.amazonaws.com<br />data.credentials.iot-fips.us-west-2.amazonaws.com | HTTPS | 
| Asia Pacific (Hong Kong) | ap-east-1 | {{prefix}}.credentials.iot.ap-east-1.amazonaws.com | HTTPS | 
| Asia Pacific (Malaysia) | ap-southeast-5 | {{prefix}}.credentials.iot.ap-southeast-5.amazonaws.com | HTTPS | 
| Asia Pacific (Mumbai) | ap-south-1 | {{prefix}}.credentials.iot.ap-south-1.amazonaws.com | HTTPS | 
| Asia Pacific (Seoul) | ap-northeast-2 | {{prefix}}.credentials.iot.ap-northeast-2.amazonaws.com | HTTPS | 
| Asia Pacific (Singapore) | ap-southeast-1 | {{prefix}}.credentials.iot.ap-southeast-1.amazonaws.com | HTTPS | 
| Asia Pacific (Sydney) | ap-southeast-2 | {{prefix}}.credentials.iot.ap-southeast-2.amazonaws.com | HTTPS | 
| Asia Pacific (Tokyo) | ap-northeast-1 | {{prefix}}.credentials.iot.ap-northeast-1.amazonaws.com | HTTPS | 
| Canada (Central) | ca-central-1 | {{prefix}}.credentials.iot.ca-central-1.amazonaws.com<br />data.credentials.iot-fips.ca-central-1.amazonaws.com | HTTPS | 
| Europe (Frankfurt) | eu-central-1 | {{prefix}}.credentials.iot.eu-central-1.amazonaws.com | HTTPS | 
| Europe (Ireland) | eu-west-1 | {{prefix}}.credentials.iot.eu-west-1.amazonaws.com | HTTPS | 
| Europe (London) | eu-west-2 | {{prefix}}.credentials.iot.eu-west-2.amazonaws.com | HTTPS | 
| Europe (Paris) | eu-west-3 | {{prefix}}.credentials.iot.eu-west-3.amazonaws.com | HTTPS | 
| Europe (Spain) | eu-south-2 | {{prefix}}.credentials.iot.eu-south-2.amazonaws.com  | HTTPS | 
| Europe (Stockholm) | eu-north-1 | {{prefix}}.credentials.iot.eu-north-1.amazonaws.com  | HTTPS | 
| Middle East (Bahrain) | me-south-1 | {{prefix}}.credentials.iot.me-south-1.amazonaws.com | HTTPS | 
| Middle East (UAE) | me-central-1 | {{prefix}}.credentials.iot.me-central-1.amazonaws.com | HTTPS | 
| South America (São Paulo) | sa-east-1 | {{prefix}}.credentials.iot.sa-east-1.amazonaws.com | HTTPS | 
| AWS GovCloud (US-East) | us-gov-east-1 | {{prefix}}.credentials.iot.us-gov-east-1.amazonaws.com<br />data.credentials.iot-fips.us-gov-east-1.amazonaws.com | HTTPS | 
| AWS GovCloud (US-West) | us-gov-west-1 | {{prefix}}.credentials.iot.us-gov-west-1.amazonaws.com<br />data.credentials.iot-fips.us-gov-west-1.amazonaws.com | HTTPS | 

### AWS IoT FIPS endpoints
<a name="iot-core-fips-endpoints"></a>

AWS IoT provides endpoints that support the [Federal Information Processing Standard (FIPS) 140-2](https://aws.amazon.com/compliance/fips/). Choose the appropriate FIPS compliant endpoint to access AWS IoT features in your AWS Region from [FIPS Endpoints by Service](https://aws.amazon.com/compliance/fips/#FIPS_Endpoints_by_Service). For more information about the FIPS endpoints provided by AWS IoT, see [Connecting to AWS IoT FIPS endpoints](https://docs.aws.amazon.com/iot/latest/developerguide/iot-connect-fips.html).

## Service quotas
<a name="limits_iot"></a>

**Topics**
+ [AWS IoT Core thing resource limits and quotas](#thing-limits)
+ [AWS IoT Core thing group resource limits and quotas](#thing-group-limits)
+ [AWS IoT Core bulk thing registration limits and quotas](#bulk-thing-reg-limits)
+ [AWS IoT Core billing group restrictions](#tagging-iot-billing-groups-limits)
+ [AWS IoT Core rules engine limits and quotas](#rules-limits)
+ [AWS IoT Core API throttling limits](#throttling-limits)
+ [AWS IoT Core Device Shadow service limits and quotas](#device-shadow-limits)
+ [AWS IoT Core Fleet Provisioning limits and quotas](#fleet-provisioning-limits)
+ [AWS IoT Core message broker and protocol limits and quotas](#message-broker-limits)
+ [AWS IoT Core credential provider limits and quotas](#credential-provider-limits)
+ [AWS IoT Core security and identity limits and quotas](#security-limits)
+ [MQTT-based File Delivery](#limits-mqtt-based-file-delivery)
+ [AWS IoT Core Device Advisor limits and quotas](#iot-device-advisor)

**Note**  
For the limits and quotas for the AWS IoT Core device location feature, see [AWS IoT Core device location Service quotas](iot-lorawan.md#iot-wireless_quotas-additional).

### AWS IoT Core thing resource limits and quotas
<a name="thing-limits"></a>


**AWS IoT Core thing limits and quotas**  

| Limit display name | Description | Default value | Adjustable | 
| --- | --- | --- | --- | 
| `[Maximum number of propagating attributes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-FBACAF74)` | The maximum number of propagating attributes you can add. When creating or updating a thing type, you can add propagating attributes to the published MQTT 5 messages. A propagating attribute is a key-value pair that describes aspects of an IoT resource. | 20 | No | 
| `[Maximum number of thing attributes for a thing with a thing type](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-3964F400)` | Maximum number of thing attributes for a thing with a thing type. Thing types are optional and make it easier to discover things. Things with a thing type can have up to 50 attributes. | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-3964F400) | 
| `[Maximum number of thing attributes for a thing without a thing type](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-945D2414)` | Maximum number of thing attributes for a thing without a thing type. Things without a thing type can have up to three attributes. | 3 | No | 
| `[Maximum thing name size](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-83BC2FA9)` | Maximum size of a thing name, which is 128 bytes of UTF-8 encoded characters. | 128 Bytes | No | 
| `[Number of thing types that can be associated with a thing](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-7D0B47D6)` | Number of thing types that can be associated with a thing, which can be zero or one. Thing types are optional and their use makes it easier to discover things. | 1 | No | 
| `[Size of thing attributes per thing](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5104A2FD)` | The size of thing attributes per thing, which is 47 kilobytes. Thing attributes are optional name-value pairs that store information about the thing, which makes their use easier to discover things. | 47 Kilobytes | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5104A2FD) | 

**Note**  
The number of thing types that can be defined in an AWS account is not limited.Thing types allow you to store description and configuration information that is common to all things associated with the same thing type.

### AWS IoT Core thing group resource limits and quotas
<a name="thing-group-limits"></a>


**AWS IoT Core thing group limits and quotas**  

| Limit display name | Description | Default value | Adjustable | 
| --- | --- | --- | --- | 
| `[Maximum depth of a thing group hierarchy](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-1AC7411F)` | The maximum depth of a hierarchy of thing groups. When you build a hierarchy of groups, the policy attached to the parent group is inherited by its child group, and by all the things in the group and its child groups. This makes it easier to manage permissions for large number of things. | 7 | No | 
| `[Maximum number of attributes associated with a thing group](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-DC6BC7AF)` | Maximum number of attributes associated with a thing group. Attributes are name-value pairs you can use to store information about a group. You can add, delete, or update the attributes of a group. | 50 | No | 
| `[Maximum number of direct child groups](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-9D744041)` | The maximum number of direct child groups that a thing group can have in a thing group hierarchy. | 100 | No | 
| `[Maximum number of dynamic groups](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-6EC13FE5)` | Maximum number of dynamic groups. | 100 | No | 
| `[Maximum number of thing groups a thing can belong to](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-C12BBB7E)` | A thing can be added to a maximum of 10 thing groups. But you cannot add a thing to more than one group in the same hierarchy. This means that a thing cannot be added to two groups that share a common parent. | 10 | No | 
| `[Maximum size of a thing group attribute name, in chars](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-AB8384AA)` | Maximum size of a thing group attribute name, in chars. | 128 | No | 
| `[Maximum size of a thing group attribute value, in chars](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-AF06EF1C)` | Maximum size of a thing group attribute value, in chars. | 800 | No | 
| `[Maximum thing group name size](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-3BB07D58)` | Maximum thing group name size. | 128 Bytes | No | 

**Note**  
The maximum number of things that can be assigned to a thing group is not limited.

### AWS IoT Core bulk thing registration limits and quotas
<a name="bulk-thing-reg-limits"></a>


**AWS IoT Core bulk thing registration**  

| Limit display name | Description | Default value | Adjustable | 
| --- | --- | --- | --- | 
| `[Allowed registration tasks](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-E0945F24)` | For any given AWS account, only one bulk registration task can run at a time. | 1 | No | 
| `[Data retention policy](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-8B5FA95E)` | After the bulk registration task (which can be long lived) is complete, data related to bulk thing registration is permanently deleted after 30 days. | 2592000 Seconds | No | 
| `[Maximum line length](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-D4CA1ECC)` | Each line in an Amazon S3 input JSON file can't exceed 256K in length. | 256000 | No | 
| `[Registration task termination](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-97D120C3)` | Any pending or incomplete bulk registration tasks are terminated after 30 days. | 2592000 Seconds | No | 

For more information about the JSON file used for bulk registration, see [Amazon S3 input JSON file](https://docs.aws.amazon.com/iot/latest/developerguide/bulk-provisioning.html).

### AWS IoT Core billing group restrictions
<a name="tagging-iot-billing-groups-limits"></a>
+ A thing can belong to exactly one billing group.
+ Unlike thing groups, billing groups cannot be organized into hierarchies.
+ For its usage to be registered for tagging or billing purposes, a device must:
  + Be registered as a thing in AWS IoT Core.
  + Communicate with AWS IoT Core using MQTT only.
  + Authenticate with AWS IoT Core using only its thing name as the client ID.
  + Use an X.509 certificate or Amazon Cognito Identity to authenticate.

  For more information, see [Managing Devices with AWS IoT](https://docs.aws.amazon.com/iot/latest/developerguide/iot-thing-management.html), [Authentication](https://docs.aws.amazon.com/iot/latest/developerguide/authentication.html), and [Device Provisioning](https://docs.aws.amazon.com/iot/latest/developerguide/iot-provision.html). You can use the [AttachThingPrincipal](https://docs.aws.amazon.com/iot/latest/apireference/API_AttachThingPrincipal.html) API operation to attach a certificate or other credential to a thing. 
+ The maximum number of billing groups per AWS account is 20,000.

### AWS IoT Core rules engine limits and quotas
<a name="rules-limits"></a>

This section describes the limits and quotas of the AWS IoT Core rules engine.


**AWS IoT Core rules engine**  

| Limit display name | Description | Default value | Default value in select AWS Regions<sup>\*</sup> | Adjustable | 
| --- | --- | --- | --- | --- | 
| `[Maximum number of actions per rule](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-51309716)` | The maximum number of entries in the rule's actions property. | 10 | 10 | No | 
| `[Maximum number of rules per AWS account](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-954FA751)` | The maximum number of rules that can be defined in a single AWS account. | 1000 | 1000 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-954FA751) | 
| `[Rule evaluations per second per AWS account](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5E9B88DA)` | The maximum number of rules that can be evaluated per second per AWS account. This quota includes rule evaluations that result from inbound Basic Ingest messages. | 20000 | 2000 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5E9B88DA) | 
| `[Rule payload size](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-4FB8C075)` | The maximum size of a rule payload. A rule payload includes the rule SQL, action definitions, error action definitions, rule SQL version, and description encoded in JSON using UTF-8 character encoding. Creation or modification of a rule will be rejected if the rule payload exceeds the maximum size. | 128 Kilobytes | 128 Kilobytes | No | 

<sup>\*</sup>**Select AWS Regions**: Europe (Stockholm), Middle East (Bahrain), Middle East (UAE), Europe (Paris), Asia Pacific (Hong Kong), AWS GovCloud (US-East), AWS GovCloud (US-West), US West (N. California), Canada (Central), China (Ningxia), Asia Pacific (Malaysia), Europe (Spain) 

#### AWS IoT Core rules engine HTTP actions limits and quotas
<a name="rules-http-action-limits"></a>


**AWS IoT Core HTTP action**  

| Limit display name | Description | Default value | Adjustable | 
| --- | --- | --- | --- | 
| `[HTTP Action: Maximum length of an endpoint URL](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-B6E73822)` | Maximum length of an endpoint URL for topic rule HTTP Action. | 2 Kilobytes | No | 
| `[HTTP Action: Maximum number of headers per action](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5C16DE50)` | Maximum number of headers per HTTP action. When specifying the list of headers to include in the HTTP request, it must contain a header key and a header value. To learn more, see https://docs.aws.amazon.com/iot/latest/developerguide/https-rule-action.html. | 100 | No | 
| `[HTTP Action: Maximum size of a header key](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-927E0A91)` | Maximum size of a header key for topic rule HTTP action. The header file for a HTTP request includes this header key and a header value. | 256 Bytes | No | 
| `[HTTP Action: Maximum topic rule destinations per AWS account](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-8E2FCD9D)` | Maximum number of topic rule destinations per AWS account for topic rule HTTPS action. You must confirm and enable HTTPS endpoints before the rules engine can use them. For more information, see https://docs.aws.amazon.com/iot/latest/developerguide/rule-destination.html. | 1000 | No | 
| `[HTTP Action: Request timeout](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-F9709CF8)` | Request timeout for topic rule HTTP action. The AWS IoT rules engine retries the HTTPS action until the total time to complete a request exceeds the timeout quota. | 3000 Milliseconds | No | 


| Resource | Value | Adjustable | 
| --- | --- | --- | 
| TCP ports used for HTTP actions | 443, 8443 | No | 

#### AWS IoT Core rules engine Apache Kafka actions limits and quotas
<a name="rules-kafka-limits"></a>


| Resource | Limits | 
| --- | --- | 
| Bootstrap server ports | 9000-9100 | 
| Kerberos key distribution center (KDC) | 88 | 

#### AWS IoT Core rules engine VPC actions limits and quotas
<a name="rules-vpc-limits"></a>


| Resource | Quota | 
| --- | --- | 
| Maximum number of VPC destinations | 5 per account per Region | 

### AWS IoT Core API throttling limits
<a name="throttling-limits"></a>

This table describes the maximum number of transactions per second (TPS) that can be made to each of these AWS IoT Core API actions.


| Limit display name | Description | Default value | Default value in select AWS Regions<sup>\*</sup> | Adjustable | 
| --- | --- | --- | --- | --- | 
| [`AcceptCertificateTransfer API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-136C6B71) | The maximum number of transactions per second (TPS) that can be made for the AcceptCertificateTransfer API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-136C6B71) | 
| [`AddThingToBillingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-1F4BE39E) | The maximum number of transactions per second (TPS) that can be made for the AddThingToBillingGroup API. | 60 | 60 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-1F4BE39E) | 
| [`AddThingToThingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-2904683A) | The maximum number of transactions per second (TPS) that can be made for the AddThingToThingGroup API. | 100 | 60 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-2904683A) | 
| [`AttachPolicy API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-CA7D4E3E) | The maximum number of transactions per second (TPS) that can be made for the AttachPolicy API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-CA7D4E3E) | 
| [`AttachPrincipalPolicy API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-81689EEF) | The maximum number of transactions per second (TPS) that can be made for the AttachPrincipalPolicy API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-81689EEF) | 
| [`AttachThingPrincipal API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-F64D1AA6) | The maximum number of transactions per second (TPS) that can be made for the AttachThingPrincipal API. | 100 | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-F64D1AA6) | 
| [`CancelCertificateTransfer API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-14E3C32E) | The maximum number of transactions per second (TPS) that can be made for the CancelCertificateTransfer API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-14E3C32E) | 
| [`ClearDefaultAuthorizer API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5BDDC7FE) | The maximum number of transactions per second (TPS) that can be made for the ClearDefaultAuthorizer API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5BDDC7FE) | 
| [`CreateAuthorizer API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-866D6FAF) | The maximum number of transactions per second (TPS) that can be made for the CreateAuthorizer API. | 10 | 10 | No | 
| [`CreateBillingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-F2D09BC8) | The maximum number of transactions per second (TPS) that can be made for the CreateBillingGroup API. | 25 | 25 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-F2D09BC8) | 
| [`CreateCertificateFromCsr API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-01BCDDCA) | The maximum number of transactions per second (TPS) that can be made for the CreateCertificateFromCsr API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-01BCDDCA) | 
| [`CreateCertificateProvider API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-EF8DF306) | The maximum number of transactions per second (TPS) that can be made for the CreateCertificateProvider API. | 1 | 1 | No | 
| [`CreateDomainConfiguration API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-9410BF75) | The maximum number of transactions per second (TPS) that can be made for the CreateDomainConfiguration API. | 1 | 1 | No | 
| [`CreateDynamicThingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-7E0F5745) | The maximum number of transactions per second (TPS) that can be made for the CreateDynamicThingGroup API. | 5 | 5 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-7E0F5745) | 
| [`CreateKeysAndCertificate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-40B55430) | The maximum number of transactions per second (TPS) that can be made for the CreateKeysAndCertificate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-40B55430) | 
| [`CreatePolicy API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-1B2EEF52) | The maximum number of transactions per second (TPS) that can be made for the CreatePolicy API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-1B2EEF52) | 
| [`CreatePolicyVersion API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-BD4A365E) | The maximum number of transactions per second (TPS) that can be made for the CreatePolicyVersion API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-BD4A365E) | 
| [`CreateProvisioningClaim API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-33A2AE15) | The maximum number of transactions per second (TPS) that can be made for the CreateProvisioningClaim API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-33A2AE15) | 
| [`CreateProvisioningTemplate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0DF9E6AC) | The maximum number of transactions per second (TPS) that can be made for the CreateProvisioningTemplate API. | 10 | 10 | No | 
| [`CreateProvisioningTemplateVersion API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-7C43D13A) | The maximum number of transactions per second (TPS) that can be made for the CreateProvisioningTemplateVersion API. | 10 | 10 | No | 
| [`CreateRoleAlias API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-E892E94A) | The maximum number of transactions per second (TPS) that can be made for the CreateRoleAlias API. | 10 | 10 | No | 
| [`CreateThing API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-64CBACAC) | The maximum number of transactions per second (TPS) that can be made for the CreateThing API. | 100 | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-64CBACAC) | 
| [`CreateThingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-512F449C) | The maximum number of transactions per second (TPS) that can be made for the CreateThingGroup API. | 25 | 25 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-512F449C) | 
| [`CreateThingType API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-8650816F) | The maximum number of transactions per second (TPS) that can be made for the CreateThingType API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-8650816F) | 
| [`CreateTopicRule API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-E817179B) | The maximum number of transactions per second (TPS) that can be made for the CreateTopicRule API. | 5 | 5 | No | 
| [`CreateTopicRuleDestination API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-BBB14FFD) | The maximum number of transactions per second (TPS) that can be made for the CreateTopicRuleDestination API. | 5 | 5 | No | 
| [`DeleteAuthorizer API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-B6E97F34) | The maximum number of transactions per second (TPS) that can be made for the DeleteAuthorizer API. | 10 | 10 | No | 
| [`DeleteBillingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-6C20C764) | The maximum number of transactions per second (TPS) that can be made for the DeleteBillingGroup API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-6C20C764) | 
| [`DeleteCACertificate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-944099F0) | The maximum number of transactions per second (TPS) that can be made for the DeleteCACertificate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-944099F0) | 
| [`DeleteCertificate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-EEB8F0B1) | The maximum number of transactions per second (TPS) that can be made for the DeleteCertificate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-EEB8F0B1) | 
| [`DeleteCertificateProvider API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-E694C311) | The maximum number of transactions per second (TPS) that can be made for the DeleteCertificateProvider API. | 1 | 1 | No | 
| [`DeleteDomainConfiguration API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-FBA96CAB) | The maximum number of transactions per second (TPS) that can be made for the DeleteDomainConfiguration API. | 10 | 10 | No | 
| [`DeleteDynamicThingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-9DF61146) | The maximum number of transactions per second (TPS) that can be made for the DeleteDynamicThingGroup API. | 5 | 5 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-9DF61146) | 
| [`DeletePolicy API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-58129C66) | The maximum number of transactions per second (TPS) that can be made for the DeletePolicy API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-58129C66) | 
| [`DeletePolicyVersion API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-2990EF9F) | The maximum number of transactions per second (TPS) that can be made for the DeletePolicyVersion API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-2990EF9F) | 
| [`DeleteProvisioningTemplate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-066C37B5) | The maximum number of transactions per second (TPS) that can be made for the DeleteProvisioningTemplate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-066C37B5) | 
| [`DeleteProvisioningTemplateVersion API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-307251B7) | The maximum number of transactions per second (TPS) that can be made for the DeleteProvisioningTemplateVersion API. | 10 | 10 | No | 
| [`DeleteRegistrationCode API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-D5D09DC2) | The maximum number of transactions per second (TPS) that can be made for the DeleteRegistrationCode API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-D5D09DC2) | 
| [`DeleteRoleAlias API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-22E81A4A) | The maximum number of transactions per second (TPS) that can be made for the DeleteRoleAlias API. | 10 | 10 | No | 
| [`DeleteThing API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-889800F7) | The maximum number of transactions per second (TPS) that can be made for the DeleteThing API. | 100 | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-889800F7) | 
| [`DeleteThingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-FCAB1AF4) | The maximum number of transactions per second (TPS) that can be made for the DeleteThingGroup API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-FCAB1AF4) | 
| [`DeleteThingType API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-CFBDB489) | The maximum number of transactions per second (TPS) that can be made for the DeleteThingType API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-CFBDB489) | 
| [`DeleteTopicRule API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-B8E3A42A) | The maximum number of transactions per second (TPS) that can be made for the DeleteTopicRule API. | 20 | 5 | No | 
| [`DeleteTopicRuleDestination API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-16C54232) | The maximum number of transactions per second (TPS) that can be made for the DeleteTopicRuleDestination API. | 5 | 5 | No | 
| [`DeleteV2LoggingLevel API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-2BF8F5C1) | The maximum number of transactions per second (TPS) that can be made for the DeleteV2LoggingLevel API. | 2 | 2 | No | 
| [`DeprecateThingType API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-7F1DBFAE) | The maximum number of transactions per second (TPS) that can be made for the DeprecateThingType API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-7F1DBFAE) | 
| [`DescribeAuthorizer API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-19FEFCAA) | The maximum number of transactions per second (TPS) that can be made for the DescribeAuthorizer API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-19FEFCAA) | 
| [`DescribeBillingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-23DF46E7) | The maximum number of transactions per second (TPS) that can be made for the DescribeBillingGroup API. | 100 | 100 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-23DF46E7) | 
| [`DescribeCACertificate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-E72BB356) | The maximum number of transactions per second (TPS) that can be made for the DescribeCACertificate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-E72BB356) | 
| [`DescribeCertificate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-FC864907) | The maximum number of transactions per second (TPS) that can be made for the DescribeCertificate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-FC864907) | 
| [`DescribeCertificateProvider API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-EE822245) | The maximum number of transactions per second (TPS) that can be made for the DescribeCertificateProvider API. | 10 | 10 | No | 
| [`DescribeDefaultAuthorizer API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-A34ABBD3) | The maximum number of transactions per second (TPS) that can be made for the DescribeDefaultAuthorizer API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-A34ABBD3) | 
| [`DescribeDomainConfiguration API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-7027E8DD) | The maximum number of transactions per second (TPS) that can be made for the DescribeDomainConfiguration API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-7027E8DD) | 
| [`DescribeEncryptionConfiguration API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-A9BD0A45) | The maximum number of transactions per second (TPS) that can be made for the DescribeEncryptionConfiguration API. | 10 | 10 | No | 
| [`DescribeEndpoint API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-F30831DF) | The maximum number of transactions per second (TPS) that can be made for the DescribeEndpoint API. | 10 | 10 | No | 
| [`DescribeEventConfigurations API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-AC832B8A) | The maximum number of transactions per second (TPS) that can be made for the DescribeEventConfigurations API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-AC832B8A) | 
| [`DescribeProvisioningTemplate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-261C415C) | The maximum number of transactions per second (TPS) that can be made for the DescribeProvisioningTemplate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-261C415C) | 
| [`DescribeProvisioningTemplateVersion API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-35130141) | The maximum number of transactions per second (TPS) that can be made for the DescribeProvisioningTemplateVersion API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-35130141) | 
| [`DescribeRoleAlias API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-82706932) | The maximum number of transactions per second (TPS) that can be made for the DescribeRoleAlias API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-82706932) | 
| [`DescribeThing API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0EF0F5EE) | The maximum number of transactions per second (TPS) that can be made for the DescribeThing API. | 350 | 350 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0EF0F5EE) | 
| [`DescribeThingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-52E1E197) | The maximum number of transactions per second (TPS) that can be made for the DescribeThingGroup API. | 100 | 100 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-52E1E197) | 
| [`DescribeThingRegistrationTask API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-4673EACA) | The maximum number of transactions per second (TPS) that can be made for the DescribeThingRegistrationTask API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-4673EACA) | 
| [`DescribeThingType API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-DDCF8E97) | The maximum number of transactions per second (TPS) that can be made for the DescribeThingType API. | 100 | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-DDCF8E97) | 
| [`DetachPolicy API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-EC88D510) | The maximum number of transactions per second (TPS) that can be made for the DetachPolicy API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-EC88D510) | 
| [`DetachPrincipalPolicy API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-A20A8794) | The maximum number of transactions per second (TPS) that can be made for the DetachPrincipalPolicy API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-A20A8794) | 
| [`DetachThingPrincipal API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-B5EE4A16) | The maximum number of transactions per second (TPS) that can be made for the DetachThingPrincipal API. | 100 | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-B5EE4A16) | 
| [`DisableTopicRule API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0D3E2C36) | The maximum number of transactions per second (TPS) that can be made for the DisableTopicRule API. | 5 | 5 | No | 
| [`EnableTopicRule API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-24EAC95F) | The maximum number of transactions per second (TPS) that can be made for the EnableTopicRule API. | 5 | 5 | No | 
| [`GetEffectivePolicies API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-CE45290D) | The maximum number of transactions per second (TPS) that can be made for the GetEffectivePolicies API. | 5 | 5 | No | 
| [`GetLoggingOptions API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-407F7533) | The maximum number of transactions per second (TPS) that can be made for the GetLoggingOptions API. | 2 | 2 | No | 
| [`GetPolicy API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5CE9072D) | The maximum number of transactions per second (TPS) that can be made for the GetPolicy API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5CE9072D) | 
| [`GetPolicyVersion API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-1FE17093) | The maximum number of transactions per second (TPS) that can be made for the GetPolicyVersion API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-1FE17093) | 
| [`GetRegistrationCode API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-83705EE2) | The maximum number of transactions per second (TPS) that can be made for the GetRegistrationCode API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-83705EE2) | 
| [`GetRetainedMessage API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-1243AB32) | The maximum number of transactions per second that can be made for the GetRetainedMessage API. | 500 | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-1243AB32) | 
| [`GetTopicRule API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-EF53B0E4) | The maximum number of transactions per second (TPS) that can be made for the GetTopicRule API. | 200 | 20 | No | 
| [`GetTopicRuleDestination API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-E99F934A) | The maximum number of transactions per second (TPS) that can be made for the GetTopicRuleDestination API. | 50 | 5 | No | 
| [`GetV2LoggingOptions API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-04DF3A6A) | The maximum number of transactions per second (TPS) that can be made for the GetV2LoggingOptions API. | 2 | 2 | No | 
| [`ListAttachedPolicies API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00BA814B) | The maximum number of transactions per second (TPS) that can be made for the ListAttachedPolicies API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00BA814B) | 
| [`ListAuthorizers API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-05747576) | The maximum number of transactions per second (TPS) that can be made for the ListAuthorizers API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-05747576) | 
| [`ListBillingGroups API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-04248DD8) | The maximum number of transactions per second (TPS) that can be made for the ListBillingGroups API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-04248DD8) | 
| [`ListCACertificates API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00C65206) | The maximum number of transactions per second (TPS) that can be made for the ListCACertificates API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00C65206) | 
| [`ListCertificateProviders API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0113043D) | The maximum number of transactions per second (TPS) that can be made for the ListCertificateProviders API. | 10 | 10 | No | 
| [`ListCertificates API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02B8F572) | The maximum number of transactions per second (TPS) that can be made for the ListCertificates API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02B8F572) | 
| [`ListCertificatesByCA API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0312F406) | The maximum number of transactions per second (TPS) that can be made for the ListCertificatesByCA API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0312F406) | 
| [`ListDomainConfigurations API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-051CB22B) | The maximum number of transactions per second (TPS) that can be made for the ListDomainConfigurations API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-051CB22B) | 
| [`ListOutgoingCertificates API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02ABE8E8) | The maximum number of transactions per second (TPS) that can be made for the ListOutgoingCertificates API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02ABE8E8) | 
| [`ListPolicies API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00F1EAB3) | The maximum number of transactions per second (TPS) that can be made for the ListPolicies API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00F1EAB3) | 
| [`ListPolicyPrincipals API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-01AC264E) | The maximum number of transactions per second (TPS) that can be made for the ListPolicyPrincipals API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-01AC264E) | 
| [`ListPolicyVersions API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-03799470) | The maximum number of transactions per second (TPS) that can be made for the ListPolicyVersions API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-03799470) | 
| [`ListPrincipalPolicies API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-03F5AC34) | The maximum number of transactions per second (TPS) that can be made for the ListPrincipalPolicies API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-03F5AC34) | 
| [`ListPrincipalThings API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-04893E41) | The maximum number of transactions per second (TPS) that can be made for the ListPrincipalThings API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-04893E41) | 
| [`ListPrincipalThingsV2 API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-048E6DBF) | The maximum number of transactions per second (TPS) that can be made for the ListPrincipalThingsV2 API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-048E6DBF) | 
| [`ListProvisioningTemplateVersions API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-001E7A04) | The maximum number of transactions per second (TPS) that can be made for the ListProvisioningTemplateVersions API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-001E7A04) | 
| [`ListProvisioningTemplates API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-007B46C1) | The maximum number of transactions per second (TPS) that can be made for the ListProvisioningTemplates API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-007B46C1) | 
| [`ListRetainedMessages API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-05CA9647) | The maximum number of transactions per second that can be made for the ListRetainedMessages API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-05CA9647) | 
| [`ListRoleAliases API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-04099826) | The maximum number of transactions per second (TPS) that can be made for the ListRoleAliases API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-04099826) | 
| [`ListTagsForResource API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00F9CEA3) | The maximum number of transactions per second (TPS) that can be made for the ListTagsForResource API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00F9CEA3) | 
| [`ListTargetsForPolicy API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0591A160) | The maximum number of transactions per second (TPS) that can be made for the ListTargetsForPolicy API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0591A160) | 
| [`ListThingGroups API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-05771968) | The maximum number of transactions per second (TPS) that can be made for the ListThingGroups API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-05771968) | 
| [`ListThingGroupsForThing API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00429F32) | The maximum number of transactions per second (TPS) that can be made for the ListThingGroupsForThing API. | 100 | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00429F32) | 
| [`ListThingPrincipals API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-034ADAE4) | The maximum number of transactions per second (TPS) that can be made for the ListThingPrincipals API. | 20 | 20 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-034ADAE4) | 
| [`ListThingPrincipalsV2 API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0038DDD7) | The maximum number of transactions per second (TPS) that can be made for the ListThingPrincipalsV2 API. | 20 | 20 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0038DDD7) | 
| [`ListThingRegistrationTaskReports API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-052BFAA4) | The maximum number of transactions per second (TPS) that can be made for the ListThingRegistrationTaskReports API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-052BFAA4) | 
| [`ListThingRegistrationTasks API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-026988B8) | The maximum number of transactions per second (TPS) that can be made for the ListThingRegistrationTasks API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-026988B8) | 
| [`ListThingTypes API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02E614C9) | The maximum number of transactions per second (TPS) that can be made for the ListThingTypes API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02E614C9) | 
| [`ListThings API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-035D22AC) | The maximum number of transactions per second (TPS) that can be made for the ListThings API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-035D22AC) | 
| [`ListThingsInBillingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-044A3743) | The maximum number of transactions per second (TPS) that can be made for the ListThingsInBillingGroup API. | 25 | 25 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-044A3743) | 
| [`ListThingsInThingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-01754E10) | The maximum number of transactions per second (TPS) that can be made for the ListThingsInThingGroup API. | 25 | 25 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-01754E10) | 
| [`ListTopicRuleDestinations API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-03BFD518) | The maximum number of transactions per second (TPS) that can be made for the ListTopicRuleDestinations API. | 1 | 1 | No | 
| [`ListTopicRules API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-05BB54F5) | The maximum number of transactions per second (TPS) that can be made for the ListTopicRules API. | 2 | 2 | No | 
| [`ListV2LoggingLevels API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02B60C95) | The maximum number of transactions per second (TPS) that can be made for the ListV2LoggingLevels API. | 2 | 2 | No | 
| [`Maximum number of resource-specific logging configurations per AWS account`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-055B4A38) | The maximum number of resource-specific logging configurations that can be defined in a single AWS account. | 1000 | 1000 | No | 
| [`RegisterCACertificate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-01141639) | The maximum number of transactions per second (TPS) that can be made for the RegisterCACertificate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-01141639) | 
| [`RegisterCertificate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-046A96A8) | The maximum number of transactions per second (TPS) that can be made for the RegisterCertificate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-046A96A8) | 
| [`RegisterCertificateWithoutCA API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0335BBDF) | The maximum number of transactions per second (TPS) that can be made for the RegisterCertificateWithoutCA API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0335BBDF) | 
| [`RegisterThing API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-015F29DB) | The maximum number of transactions per second (TPS) that can be made for the RegisterThing API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-015F29DB) | 
| [`RejectCertificateTransfer API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-026AED87) | The maximum number of transactions per second (TPS) that can be made for the RejectCertificateTransfer API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-026AED87) | 
| [`RemoveThingFromBillingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02CE7155) | The maximum number of transactions per second (TPS) that can be made for the RemoveThingFromBillingGroup API. | 30 | 30 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02CE7155) | 
| [`RemoveThingFromThingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-03552631) | The maximum number of transactions per second (TPS) that can be made for the RemoveThingFromThingGroup API. | 100 | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-03552631) | 
| [`ReplaceTopicRule API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-052A1088) | The maximum number of transactions per second (TPS) that can be made for the ReplaceTopicRule API. | 5 | 5 | No | 
| [`SetDefaultAuthorizer API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-016337F1) | The maximum number of transactions per second (TPS) that can be made for the SetDefaultAuthorizer API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-016337F1) | 
| [`SetDefaultPolicyVersion API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-05BE821C) | The maximum number of transactions per second (TPS) that can be made for the SetDefaultPolicyVersion API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-05BE821C) | 
| [`SetLoggingOptions API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-056F2892) | The maximum number of transactions per second (TPS) that can be made for the SetLoggingOptions API. | 2 | 2 | No | 
| [`SetV2LoggingLevel API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-006F7C14) | The maximum number of transactions per second (TPS) that can be made for the SetV2LoggingLevel API. | 2 | 2 | No | 
| [`SetV2LoggingOptions API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-030E599B) | The maximum number of transactions per second (TPS) that can be made for the SetV2LoggingOptions API. | 2 | 2 | No | 
| [`StartThingRegistrationTask API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0266EA2F) | The maximum number of transactions per second (TPS) that can be made for the StartThingRegistrationTask API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0266EA2F) | 
| [`StopThingRegistrationTask API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0133B8C5) | The maximum number of transactions per second (TPS) that can be made for the StopThingRegistrationTask API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0133B8C5) | 
| [`TagResource API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-003A7D11) | The maximum number of transactions per second (TPS) that can be made for the TagResource API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-003A7D11) | 
| [`TestAuthorization API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0210D947) | The maximum number of transactions per second (TPS) that can be made for the TestAuthorization API. | 10 | 10 | No | 
| [`TestInvokeAuthorizer API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0142CDC6) | The maximum number of transactions per second (TPS) that can be made for the TestInvokeAuthorizer API. | 10 | 10 | No | 
| [`TransferCertificate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0312CCAE) | The maximum number of transactions per second (TPS) that can be made for the TransferCertificate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0312CCAE) | 
| [`UntagResource API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02EC9420) | The maximum number of transactions per second (TPS) that can be made for the UntagResource API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02EC9420) | 
| [`UpdateAuthorizer API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-03CFE538) | The maximum number of transactions per second (TPS) that can be made for the UpdateAuthorizer API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-03CFE538) | 
| [`UpdateBillingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02E8BE37) | The maximum number of transactions per second (TPS) that can be made for the UpdateBillingGroup API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02E8BE37) | 
| [`UpdateCACertificate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-021A42AD) | The maximum number of transactions per second (TPS) that can be made for the UpdateCACertificate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-021A42AD) | 
| [`UpdateCertificate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-01B01B11) | The maximum number of transactions per second (TPS) that can be made for the UpdateCertificate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-01B01B11) | 
| [`UpdateCertificateMode API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02F85BC6) | The maximum number of transactions per second (TPS) that can be made for the UpdateCertificateMode API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02F85BC6) | 
| [`UpdateCertificateProvider API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-05768E42) | The maximum number of transactions per second (TPS) that can be made for the UpdateCertificateProvider API. | 1 | 1 | No | 
| [`UpdateDomainConfiguration API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-027DA661) | The maximum number of transactions per second (TPS) that can be made for the UpdateDomainConfiguration API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-027DA661) | 
| [`UpdateDynamicThingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00550853) | The maximum number of transactions per second (TPS) that can be made for the UpdateDynamicThingGroup API. | 5 | 5 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00550853) | 
| [`UpdateEncryptionConfiguration API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-719363F9) | The maximum number of transactions per second (TPS) that can be made for the UpdateEncryptionConfiguration API. | 1 | 1 | No | 
| [`UpdateEventConfigurations API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-03DAA66E) | The maximum number of transactions per second (TPS) that can be made for the UpdateEventConfigurations API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-03DAA66E) | 
| [`UpdateProvisioningTemplate API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00E507F4) | The maximum number of transactions per second (TPS) that can be made for the UpdateProvisioningTemplate API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-00E507F4) | 
| [`UpdateRoleAlias API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-016A3024) | The maximum number of transactions per second (TPS) that can be made for the UpdateRoleAlias API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-016A3024) | 
| [`UpdateThing API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02F931AB) | The maximum number of transactions per second (TPS) that can be made for the UpdateThing API. | 100 | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02F931AB) | 
| [`UpdateThingGroup API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-04FEE64D) | The maximum number of transactions per second (TPS) that can be made for the UpdateThingGroup API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-04FEE64D) | 
| [`UpdateThingGroupsForThing API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-022128C6) | The maximum number of transactions per second (TPS) that can be made for the UpdateThingGroupsForThing API. | 10 | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-022128C6) | 
| [`UpdateThingType API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02253FF9) | The maximum number of transactions per second (TPS) that can be made for the UpdateThingType API. | 15 | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-02253FF9) | 
| [`UpdateTopicRuleDestination API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-008F5D21) | The maximum number of transactions per second (TPS) that can be made for the UpdateTopicRuleDestination API. | 5 | 5 | No | 

### AWS IoT Core Device Shadow service limits and quotas
<a name="device-shadow-limits"></a>


**AWS IoT Core Device Shadow actions**  

| Limit display name | Description | Default value | Default value in select AWS Regions<sup>\*</sup> | Adjustable | 
| --- | --- | --- | --- | --- | 
| `[Device Shadow API requests/second per account](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-6CC6395A)` | Number of device shadow API requests per second per account. This value is adjustable and subject to per-account quotas, depending on the region. | 4000 | 400 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-6CC6395A) | 
| `[Maximum depth of JSON device state documents](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-2A7BC612)` | The maximum number of levels in the desired or reported section of the JSON device state document is 8. | 8 | 8 | No | 
| `[Maximum number of in-flight, unacknowledged messages per thing](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-23F45906)` | The Device Shadow service supports up to 10 in-flight unacknowledged messages per thing on a single connection. When this quota is reached, all new shadow requests are rejected with a 429 error code until the number of in-flight requests drop below the limit. | 10 | 10 | No | 
| `[Maximum shadow name size](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-724130CC)` | Maximum size of a thing shadow name, which is 64 bytes of UTF-8 encoded characters. | 64 Bytes | 64 Bytes | No | 
| `[Maximum size of a JSON state document](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-A295A064)` | Each individual shadow document must be 8KB or less in size. Metadata doesn't contribute to the document size for service quotas or pricing. | 8 Kilobytes | 8 Kilobytes | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-A295A064) | 
| `[Maximum thing name size](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-83BC2FA9)` | Maximum size of a thing name, which is 128 bytes of UTF-8 encoded characters. | 128 Bytes | 128 Bytes | No | 
| `[Requests per second per thing](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-EFF4BE08)` | The Device Shadow service supports up to 20 requests per second per shadow. This limit applies to both HTTP and MQTT API calls for GetThingShadow, UpdateThingShadow, DeleteThingShadow, and ListNamedShadowsForThing (classic shadows only). | 20 | 20 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-EFF4BE08) | 

<sup>\*</sup>**Select AWS Regions**: Europe (Paris), Europe (Stockholm), Asia Pacific (Hong Kong), South America (São Paulo), Canada (Central), Middle East (Bahrain), Middle East (UAE), China (Ningxia), AWS GovCloud (US-East), AWS GovCloud (US-West) Asia Pacific (Malaysia), Europe (Spain) 

The levels in the `desired` and `reported` sections of the Device Shadow's JSON state document are counted as shown here for the `desired` object.

```json
"desired": {
    "one": {
        "two": {
            "three": {
                "four": {
                    "five":{
                    }
                 }
             }
        }
    }
}
```

**Note**  
AWS IoT Core deletes a Device Shadow document after the creating account is deleted or upon customer request. For operational purposes, AWS IoT service backups are retained for 6 months.

### AWS IoT Core Fleet Provisioning limits and quotas
<a name="fleet-provisioning-limits"></a>

Following are throttling limits for some fleet provisioning APIs per AWS account.


**AWS IoT Core fleet provisioning limits and quotas**  

| Limit display name | Description | Default value | Adjustable | 
| --- | --- | --- | --- | 
| `[Fleet Provisioning CreateCertificateFromCsr MQTT API TPS](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-83161BB8)` | The maximum number of transactions per second (TPS) that can be made for the Fleet Provisioning CreateCertificateFromCsr MQTT API. | 20 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-83161BB8) | 
| `[Fleet Provisioning CreateKeysAndCertificate MQTT API TPS](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-CAFFCA46)` | The maximum number of transactions per second (TPS) that can be made for the Fleet Provisioning CreateKeysAndCertificate MQTT API. | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-CAFFCA46) | 
| `[Fleet Provisioning RegisterThing MQTT API TPS](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-B2BBBD8C)` | The maximum number of transactions per second (TPS) that can be made for the Fleet Provisioning RegisterThing MQTT API. | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-B2BBBD8C) | 

Fleet provisioning also has these limits, which can't be changed.


| Resource | Description | Limit | 
| --- | --- | --- | 
| Versions per fleet provisioning template  | The maximum number of versions that a fleet provisioning template can have. Each template version has a version ID and a creation date for devices that connect to AWS IoT using fleet previsioning. | 5 | 
| Fleet provisioning templates per customer | The maximum number of fleet provisioning templates per customer. Use fleet provisioning templates to generate certificates and private keys for your devices to securely connect to AWS IoT. | 256 | 
| Fleet provisioning template size | The maximum size of a fleet provisioning template in Kilobytes. Fleet provisioning templates allow you to generate certificates and private keys for your devices to securely connect to AWS IoT. | 10 Kilobytes | 

### AWS IoT Core message broker and protocol limits and quotas
<a name="message-broker-limits"></a>

**Note**  
The limits listed below are per AWS Regions.


| Limit display name | Description | Default value | Default value in select AWS Regions<sup>\*</sup> | Adjustable | 
| --- | --- | --- | --- | --- | 
| [`Client ID size`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-E2D9C89C) | Size of the client ID, which is 128 bytes of UTF-8 encoded characters. | 128 Bytes | 128 Bytes | No | 
| [`Connect requests per second per account`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-AEA1E176) | The maximum number of MQTT CONNECT requests per second per account. | 3000 | 100 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-AEA1E176) | 
| [`Connect requests per second per client ID`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-033DE216) | AWS IoT Core restricts MQTT CONNECT requests from the same accountId and clientId to 1 MQTT CONNECT operation per second. | 1 | 1 | No | 
| [`DeleteConnection requests per second per client ID`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-AC33745E) | AWS IoT Core restricts DeleteConnection requests from the same account and client ID to 1 request per second. | 1 | 1 | No | 
| [`DeleteConnection API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-6F708547) | The maximum number of transactions per second (TPS) that can be made for the DeleteConnection API. | 100 | 100 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-6F708547) | 
| GetConnection requests per second per client ID | AWS IoT Core restricts GetConnection requests from the same account and client ID to 1 request per second. | 1 | 1 | No | 
| [`GetConnection API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-8DDC8969) | The maximum number of GetConnection API requests per second per account. | 100 | 100 | Yes | 
| ListSubscriptions requests per second per client ID | AWS IoT Core restricts ListSubscriptions requests from the same account and client ID to 1 request per second. | 1 | 1 | No | 
| [`ListSubscriptions API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-AB85397C) | The maximum number of ListSubscriptions API requests per second per account. | 100 | 100 | Yes | 
| [`SendDirectMessage API TPS`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-889910A2) | The maximum number of SendDirectMessage API requests per second per account. | 20000 | 2000 | Yes | 
| [`Connection inactivity (keep-alive interval)`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-E77027EF) | The default keep-alive interval is used when a client requests a keep-alive interval of zero or > 1200 seconds. If a client requests a keep-alive interval < 30 seconds but more than zero, the server treats the client as though it requested a keep-alive interval of 30 seconds. | 1200 Seconds | 1200 Seconds | No | 
| [`Inbound publish requests per second per account`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-4B33E451) | Inbound publish requests counts all messages that IoT Core processes before routing them to the clients or rules engine. Ex: A single message published on reserved topic can result in publishing 3 additional messages for shadow update, documents and delta, hence counted as 4 requests; whereas on an unreserved topic like a/b is counted as 1 request. | 20000 | 2000 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-4B33E451) | 
| [`MQTT payload size`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-13573643) | The payload for every publish request can be no larger than 128 KB. AWS IoT Core rejects publish and connect requests larger than this size. | 128 Kilobytes | 128 Kilobytes | No | 
| [`Maximum MQTT5 Content Type size`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-037A5A45) | The maximum size for MQTT5 Content Type (UTF-8 string). | 256 Bytes | 256 Bytes | No | 
| [`Maximum MQTT5 Correlation Data size`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-7E9783FF) | The maximum size for MQTT5 Correlation Data. | 8 Kilobytes | 8 Kilobytes | No | 
| [`Maximum MQTT5 Topic Alias value`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-C0EA6C17) | The maximum value of MQTT 5 Topic Alias topics that a client can specify per connection allowed. If the client attempts to publish with Topic Alias topics greater than the maximum value, the client will be disconnected. | 8 | 8 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-C0EA6C17) | 
| [`Maximum MQTT5 packet size`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-78413E12) | The maximum MQTT5 packet size (variable header and payload) | 146 Kilobytes | 146 Kilobytes | No | 
| [`Maximum Message Expiry Interval`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-BD70FE3A) | The maximum MQTT5 lifetime of a message in seconds. | 604800 Seconds | 604800 Seconds | No | 
| [`Maximum User Properties total size`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-7201B389) | The maximum total size per packet in kilobytes for MQTT5 User Property keys and values. | 8 Kilobytes | 8 Kilobytes | No | 
| [`Maximum concurrent client connections per account`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-75CAB723) | The maximum number of concurrent connections allowed per account. | 500000 | 100000 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-75CAB723) | 
| [`Maximum inbound unacknowledged QoS 1 publish requests`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-8736D8E0) | AWS IoT Core restricts the number of unacknowledged inbound publish requests per MQTT client. When this quota is reached, no new publish requests are accepted from this client until a PUBACK message is returned by the server. | 100 | 100 | No | 
| [`Maximum number of retained messages per account`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-57BADEF0) | The number of stored retained messages per account.When this limit is reached, no new retained messages are stored for this account and all retained publishes with payloads greater than 0 bytes are throttled. | 500000 | 100000 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-57BADEF0) | 
| [`Maximum number of slashes in topic and topic filter`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-AD5A8D4F) | A topic in a publish or subscribe request can have no more than 7 forward slashes (/). This excludes the first 3 slashes in the mandatory segments for Basic Ingest topics ($AWS/rules/rule-name/). | 7 | 7 | No | 
| [`Maximum outbound unacknowledged QoS 1 publish requests`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-0DD80F19) | AWS IoT Core restricts the number of unacknowledged outbound publish requests per client. When this quota is reached, no new publish requests are sent to the client until the client acknowledges the publish requests. | 100 | 100 | No | 
| [`Maximum retry interval for delivering QoS 1 messages`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-675FC798) | AWS IoT Core retries delivery of unacknowledged quality of service 1 (QoS 1) publish requests to a connected client for up to one hour for MQTT 3 subscribers and sixteen minutes for MQTT 5 subscribers, after which it drops the publish requests. | 960 Seconds | 960 Seconds | No | 
| [`Maximum subscriptions per subscribe request`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-A6574E9E) | A single SUBSCRIBE request has a quota of 8 subscriptions. | 8 | 8 | No | 
| [`Minimum MQTT5 maximum packet size`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-64BE4C6D) | To connect to AWS IoT Core, clients can specify a maximum packet size that it supports. Clients cannot set this value to less than 512 bytes. Clients that specify values less than 512 bytes will not be allowed to connect. | 512 Bytes | 512 Bytes | No | 
| [`Outbound publish requests per second per account`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-FE4EDCF9) | Outbound publish requests count for every message that resulted in matching a client's subscription. For example, 2 clients are subscribed to topic filter a/b. An inbound publish request on topic a/b results in a total of 2 outbound publish requests. For topics with a large number of subscribers, message delivery is subject to increased latency. AWS IoT Core also evaluates this quota when processing inbound publish requests, because outbound requests originate from them. If the quota is exceeded, AWS IoT Core throttles the inbound publish request and drops the message. | 20000 | 2000 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-FE4EDCF9) | 
| [`Persistent session expiry period`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-3BB6AFBC) | The duration for which the message broker stores MQTT persistent sessions, their queued messages, and messages in shared subscription group queues. When a session disconnects, the expiry timer starts. After expiry, the broker terminates the session and discards all queued messages. | 3600 Seconds | 3600 Seconds | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-3BB6AFBC) | 
| [`Publish requests per second per connection`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-083F3861) | AWS IoT Core restricts each client connection to a maximum number of inbound and outbound publish requests per second. This limit includes messages sent to offline persistent session and messages sent via SendDirectMessage. Publish requests that exceed that quota are discarded. | 100 | 100 | No | 
| [`Queued messages per second per account`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-35DA9240) | The maximum number of messages that AWS IoT Core can queue per second for an account. This limit applies when AWS IoT Core stores messages sent to offline persistent sessions or shared subscription groups. | 500 | 500 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-35DA9240) | 
| [`Queued Messages per shared subscription group`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5C386551) | Maximum approximate number of queued messages for each shared subscription group. | 500000 | 100000 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5C386551) | 
| [`Retained message inbound publish requests per second per account`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-BAFC6221) | The maximum rate that AWS IoT Core can accept inbound publish requests of MQTT messages with the RETAIN flag set.This rate includes all inbound publish requests whether invoked by the HTTP or MQTT protocol. | 500 | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-BAFC6221) | 
| [`Retained message inbound publish requests per second per topic`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-771FD74A) | MQTT/HTTP publish requests with RETAIN flag set made to the same topic per second. | 1 | 1 | No | 
| [`Shared Subscription groups per account`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-850876C0) | The maximum number of shared subscription groups per account. | 100 | 100 | No | 
| [`Shared Subscriptions per group`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-EB813241) | The maximum number of subscriptions in a shared subscription group. | 100 | 100 | No | 
| [`Subscribe and unsubscribe requests per second per group`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-757705D9) | The maximum number of subscribe and unsubscribe requests that AWS IoT Core can accept per second in a shared subscription group. | 100 | 100 | No | 
| [`Subscriptions per account`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-52CBB99B) | AWS IoT Core restricts an account to a maximum number of subscriptions across all active connections. | 500000 | 100000 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-52CBB99B) | 
| [`Subscriptions per connection`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-45957C13) | AWS IoT Core restricts the number of subscriptions per connection. AWS IoT Core rejects subscription requests on the same connection in excess of this amount. Clients should validate the SUBACK message to ensure that their subscription requests have been successfully processed. | 50 | 50 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-45957C13) | 
| [`Subscriptions per second per account`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-589D5E1D) | AWS IoT Core restricts an account to a maximum number of subscriptions per second. For example, if there are 2 MQTT SUBSCRIBE requests sent within a second, each with 3 subscriptions (topic filters), AWS IoT Core counts those as 6 subscriptions. | 3000 | 200 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-589D5E1D) | 
| [`Throughput per second per connection`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-D9C66F9D) | Data received or sent over a client connection is processed at a maximum throughput rate. Data that exceeds the maximum throughput is delayed in processing. | 512 Kilobytes | 512 Kilobytes | No | 
| [`Topic size`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-ECD9BEEF) | The topic passed to AWS IoT Core when sending a publish request can be no larger than 256 bytes of UTF-8 encoded characters. This excludes the first 3 mandatory segments for Basic Ingest topics ($AWS/rules/rule-name/). | 256 Bytes | 256 Bytes | No | 
| [`WebSocket connection duration`](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-3F401592) | The WebSocket connection lifetime is 24 hours. If the lifetime is exceeded, The WebSocket connection will be closed. | 86400 Seconds | 86400 Seconds | No | 

**\***Select AWS Regions: Europe (Stockholm), Middle East (Bahrain), Middle East (UAE), Europe (Paris), Asia Pacific (Hong Kong), AWS GovCloud (US-East), AWS GovCloud (US-West), US West (N. California), Canada (Central), China (Ningxia), Asia Pacific (Malaysia), Europe (Spain), South America (São Paulo), Europe (Milan), Israel (Tel Aviv)

### AWS IoT Core credential provider limits and quotas
<a name="credential-provider-limits"></a>


**AWS IoT Core credential limits and quotas**  

| Limit display name | Description | Default value | Default value in select AWS Regions<sup>\*</sup> | Adjustable | 
| --- | --- | --- | --- | --- | 
| `[AssumeRoleWithCertificate API TPS](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-DA868E55)` | The maximum number of transactions per second (TPS) that can be made for the AssumeRoleWithCertificate API. | 50 | 100 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-DA868E55) | 
| `[Maximum number of AWS IoT Core role aliases](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-8AF17D80)` | Maximum number of AWS IoT Core role aliases registered in your AWS account. AWS IoT role alias allows connected devices to authenticate to AWS IoT using X.509 certificates and obtain short-lived AWS credentials from an IAM role that is associated with the role alias. | 100 | 100 | No | 

<sup>\*</sup>**Select AWS Regions**: US East (N. Virginia), US West (Oregon), Europe (Ireland) Asia Pacific (Malaysia), Europe (Spain) 

**Note**  
**Large Region** limits apply to AWS Regions: US East (N. Virginia), US West (Oregon), and Europe (Ireland) 

### AWS IoT Core security and identity limits and quotas
<a name="security-limits"></a>


**AWS IoT Core security and identity limits and quotas**  

| Limit display name | Description | Default value | Adjustable | 
| --- | --- | --- | --- | 
| `[Configurable endpoints: maximum number of domain configurations per account](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-89635276)` | Configurable endpoints: maximum number of domain configurations per account | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-89635276) | 
| `[Custom authentication: maximum number of active authorizers per account](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-FC25158E)` | Custom authentication: maximum number of authorizers that can be active in your AWS account. | 32 | No | 
| `[Custom authentication: maximum number of authorizers per account](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-78E3C43F)` | Custom authentication: maximum number of authorizers that can be registered to your AWS account. Authorizers have a lambda function that implements custom authentication and authorization. | 100 | No | 
| `[Maximum number of CA certificates with the same subject field allowed per AWS account per Region](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-A26060BE)` | The maximum number of CA certificates with the same subject field allowed per AWS account per region. If you have more than one CA certificate with the same subject field, you must specify the CA certificate that was used to sign the device certificate being registered. | 10 | No | 
| `[Maximum number of device certificates that can be registered per second](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-3E927DFC)` | The maximum number of device certificates that can be registered per second. You can select up to 15 files to register. | 15 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-3E927DFC) | 
| `[Maximum number of domain configurations per account per region](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-B0F131C8)` | Maximum number of domain configurations per AWS account per AWS Region. | 10 | [Yes](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-B0F131C8) | 
| `[Maximum number of fleet provisioning template versions per template](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-71FA7EC4)` | Maximum number of fleet provisioning template versions per template. Each template version has a version ID and a creation date for devices connecting to AWS IoT using fleet previsioning. | 5 | No | 
| `[Maximum number of fleet provisioning templates per customer](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-345B62A1)` | Maximum number of fleet provisioning templates per customer. Use fleet provisioning templates to generate certificates and private keys for your devices to securely connect to AWS IoT. | 256 | No | 
| `[Maximum number of named policy versions](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-5F6C2444)` | The maximum number of named policy versions. A managed AWS IoT policy can have up to five versions. To update a policy, create a new policy version. If the policy has five versions, you must delete an existing version before creating a new one. | 5 | No | 
| `[Maximum number of policies that can be attached to a certificate or Amazon Cognito identity](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-BC2638B3)` | The maximum number of policies that can be attached to a client certificate or an Amazon Cognito identity, which is 10. Amazon Cognito identity enables you to create temporary, limited-privilege AWS credentials for use in mobile and web applications. | 10 | No | 
| `[Maximum number of provisioning claims that can be generated per second by trusted user](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-220198EC)` | The maximum number of provisioning claims that can be generated per second by a trusted user. A trusted user can be an end user or installation technician who uses a mobile app or web application to configure the device in its deployed location. | 10 | No | 
| `[Maximum policy document size](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-D9B73671)` | The maximum size of the policy document, which is 2048 characters excluding white spaces. | 2048 | No | 
| `[Maximum size of fleet provisioning template](https://console.aws.amazon.com/servicequotas/home/services/iotcore/quotas/L-3B9C1B78)` | Maximum size of fleet provisioning templates in Kilobytes. Fleet provisioning templates allow you to generate certificates and private keys for your devices to securely connect to AWS IoT. | 10 Kilobytes | No | 


**Additional AWS IoT Core security limits**  

| Resource | Description | Default | Adjustable | 
| --- | --- | --- | --- | 
| Maximum number of domain names per server certificate | When you're providing the server certificates for AWS IoT custom domain configuration, certificates can have a maximum of four domain names. | 4 | No | 
| Custom authentication: minimum connection duration (value of DisconnectAfterInSecs) | The Lambda function of a custom authorizer uses a DisconnectAfterInSecs parameter to indicate the maximum duration (in seconds) of the connection to the AWS IoT Core gateway. The connection is terminated if it exceeds this value. The minimum value for DisconnectAfterInSecs is 300. If the value is less than 300, a client can be disconnected by AWS IoT Core. A connection can't last less than 300 seconds (the minimum value). | 300 | No | 
| Custom authentication: maximum connection duration (value of DisconnectAfterInSecs) | The Lambda function of a custom authorizer uses a DisconnectAfterInSecs parameter to indicate the maximum duration (in seconds) of the connection to the AWS IoT Core gateway. The connection is terminated if it exceeds this value. The maximum value for DisconnectAfterInSecs is 86,400. If the value is more than 86,400, a client can be disconnected by AWS IoT Core. A connection can't last longer than 86,400 seconds (the maximum value). This applies to all custom authentication connections (MQTT and WSS). | 86,400 | No | 
| Custom authentication: minimum policy refresh rate (value of RefreshAfterInSecs) | The Lambda function of a custom authorizer uses a RefreshAfterInSeconds parameter to indicate the interval (in seconds) between policy refreshes when connected to the AWS IoT Core gateway. When this interval passes, AWS IoT Core invokes the Lambda function to allow for policy refreshes. | 300 | No | 
| Custom authentication: maximum policy refresh rate (value of RefreshAfterInSecs) | The maximum time interval between policy refreshes when connected to the AWS IoT Core gateway, defined by the value of RefreshAfterInSeconds. | 86,400 | No | 

### MQTT-based File Delivery
<a name="limits-mqtt-based-file-delivery"></a>


**MQTT-based File Delivery Resource Quotas**  

| Resource | Description | Default | Adjustable | 
| --- | --- | --- | --- | 
| Streams per account | The maximum number of streams per account. | 10,000\* | No | 
| Files per stream | The maximum number of files per stream. | 10 | No | 
| File size | The maximum file size (in MB). | 24 MB | No | 
| Maximum data block size | The maximum data block size. | 128 KB | No | 
| Minimum data block size | The minimum data block size. | 256 bytes | No | 
| Maximum block offset specified in a stream file request | The maximum block offset specified in a stream file request. | 98,304 | No | 
| Maximum blocks that can be requested per stream file request | The maximum number of blocks that can be requested per stream file request. | 98,304 | No | 
| Maximum block bitmap size | The maximum block bitmap size. | 12,288 bytes | No | 

**\*** For additional information, see [Using AWS IoT MQTT-based file delivery in devices](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt-based-file-delivery-in-devices.html) in the *AWS IoT Developer Guide*.


**MQTT-based File Delivery Throttling**  

| API | Transactions Per Second | 
| --- | --- | 
| CreateStream | 15 TPS | 
| DeleteStream | 15 TPS | 
| DescribeStream | 15 TPS | 
| ListStreams | 15 TPS | 
| UpdateStream | 15 TPS | 
| GetStream (MQTT-based) | 1000 TPS | 
| DescribeStream (MQTT-based) | 1000 TPS | 

### AWS IoT Core Device Advisor limits and quotas
<a name="iot-device-advisor"></a>


**AWS IoT Core Device Advisor limits and quotas**  

| Limit display name | Description | Default value | Adjustable | 
| --- | --- | --- | --- | 
| `[Concurrently connected devices](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-814F086E)` | The maximum number of test devices that can be concurrently connected per test suite run. | 1 | No | 
| `[Concurrently running test suites](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-3A1E53E8)` | The maximum number of suites an AWS account can run concurrently. | 1 | No | 
| `[Connections per test endpoint](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-F9A7549C)` | The maximum number of connections to an account-specific test endpoint. | 5 | No | 
| `[MQTT CONNECT requests per account](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-B2C37235)` | The maximum number of MQTT Connect requests sent from a test device per second per account. | 5 | No | 
| `[MQTT CONNECT requests per client ID](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-A93693EE)` | The maximum number of MQTT Connect requests sent from a test device per second per client ID. | 1 | No | 
| `[Rate of CreateSuiteDefinition API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-72BB0AC2)` | The maximum number of CreateSuiteDefinition API requests you can make per second. | 1 | No | 
| `[Rate of DeleteSuiteDefinition API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-C0257F24)` | The maximum number of DeleteSuiteDefinition API requests you can make per second. | 10 | No | 
| `[Rate of GetSuiteDefinition API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-47C420DE)` | The maximum number of GetSuiteDefinition API requests you can make per second. | 10 | No | 
| `[Rate of GetSuiteRun API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-78EB42FA)` | The maximum number of GetSuiteRun API requests you can make per second. | 10 | No | 
| `[Rate of GetSuiteRunReport API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-E1EAD877)` | The maximum number of GetSuiteRunReport API requests you can make per second. | 10 | No | 
| `[Rate of ListSuiteDefinitions API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-D87936C6)` | The maximum number of ListSuiteDefinitions API requests you can make per second. | 10 | No | 
| `[Rate of ListSuiteRuns API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-3BBA7D5E)` | The maximum number of ListSuiteRuns API requests you can make per second. | 10 | No | 
| `[Rate of ListTagsForResource API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-ACC4886B)` | The maximum number of ListTagsForResource API requests you can make per second. | 10 | No | 
| `[Rate of ListTestCases API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-AB741764)` | The maximum number of ListTestCases API requests you can make per second. | 10 | No | 
| `[Rate of StartSuiteRun API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-D95868BC)` | The maximum number of StartSuiteRun API requests you can make per second. | 1 | No | 
| `[Rate of TagResource API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-038F5083)` | The maximum number of TagResource API requests you can make per second. | 10 | No | 
| `[Rate of UntagResource API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-F1F720AA)` | The maximum number of UntagResource API requests you can make per second. | 10 | No | 
| `[Rate of UpdateSuiteDefinition API requests](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-A9BBB1E8)` | The maximum number of UpdateSuiteDefinition API requests you can make per second. | 10 | No | 
| `[Test case execution time](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-3F694CF6)` | The maximum time until a test case fails if not completed. | 10800 Seconds | No | 
| `[Test cases per test suite](https://console.aws.amazon.com/servicequotas/home/services/iotdeviceadvisor/quotas/L-5DB0F1ED)` | The maximum number of test cases in one test suite. | 50 | No | 