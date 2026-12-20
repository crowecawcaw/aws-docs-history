

# Accessing your data via Amazon S3 access points

You can also use S3 access points to access file data stored on Amazon FSx file systems as if it were in S3, allowing you to use it with applications and services that work with S3 without application changes or moving data out of file storage. Amazon S3 access points are S3 endpoints that attach to either S3 buckets or FSx for ONTAP and FSx for OpenZFS volumes. Amazon S3 access points simplify managing data access for any application or AWS service that works with S3. With S3 access points, customers with shared datasets, including data lakes, media archives, and user-generated content, can easily control and scale data access for hundreds of applications, teams, or individuals by creating individualized access points with names and permissions customized for each.

S3 access points attached to Amazon FSx for NetApp ONTAP volumes support read and write access to your file data using S3 object operations (for example, `GetObject`, `PutObject`, and `ListObjectsV2`) against an Amazon S3 endpoint.

Each S3 access point attached to an FSx for ONTAP file system has an AWS Identity and Access Management (IAM) access point policy and an associated UNIX or Windows file system user whose permissions on the volume govern file access through the access point. For each request, S3 first evaluates all the relevant policies, including those on the user, access point, S3 VPC Endpoint, and service control policies, to authorize the request. Once the request is authorized by S3, the request is then authorized by the file system, which evaluates whether the file system user associated with the S3 access point has the permissions that the operation requires on the files and directories involved. For more information, see [File system user identity and authorization](s3-ap-manage-access-fsxn.md#fsxn-file-system-user-identity). You can configure an access point to accept requests only from a virtual private cloud (VPC) to restrict Amazon S3 data access to a private network. Amazon S3 enforces Block public access by default for all access points attached to an FSx for ONTAP volume, and you cannot modify or disable this setting.

You use the Amazon FSx console, CLI, and API to [create an S3 access point and attach](fsxn-creating-access-points.md) it to an FSx for ONTAP volume. The access point allows you to access your file data using the S3 API, though your data continues to reside on your FSx for ONTAP file system and you can continue using the NFS and SMB protocols to access your data alongside the S3 API.

Amazon S3 access points for FSx for ONTAP ﬁle systems deliver latency in the tens of milliseconds range, consistent with S3 bucket access. The throughput and requests per second you can drive to an Amazon FSx file system via the S3 API depends on the file system's provisioned throughput. For more information about file system performance capabilities, see [Amazon FSx for NetApp ONTAP performance](performance.md)

**Topics**
+ [AWS Regions with Amazon S3 access points for FSx for ONTAP](#access-points-for-fsx-ontap-supported-regions)
+ [Access points naming rules, restrictions, and limitations](access-point-for-fsxn-restrictions-limitations-naming-rules.md)
+ [Referencing access points with ARNs, access point aliases, or virtual-hosted-style URIs](referencing-access-points-for-fsxn.md)
+ [Access point compatibility](access-points-for-fsxn-object-api-support.md)
+ [Managing access point access](s3-ap-manage-access-fsxn.md)
+ [Creating an access point](fsxn-creating-access-points.md)
+ [Configuring network access for Amazon S3 access points](configuring-network-access-for-s3-access-points.md)
+ [Managing Amazon S3 access points](access-points-for-fsxn-manage.md)
+ [Using access points](access-points-for-fsxn-usage-examples.md)
+ [Using access points with AWS services](using-access-points-with-aws-services.md)
+ [Troubleshooting S3 access point issues](troubleshooting-access-points-for-fsxn.md)

## AWS Regions with Amazon S3 access points for FSx for ONTAP
<a name="access-points-for-fsx-ontap-supported-regions"></a>

The following table shows the AWS Regions where FSx for ONTAP is available, and whether Amazon S3 access points for FSx for ONTAP are supported in each AWS Region.


| **AWS Region** | **Amazon S3 access points for FSx for ONTAP** | 
| --- | --- | 
| US East (N. Virginia) | ✓ | 
| US East (Ohio) | ✓ | 
| US West (N. California) | ✓ | 
| US West (Oregon) | ✓ | 
| AWS GovCloud (US-East) |  | 
| AWS GovCloud (US-West) |  | 
| Africa (Cape Town) | ✓ | 
| Asia Pacific (Hong Kong) | ✓ | 
| Asia Pacific (Tokyo) | ✓ | 
| Asia Pacific (Seoul) | ✓ | 
| Asia Pacific (Osaka) | ✓ | 
| Asia Pacific (Mumbai) | ✓ | 
| Asia Pacific (Hyderabad) | ✓ | 
| Asia Pacific (Singapore) | ✓ | 
| Asia Pacific (Sydney) | ✓ | 
| Asia Pacific (Jakarta) | ✓ | 
| Asia Pacific (Melbourne) | ✓ | 
| Asia Pacific (Malaysia) | ✓ | 
| Asia Pacific (New Zealand) | ✓ | 
| Asia Pacific (Taipei) | ✓ | 
| Asia Pacific (Thailand) |  | 
| Canada (Central) | ✓ | 
| Canada West (Calgary) | ✓ | 
| Europe (Frankfurt) | ✓ | 
| Europe (Zurich) | ✓ | 
| Europe (Stockholm) | ✓ | 
| Europe (Milan) | ✓ | 
| Europe (Spain) | ✓ | 
| Europe (Ireland) | ✓ | 
| Europe (London) | ✓ | 
| Europe (Paris) | ✓ | 
| Israel (Tel Aviv) | ✓ | 
| Mexico (Central) | ✓ | 
| Middle East (UAE) | ✓ | 
| Middle East (Bahrain) | ✓ | 
| South America (São Paulo) | ✓ | 