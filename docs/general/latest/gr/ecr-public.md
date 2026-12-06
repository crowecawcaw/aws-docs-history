

# Amazon ECR Public endpoints and quotas

To connect programmatically to an AWS service, you use an endpoint. AWS services offer the following endpoint types in some or all of the AWS Regions that the service supports: IPv4 endpoints, dual-stack endpoints, and FIPS endpoints. Some services provide global endpoints. For more information, see [AWS service endpoints](rande.md).

Service quotas, also referred to as limits, are the maximum number of service resources or operations for your AWS account. For more information, see [AWS service quotas](aws_service_limits.md).

The following are the service endpoints and service quotas for this service.

## Service endpoints
<a name="ecr-public-region"></a>

The `ecr-public` and `api.ecr-public` endpoints are used for calls to the Amazon ECR Public API. API actions such as `DescribeImages` and `CreateRepository` go to this endpoint. While the two endpoints function the same, the `api.ecr-public` endpoint is recommended and the default when using the AWS CLI or AWS SDKs.


| Region Name | Region | Endpoint | Protocol | 
| --- | --- | --- | --- | 
| US East (N. Virginia) | us-east-1 |  ecr-public.us-east-1.amazonaws.com <br /> ecr-premium.aws.com <br /> public.ecr.aws <br /> ecr-public.us-east-1.api.aws <br /> api.ecr-public.us-east-1.amazonaws.com <br /> ecr-public.aws.com <br /> gallery.ecr.aws  | HTTPS<br />HTTPS<br />HTTPS<br />HTTPS<br />HTTPS<br />HTTPS<br />HTTPS | 
| US West (Oregon) | us-west-2 |  ecr-public.us-west-2.amazonaws.com  | HTTPS | 

## Service quotas
<a name="ecr-public-quotas"></a>

The following are the service quotas for Amazon ECR Public.


| Name | Default | Adjustable | Description | 
| --- | --- | --- | --- | 
| Images per repository | Each supported Region: 100,000 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/ecr-public/quotas/L-F0CAD50B)  | The maximum number of images per repository. | 
| Layer parts | Each supported Region: 1,000 | No | The maximum number of layer parts. This is only applicable if you are using Amazon ECR API actions directly to initiate multipart uploads for image push operations. | 
| Maximum layer part size | Each supported Region: 10 | No | The maximum size (MiB) of a layer part. This is only applicable if you are using Amazon ECR API actions directly to initiate multipart uploads for image push operations. | 
| Maximum layer size | Each supported Region: 10,000 | No | The maximum size per layer. | 
| Minimum layer part size | Each supported Region: 5 | No | The minimum size (MiB) of a layer part. This is only applicable if you are using Amazon ECR API actions directly to initiate multipart uploads for image push operations. | 
| Rate of BatchCheckLayerAvailability requests | Each supported Region: 200 per second |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/ecr-public/quotas/L-A1FEAB1E)  | The maximum number of BatchCheckLayerAvailability requests that you can make per second in the current Region. When an image is pushed to a repository, each image layer is checked to verify if it has been uploaded before. If it has been uploaded, then the image layer is skipped. | 
| Rate of CompleteLayerUpload requests | Each supported Region: 10 per second |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/ecr-public/quotas/L-8FA37FDE)  | The maximum number of CompleteLayerUpload requests that you can make per second in the current Region. When an image is pushed, the CompleteLayerUpload API is called once per each new image layer to verify that the upload has completed. | 
| Rate of GetAuthorizationToken requests | Each supported Region: 200 per second |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/ecr-public/quotas/L-B5773E0E)  | The maximum number of GetAuthorizationToken requests that you can make per second in the current Region. | 
| Rate of InitiateLayerUpload requests | Each supported Region: 10 per second |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/ecr-public/quotas/L-1EDF7132)  | The maximum number of InitiateLayerUpload requests that you can make per second in the current Region. When an image is pushed, the InitiateLayerUpload API is called once per image layer that has not already been uploaded. Whether or not an image layer has been uploaded is determined by the BatchCheckLayerAvailability API action. | 
| Rate of PutImage requests | Each supported Region: 10 per second |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/ecr-public/quotas/L-EF0362CE)  | The maximum number of PutImage requests that you can make per second in the current Region. When an image is pushed and all new image layers have been uploaded, the PutImage API is called once to create or update the image manifest and the tags associated with the image. | 
| Rate of UploadLayerPart requests | Each supported Region: 260 per second |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/ecr-public/quotas/L-B6387A7C)  | The maximum number of UploadLayerPart requests that you can make per second in the current Region. When an image is pushed, each new image layer is uploaded in parts and the UploadLayerPart API is called once per each new image layer part. | 
| Rate of authenticated image pulls | Each supported Region: 10 per second |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/ecr-public/quotas/L-33392ECC)  | The maximum number of authenticated image pulls per second. | 
| Rate of image pulls to AWS resources | Each supported Region: 10 per second | No | The maximum number of image pulls per second to resources running on Amazon ECS, Fargate, or Amazon EC2. | 
| Rate of unauthenticated image pulls | Each supported Region: 1 per second | No | The maximum number of unauthenticated image pulls per second. | 
| Registered repositories | Each supported Region: 10,000 |  [Yes](https://console.aws.amazon.com/servicequotas/home/services/ecr-public/quotas/L-502CB705)  | The maximum number of repositories that you can create in this account in the current Region. | 
| Tags per image | Each supported Region: 1,000 | No | The maximum number of tags per image. | 

For more information, see [Amazon ECR Public service quotas](https://docs.aws.amazon.com/AmazonECR/latest/public/public-service-quotas.html) in the *Amazon ECR Public user guide*.