

# S3 Access Grants limitations

[S3 Access Grants](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-grants.html) has the following limitations: 

**Note**  
If your use case exceeds these limitations, [contact AWS support](https://aws.amazon.com/contact-us/?cmpid=docs_headercta_contactus) to request higher limits.

 **S3 Access Grants instance**   
You can create **1 S3 Access Grants instance** per AWS Region per account. See [Create an S3 Access Grants instance](access-grants-instance-create.md).

 **S3 Access Grants location**   
You can register **1,000 S3 Access Grants locations** per S3 Access Grants instance. See [Working with S3 Access Grants locations](access-grants-location.md). 

 **Grant**   
You can create **100,000 grants** per S3 Access Grants instance. See [Create a grant](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-grants-grant.html).

 **Attribute grant**   
Each attribute grant contains **1 key and 1 value**. S3 Access Grants matches the key and value exactly, and the comparison is case sensitive. The claim in the identity provider token must contain a single value. Attribute grants match only users who sign in through IAM federation. See [Create grants](access-grants-grant-create.md).

 **Grantee identifier**   
A grantee identifier can have up to **128 characters**. The allowed characters depend on the grantee type.  
+ Directory user name: letters, digits, spaces, and the characters `_ . : / = + - @`.
+ Directory group name: any characters that AWS IAM Identity Center allows in a group display name, such as `R&D` or `Finance (EU)`.
+ Attribute key and value: up to 128 characters each. A key can contain letters, digits, and the characters `_ . : / + - @`. A value can also contain spaces and `=`.

## S3 Access Grants AWS Regions
<a name="access-grants-limitations-regions"></a>

 S3 Access Grants is currently available in the following AWS Regions: 


| AWS Region code | AWS Region name | 
| --- | --- | 
| us-east-1 | US East (N. Virginia) | 
| us-east-2 | US East (Ohio) | 
| us-west-1 | US West (N. California) | 
| us-west-2 | US West (Oregon) | 
| af-south-1 | Africa (Cape Town) | 
| ap-east-1 | Asia Pacific (Hong Kong) | 
| ap-east-2 | Asia Pacific (Taipei) | 
| ap-northeast-1 | Asia Pacific (Tokyo) | 
| ap-northeast-2 | Asia Pacific (Seoul) | 
| ap-northeast-3 | Asia Pacific (Osaka) | 
| ap-south-1 | Asia Pacific (Mumbai) | 
| ap-south-2 | Asia Pacific (Hyderabad) | 
| ap-southeast-1 | Asia Pacific (Singapore) | 
| ap-southeast-2 | Asia Pacific (Sydney) | 
| ap-southeast-3 | Asia Pacific (Jakarta) | 
| ap-southeast-4 | Asia Pacific (Melbourne) | 
| ap-southeast-5 | Asia Pacific (Malaysia) | 
| ap-southeast-6 | Asia Pacific (New Zealand) | 
| ap-southeast-7 | Asia Pacific (Thailand) | 
| ca-central-1 | Canada (Central) | 
| ca-west-1 | Canada West (Calgary) | 
| eu-central-1 | Europe (Frankfurt) | 
| eu-central-2 | Europe (Zurich) | 
| eu-north-1 | Europe (Stockholm) | 
| eu-south-1 | Europe (Milan) | 
| eu-south-2 | Europe (Spain) | 
| eu-west-1 | Europe (Ireland) | 
| eu-west-2 | Europe (London) | 
| eu-west-3 | Europe (Paris) | 
| eusc-de-east-1 | AWS European Sovereign Cloud (Germany) | 
| il-central-1 | Israel (Tel Aviv) | 
| me-central-1 | Middle East (UAE) | 
| me-south-1 | Middle East (Bahrain) | 
| mx-central-1 | Mexico (Central) | 
| sa-east-1 | South America (São Paulo) | 
| us-gov-east-1 | AWS GovCloud (US-East) | 
| us-gov-west-1 | AWS GovCloud (US-West) | 
| cn-north-1 | China (Beijing) | 
| cn-northwest-1 | China (Ningxia) | 