

# Network and database requirements for AWS Quick

Before AWS Quick Sight can use a database as a data source, the database must accept network traffic from AWS Quick. The database user that you connect with must also have the permissions that AWS Quick Sight uses to read table information.

**Important**  
Because you administer a database instance on Amazon EC2 yourself, it must meet both the [Network configuration requirements](#network-configuration-requirements) and the [Database configuration requirements for self-administered instances](#database-configuration-requirements).

## Network configuration requirements
<a name="network-configuration-requirements"></a>

For you to use your database server from AWS Quick, your server must be accessible from the internet. It must also allow inbound traffic from AWS Quick servers. 

If the database is on AWS and in the same AWS Region as your AWS Quick account, you can auto-discover the instance to make connecting to it easier. To do this, you must grant AWS Quick permissions to access it. For more information, see [Allowing autodiscovery of AWS resources](allowing-autodiscovery-of-aws-resources.md).

### Authorizing connections to AWS data stores
<a name="enabling-access"></a>

For AWS Quick Sight to reach a database in Amazon RDS, Amazon Redshift, or Amazon EC2, the security group of the database must have an inbound rule that allows the IP address range of the Quick servers in your AWS Region. To change the security group, you must have AWS credentials that let you change the database's security groups. For the steps for each service, see the following pages:
+ [Configuring access to Amazon RDS](configuring-access-to-amazon-rds.md)
+ [Configuring access to Amazon Redshift](configuring-access-to-amazon-redshift.md)
+ [Configuring access to Amazon EC2](configuring-access-to-amazon-ec2.md)

### Network configuration for an AWS instance in a default VPC
<a name="network-configuration-aws-default-vpc"></a>

In some cases, your database might be on an AWS cluster or instance that you created in a default VPC. Thus, it's publicly accessible (that is, you didn't choose to make it private). In such cases, your database is already appropriately configured to be accessible from the internet. You must still allow access from AWS Quick servers to your AWS cluster or instance, as described in [Authorizing connections to AWS data stores](#enabling-access).

### Network configuration for an AWS instance in a nondefault VPC
<a name="network-configuration-aws-nondefault-vpc"></a>

If you are configuring an AWS instance in a nondefault VPC, make sure that the instance is publicly accessible and that the VPC has the following: 
+ An internet gateway.
+ A public subnet.
+ A route in the route table between the internet gateway and the AWS instance.
+ Network access control lists (ACLs) in your VPC that allow traffic between the cluster or instance and AWS Quick servers. These ACLs must do the following:
  + Allow inbound traffic from the appropriate AWS Quick IP address range and all ports to the IP address and port that the database is listening on.
  + Allow outbound traffic from the database’s IP address and port to the appropriate AWS Quick IP address range and all ports.

  For more information about AWS Quick IP address ranges, see [IP address ranges for AWS Quick](https://docs.aws.amazon.com/quick/latest/userguide/regions-and-ip-ranges.html) following.

  For more information about configuring VPC ACLs, see [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_ACLs.html).
+ Security group rules that allow traffic between the cluster or instance and AWS Quick servers. For more information, see [Authorizing connections to AWS data stores](#enabling-access).

For more information about configuring a VPC in the Amazon VPC service, see [Networking in Your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Networking.html).

### Network configuration for an AWS instance in a private VPC
<a name="network-configuration-aws-private-vpc"></a>

If your database is on an AWS cluster or instance that you created in a private VPC, you can use it with AWS Quick through a VPC connection. For more information, see [Configuring VPC connections in AWS Quick](configuring-vpc-connections.md).

For more information on Amazon VPC, see [Amazon VPC](https://aws.amazon.com/vpc/) and [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/).

### Network configuration for an AWS instance that is not in a VPC
<a name="network-configuration-aws-no-vpc"></a>

If you are configuring an AWS instance that is not in a VPC, make sure that the instance is publicly accessible. Also, make sure that there is a security group rule that allows traffic between the cluster or instance and AWS Quick servers, as described in [Authorizing connections to AWS data stores](#enabling-access).

### Network configuration for a database instance other than AWS
<a name="network-configuration-not-aws"></a>

To use SSL to secure your connections to your database (*recommended*), make sure that you have a certificate signed by a recognized certificate authority (CA). AWS Quick doesn't accept certificates that are self-signed or issued from a nonpublic CA. For more information, see [AWS Quick SSL and CA certificates](#ca-certificates).

If your database is on a server other than AWS, you must change that server's firewall configuration to accept traffic from the appropriate AWS Quick IP address range. For more information about AWS Quick IP address ranges, see [IP address ranges for AWS Quick](https://docs.aws.amazon.com/quick/latest/userguide/regions-and-ip-ranges.html). For any other steps that you need to take to enable internet connectivity, see your operating system documentation.

#### AWS Quick SSL and CA certificates
<a name="ca-certificates"></a>

We recommend that you use a public certificate issued by [AWS Certificate Manager (ACM)](https://docs.aws.amazon.com/acm/latest/userguide/). AWS Quick supports the same certificate authorities (CAs) as Mozilla, so if you don't use ACM, use a certificate issued by a CA on the [Mozilla Included CA Certificate List](https://wiki.mozilla.org/CA/Included_Certificates).

#### IP address ranges for AWS Quick
<a name="ip-address-ranges"></a>

For more information on the IP address ranges for AWS Quick in supported Regions, see [AWS Regions, websites, IP address ranges, and endpoints](https://docs.aws.amazon.com/quick/latest/userguide/regions-and-ip-ranges.html).

## Database configuration requirements for self-administered instances
<a name="database-configuration-requirements"></a>

For a database to be accessible to AWS Quick, it must meet the following criteria: 
+ It must be accessible from the internet. To enable internet connectivity, see your database management system documentation.
+ It must be configured to accept connections and authenticate access using the user credentials that you provide as part of creating the data set.
+ If you are connecting to MySQL or PostgreSQL, the database engine must be accessible from your host or IP range. This optional security limitation is specified in MySQL or PostgreSQL connection settings. If this limitation is in place, any attempt to connect from a nonspecified host or IP address is rejected, even if you have the correct username and password.
+ In MySQL, the server accepts the connection only if the user and host are verified in the user table. For more information, see [Access Control, Stage 1: Connection Verification](https://dev.mysql.com/doc/refman/5.7/en/connection-access.html) in the MySQL documentation.
+ In PostgreSQL, you control client authentication by using the `pg_hba.conf` file in the database cluster's data directory. However, this file might be named and located differently on your system. For more information, see [Client Authentication](https://www.postgresql.org/docs/9.3/static/client-authentication.html) in the PostgreSQL documentation.

## Database user permissions
<a name="required-permissions"></a>

When you connect to a AWS Quick Sight data source that requires a user name, the user name must have `SELECT` permissions on some system tables. These permissions allow AWS Quick Sight to do things such as discover table schemas and estimate table size. 

The following table lists the tables that the user must have `SELECT` permissions for, for each type of database. These requirements apply to every database instance that you connect to, whether it's on premises, in Amazon RDS, in Amazon EC2, or elsewhere.



| Instance type | Tables | 
| --- | --- | 
| Amazon Aurora  | `INFORMATION_SCHEMA.STATISTICS`<br />`INFORMATION_SCHEMA.TABLES` | 
| Amazon Redshift  | `pg_stats`<br />`pg_class`<br />`pg_namespace` | 
| MariaDB  | `INFORMATION_SCHEMA.STATISTICS`<br />`INFORMATION_SCHEMA.TABLES` | 
| Microsoft SQL Server  | `DBCC SHOW_STATISTICS`<br />`sp_statistics` | 
| MySQL  | `INFORMATION_SCHEMA.STATISTICS`<br />INFORMATION\_SCHEMA.TABLES | 
| **Oracle**  | DBA\_TAB\_COLS<br />ALL\_TABLES<br />dba\_segments<br />all\_segments<br />user\_segments | 
| PostgreSQL  | `pg_stats`<br />`pg_class`<br />`pg_namespace` | 
| ServiceNow  | `sys_dictionary (column metadata)`<br />`sys_db_object (table metadata)`<br />`sys_glide_object (field type metadata)` | 

**Note**  
 If you are using MySQL or PostgreSQL, verify that you are connecting from an allowed host or IP address. For more information, see [Database configuration requirements for self-administered instances](#database-configuration-requirements).