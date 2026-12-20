

# Connecting to an Amazon Aurora DB cluster

<a name="endpoints"></a>

You can connect to an Aurora DB cluster using the same tools that you use to connect to a MySQL or PostgreSQL database. You specify a connection string with any script, utility, or application that connects to a MySQL or PostgreSQL DB instance. You use the same public key for Secure Sockets Layer (SSL) connections. 

In the connection string, you typically use the host and port information from special endpoints associated with the DB cluster. With these endpoints, you can use the same connection parameters regardless of how many DB instances are in the cluster. You also use the host and port information from a specific DB instance in your Aurora DB cluster for specialized tasks, such as troubleshooting. 

**Note**  
For Aurora Serverless DB clusters, you connect to the database endpoint rather than to the DB instance. You can find the database endpoint for an Aurora Serverless DB cluster on the **Connectivity & security** tab of the AWS Management Console. . 

Regardless of the Aurora DB engine and specific tools you use to work with the DB cluster or instance, the endpoint must be accessible. An Aurora DB cluster can be created only in a virtual private cloud (VPC) based on the Amazon VPC service. That means that you access the endpoint from either inside the VPC or outside the VPC using one of the following approaches.
+ **Access the Aurora DB cluster inside the VPC** – Enable access to the Aurora DB cluster through the VPC. You do so by editing the Inbound rules on the Security group for the VPC to allow access to your specific Aurora DB cluster. To learn more, including how to configure your VPC for different Aurora DB cluster scenarios, see [Amazon Virtual Private Cloud VPCs and Amazon Aurora](https://docs.aws.amazon.com/en_us/AmazonRDS/latest/AuroraUserGuide/USER_VPC.html). 
+ **Access the Aurora DB cluster outside the VPC** – To access an Aurora DB cluster from outside the VPC, use the public endpoint address of the DB cluster.

For more information, see [Troubleshooting Aurora connection failures](#Aurora.Connecting.Troubleshooting).

**Contents**
+ [Connecting to Aurora DB clusters with the AWS drivers](#Aurora.Connecting.Drivers)
+ [Connecting to an Amazon Aurora MySQL DB cluster](#Aurora.Connecting.AuroraMySQL)
  + [Connection utilities for Aurora MySQL](#Aurora.Connecting.AuroraMySQL.Utilities)
  + [Connecting to Aurora MySQL with the MySQL utility](#Aurora.Connecting.mysql)
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) JDBC Driver](#Aurora.Connecting.JDBCDriverMySQL)
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Python Driver](#Aurora.Connecting.PythonDriverMySQL)
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) ODBC Driver for MySQL](#Aurora.Connecting.ODBCDriverMySQL)
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced NodeJS Wrapper](#Aurora.Connecting.NodeJSDriverMySQL)
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced Ruby Driver Wrapper](#Aurora.Connecting.RubyDriverMySQL)
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced Rust Driver Wrapper](#Aurora.Connecting.RustDriverMySQL)
  + [Connecting to Aurora MySQL using SSL](#Aurora.Connecting.SSL)
+ [Connecting to an Amazon Aurora PostgreSQL DB cluster](#Aurora.Connecting.AuroraPostgreSQL)
  + [Connection utilities for Aurora PostgreSQL](#Aurora.Connecting.AuroraPostgreSQL.Utilities)
  + [Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) JDBC Driver](#Aurora.Connecting.JDBCDriverPostgreSQL)
  + [Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Python Driver](#Aurora.Connecting.PythonDriverPostgreSQL)
  + [Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Advanced NodeJS Wrapper](#Aurora.Connecting.NodeJSDriverPostgreSQL)
  + [Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Advanced Ruby Driver Wrapper](#Aurora.Connecting.RubyDriverPostgreSQL)
  + [Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Advanced Rust Driver Wrapper](#Aurora.Connecting.RustDriverPostgreSQL)
+ [Troubleshooting Aurora connection failures](#Aurora.Connecting.Troubleshooting)

## Connecting to Aurora DB clusters with the AWS drivers
<a name="Aurora.Connecting.Drivers"></a>

The AWS suite of drivers has been designed to provide support for faster switchover and failover times, and authentication with AWS Secrets Manager, AWS Identity and Access Management (IAM), and Federated Identity. The AWS drivers rely on monitoring DB cluster status and being aware of the cluster topology to determine the new writer. This approach reduces switchover and failover times to single-digit seconds, compared to tens of seconds for open-source drivers.

The following table lists the features supported for each of the drivers. As new service features are introduced, the goal of the AWS suite of drivers is to have built-in support for these service features.


| Feature | [AWS Advanced JDBC Wrapper](https://github.com/aws/aws-advanced-jdbc-wrapper) | [AWS Advanced Python Wrapper](https://github.com/aws/aws-advanced-python-wrapper) | [AWS Advanced ODBC Wrapper](https://github.com/aws/aws-advanced-odbc-wrapper) | [AWS Advanced NodeJS Wrapper](https://github.com/aws/aws-advanced-nodejs-wrapper) | [AWS Advanced Go Wrapper](https://github.com/aws/aws-advanced-go-wrapper) | [AWS Advanced .NET Data Provider Wrapper](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper) | [AWS Advanced Ruby Driver Wrapper](https://github.com/aws/aws-advanced-ruby-driver-wrapper) | [AWS Advanced Rust Driver Wrapper](https://github.com/aws/aws-advanced-rust-driver-wrapper) | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| Failover Support | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheFailoverPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheFailoverPlugin.md) | No\* | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheFailoverPlugin.md) | No\* | No\* | No\* | No\* | 
| Failover 2 Support | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheFailover2Plugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheFailover2Plugin.md) | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/failover-plugin.md) | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheFailover2Plugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheFailoverPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheFailoverPlugin.md) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/enhanced-failover) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/rust/enhanced-failover) | 
| Aurora Global Database Failover | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheGdbFailoverPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheGdbFailoverPlugin.md) | No | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheGlobalDbFailoverPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheGdbFailoverPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheGdbFailoverPlugin.md) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/using-plugins/gdb-failover) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/rust/using-plugins/gdb-failover) | 
| Enhanced Failure Monitoring | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheHostMonitoringPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheHostMonitoringPlugin.md) | No | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheHostMonitoringPlugin.md) | No\* | No\* | No | No | 
| Enhanced Failure Monitoring 2 | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheHostMonitoringPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheHostMonitoringPlugin.md) | No | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheHostMonitoringPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheHostMonitoringPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheHostMonitoringPlugin.md) | No | No | 
| Enhanced Failure Monitoring 3 | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheHostMonitoringPlugin.md) | No | No | No | No | No | No | No | 
| Aurora Stale DNS | Yes | Yes | No | Yes | No | No | No | No | 
| Aurora Connection Tracker | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheAuroraConnectionTrackerPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheAuroraConnectionTrackerPlugin.md) | No | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheAuroraConnectionTrackerPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/UsingTheAuroraConnectionTrackerPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheAuroraConnectionTrackerPlugin.md) | No | No | 
| Aurora Initial Connection Strategy | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheAuroraInitialConnectionStrategyPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheAuroraInitialConnectionStrategyPlugin.md) | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/aurora-initial-connection-strategy-plugin.md) | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheAuroraInitialConnectionStrategyPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheAuroraInitialConnectionStrategyPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheAuroraInitialConnectionStrategyPlugin.md) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/using-plugins/initial-connection-strategy) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/rust/using-plugins/initial-connection-strategy) | 
| Custom Endpoint Support | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheCustomEndpointPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheCustomEndpointPlugin.md) | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/custom-endpoint-plugin.md) | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheCustomEndpointPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheCustomEndpointPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheCustomEndpointPlugin.md) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/using-plugins/custom-endpoint) | No | 
| Fastest Response Strategy | Yes | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheFastestResponseStrategyPlugin.md) | No | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheFastestResponseStrategyPlugin.md) | No | No | No | No | 
| Aurora PostgreSQL Limitless Database | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheLimitlessConnectionPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheLimitlessPlugin.md) | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/limitless-plugin.md) | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheLimitlessConnectionPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheLimitlessConnectionPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheLimitlessConnectionPlugin.md) | No | No | 
| Blue/Green Deployment Support | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheBlueGreenPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheBlueGreenPlugin.md) | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/blue-green-plugin.md) | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheBlueGreenPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheBlueGreenPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheBlueGreenPlugin.md) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/using-plugins/blue-green) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/rust/using-plugins/blue-green) | 
| Read/Write Splitting | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheReadWriteSplittingPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheReadWriteSplittingPlugin.md) | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/read-write-splitting-plugin.md) | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheReadWriteSplittingPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheReadWriteSplittingPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheReadWriteSplittingPlugin.md) | No | No\* | 
| Auto Read/Write Splitting | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheAutoReadWriteSplittingPlugin.md) | No | No | No | No | No | No | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/rust/using-plugins/read-write-splitting) | 
| Simple Read/Write Splitting | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheSimpleReadWriteSplittingPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheSimpleReadWriteSplittingPlugin.md) | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/simple-read-write-splitting-plugin.md) | No | No | No | No | No | 
| Auto Simple Read/Write Splitting | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheAutoSimpleReadWriteSplittingPlugin.md) | No | No | No | No | No | No | No | 
| Global Database Read/Write Splitting | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheGdbReadWriteSplittingPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheGdbReadWriteSplittingPlugin.md) | No | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheGlobalDbReadWriteSplittingPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheGdbReadWriteSplittingPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheGdbReadWriteSplittingPlugin.md) | No | No | 
| Global Database Auto Read/Write Splitting | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheGdbAutoReadWriteSplittingPlugin.md) | No | No | No | No | No | No | No | 
| Global Database Simple Read/Write Splitting | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheGdbSimpleReadWriteSplittingPlugin.md) | No | No | No | No | No | No | No | 
| Global Database Auto Simple Read/Write Splitting | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheGdbAutoSimpleReadWriteSplittingPlugin.md) | No | No | No | No | No | No | No | 
| IAM Authentication | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheIamAuthenticationPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheIamAuthenticationPlugin.md) | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/iam-authentication-plugin.md) | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheIamAuthenticationPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheIamAuthenticationPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheIamAuthenticationPlugin.md) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/using-plugins/iam-authentication) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/rust/using-plugins/iam-authentication) | 
| Secrets Manager | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheAwsSecretsManagerPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheAwsSecretsManagerPlugin.md) | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/secrets-manager-plugin.md) | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheAwsSecretsManagerPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheAwsSecretsManagerPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheAwsSecretsManagerPlugin.md) | No\* | No\* | 
| Secrets Manager v2 | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheAwsSecretsManagerPlugin2.md) | No | No | No | No | No | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/using-plugins/aws-secrets-manager) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/rust/using-plugins/aws-secrets-manager) | 
| Federated Identity (AD FS) | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheFederatedAuthPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheFederatedAuthenticationPlugin.md) | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/adfs-authentication-plugin.md) | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheFederatedAuthPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheFederatedAuthPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheFederatedAuthenticationPlugin.md) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/using-plugins/federated-auth) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/rust/using-plugins/federated-auth) | 
| Federated Identity (Okta) | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheOktaAuthPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheOktaAuthenticationPlugin.md) | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/okta-authentication-plugin.md) | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheOktaAuthPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheOktaAuthPlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheOktaAuthenticationPlugin.md) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/using-plugins/okta-auth) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/rust/using-plugins/okta-auth) | 
| AWS SSO Authentication (IAM Identity Center) | No | No | [Yes](https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/docs/using-the-aws-odbc-wrapper/plugins/aws-sso-authentication-plugin.md) | No | No | No | No | No | 
| KMS Encryption Support | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheKmsEncryptionPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheKmsEncryptionPlugin.md) | No | No | No | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheKmsEncryptionPlugin.md) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/using-plugins/kms-encryption) | [Yes\*\*](https://aws.github.io/aws-advanced-wrapper-docs/rust/using-plugins/kms-encryption) | 
| SQL Parser | Yes | No | No | No | No | No | No | Yes | 
| Data Local Cache | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheDataCachePlugin.md) | No | No | No | No | No | No | No | 
| Remote Query Cache | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheRemoteQueryCachePlugin.md) | No | No | No | No | No | No | No | 
| Connect Time Metrics | Yes | Yes | No | Yes | Yes | Yes | No | No | 
| Execution Time Metrics | Yes | Yes | No | Yes | Yes | Yes | No | No | 
| Telemetry | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/Telemetry.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/Telemetry.md) | No | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/Telemetry.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/Telemetry.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/Telemetry.md) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/telemetry) | No | 
| Log Query | Yes | No | No | No | No | No | No | No | 
| Developer (Error Simulator) | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheDeveloperPlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheDeveloperPlugin.md) | No | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheDeveloperPlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheDeveloperPlugin.md) | No | No | No | 
| Driver Metadata Connection | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheDriverMetadataConnectionPlugin.md) | No | No | No | No | No | No | No | 
| Connection Lifetime | [Yes](https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/docs/using-the-jdbc-driver/using-plugins/UsingTheConnectionLifetimePlugin.md) | [Yes](https://github.com/aws/aws-advanced-python-wrapper/blob/main/docs/using-the-python-wrapper/using-plugins/UsingTheConnectionLifetimePlugin.md) | No | [Yes](https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/docs/using-the-nodejs-wrapper/using-plugins/UsingTheConnectionLifetimePlugin.md) | [Yes](https://github.com/aws/aws-advanced-go-wrapper/blob/main/docs/user-guide/using-plugins/UsingTheConnectionLifetimePlugin.md) | [Yes](https://github.com/aws/aws-advanced-dotnet-data-provider-wrapper/blob/main/docs/using-the-dotnet-driver/using-plugins/UsingTheConnectionLifetimePlugin.md) | [Yes](https://aws.github.io/aws-advanced-wrapper-docs/ruby/using-plugins/connection-lifetime) | No | 

\* The wrapper doesn't register this plugin separately. The plugin on the adjacent row provides the capability.

\*\* In AWS Advanced Rust Driver Wrapper version 1.0.0, KMS encryption support is available for PostgreSQL only, through the `aws-advanced-rust-wrapper-tokio-postgres` crate.

For more information on the AWS drivers, see the corresponding language driver for your [Aurora MySQL](#Aurora.Connecting.JDBCDriverMySQL) or [Aurora PostgreSQL](#Aurora.Connecting.AuroraPostgreSQL.Utilities) DB cluster.

## Connecting to an Amazon Aurora MySQL DB cluster
<a name="Aurora.Connecting.AuroraMySQL"></a>

To authenticate to your Aurora MySQL DB cluster, you can use either MySQL user name and password authentication or AWS Identity and Access Management (IAM) database authentication. For more information on using MySQL user name and password authentication, see [ Access control and account management](https://dev.mysql.com/doc/refman/5.7/en/access-control.html) in the MySQL documentation. For more information on using IAM database authentication, see [IAM database authentication ](UsingWithRDS.IAMDBAuth.md).

When you have a connection to your Amazon Aurora DB cluster with MySQL 8.0 compatibility, you can run SQL commands that are compatible with MySQL version 8.0. The minimum compatible version is MySQL 8.0.23. For more information about MySQL 8.0 SQL syntax, see the [MySQL 8.0 reference manual](http://dev.mysql.com/doc/refman/8.0/en/index.html). For information about limitations that apply to Aurora MySQL version 3, see [Comparing Aurora MySQL version 3 and MySQL 8.0 Community Edition](AuroraMySQL.Compare-80-v3.md). 

When you have a connection to your Amazon Aurora DB cluster with MySQL 5.7 compatibility, you can run SQL commands that are compatible with MySQL version 5.7. For more information about MySQL 5.7 SQL syntax, see the [MySQL 5.7 reference manual](http://dev.mysql.com/doc/refman/5.7/en/index.html). For information about limitations that apply to Aurora MySQL 5.7, see [Aurora MySQL version 2 compatible with MySQL 5.7](AuroraMySQL.CompareMySQL57.md).

**Note**  
For a helpful and detailed guide on connecting to an Amazon Aurora MySQL DB cluster, you can see the [Aurora connection management](https://d1.awsstatic.com/whitepapers/RDS/amazon-aurora-connection-management-handbook.pdf) handbook.

In the details view for your DB cluster, you can find the cluster endpoint, which you can use in your MySQL connection string. The endpoint is made up of the domain name and port for your DB cluster. For example, if an endpoint value is `mycluster.cluster-123456789012.us-east-1.rds.amazonaws.com:3306`, then you specify the following values in a MySQL connection string:
+ For host or host name, specify `mycluster.cluster-123456789012.us-east-1.rds.amazonaws.com`
+ For port, specify `3306` or the port value you used when you created the DB cluster

The cluster endpoint connects you to the primary instance for the DB cluster. You can perform both read and write operations using the cluster endpoint. Your DB cluster can also have up to 15 Aurora Replicas that support read-only access to the data in your DB cluster. The primary instance and each Aurora Replica has a unique endpoint that is independent of the cluster endpoint and allows you to connect to a specific DB instance in the cluster directly. The cluster endpoint always points to the primary instance. If the primary instance fails and is replaced, then the cluster endpoint points to the new primary instance.

To view the cluster endpoint (writer endpoint), choose **Databases** on the Amazon RDS console and choose the name of the DB cluster to show the DB cluster details.

![Aurora MySQL writer endpoint details panel displaying the connection address for database connectivity.](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/images/AuroraMySQLConnect.png)


**Topics**
+ [Connection utilities for Aurora MySQL](#Aurora.Connecting.AuroraMySQL.Utilities)
+ [Connecting to Aurora MySQL with the MySQL utility](#Aurora.Connecting.mysql)
+ [Connecting to Aurora MySQL with the Amazon Web Services (AWS) JDBC Driver](#Aurora.Connecting.JDBCDriverMySQL)
+ [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Python Driver](#Aurora.Connecting.PythonDriverMySQL)
+ [Connecting to Aurora MySQL with the Amazon Web Services (AWS) ODBC Driver for MySQL](#Aurora.Connecting.ODBCDriverMySQL)
+ [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced NodeJS Wrapper](#Aurora.Connecting.NodeJSDriverMySQL)
+ [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced Ruby Driver Wrapper](#Aurora.Connecting.RubyDriverMySQL)
+ [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced Rust Driver Wrapper](#Aurora.Connecting.RustDriverMySQL)
+ [Connecting to Aurora MySQL using SSL](#Aurora.Connecting.SSL)

### Connection utilities for Aurora MySQL
<a name="Aurora.Connecting.AuroraMySQL.Utilities"></a>

Some connection utilities you can use are the following:
+ **Command line** – You can connect to an Amazon Aurora DB cluster by using tools like the MySQL command line utility. For more information on using the MySQL utility, see [mysql — the MySQL command-line client](http://dev.mysql.com/doc/refman/8.0/en/mysql.html) in the MySQL documentation.
+ **GUI** – You can use the MySQL Workbench utility to connect by using a UI interface. For more information, see the [Download MySQL workbench](http://dev.mysql.com/downloads/workbench/) page.
+ **AWS drivers**:
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) JDBC Driver](#Aurora.Connecting.JDBCDriverMySQL)
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Python Driver](#Aurora.Connecting.PythonDriverMySQL)
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) ODBC Driver for MySQL](#Aurora.Connecting.ODBCDriverMySQL)
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced NodeJS Wrapper](#Aurora.Connecting.NodeJSDriverMySQL)
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced Ruby Driver Wrapper](#Aurora.Connecting.RubyDriverMySQL)
  + [Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced Rust Driver Wrapper](#Aurora.Connecting.RustDriverMySQL)

### Connecting to Aurora MySQL with the MySQL utility
<a name="Aurora.Connecting.mysql"></a>

Use the following procedure. It assumes that you configured your DB cluster in a private subnet in your VPC. You connect using an Amazon EC2 instance that you configured according to the tutorials in [Tutorial: Create a web server and an Amazon Aurora DB cluster](TUT_WebAppWithRDS.md).

**Note**  
This procedure doesn't require installing the web server in the tutorial, but it does require installing MariaDB 10.5.

**To connect to a DB cluster using the MySQL utility**

1. Log in to the EC2 instance that you're using to connect to your DB cluster.

   You should see output similar to the following.

   ```
   Last login: Thu Jun 23 13:32:52 2022 from {{xxx.xxx.xxx.xxx}}
   
          __|  __|_  )
          _|  (     /   Amazon Linux 2 AMI
         ___|\___|___|
   
   https://aws.amazon.com/amazon-linux-2/
   [ec2-user@ip-10-0-{{xxx.xxx}} ~]$
   ```

1. Type the following command at the command prompt to connect to the primary DB instance of your DB cluster.

   For the `-h` parameter, substitute the endpoint DNS name for your primary instance. For the `-u` parameter, substitute the user ID of a database user account.

   ```
   mysql -h {{primary-instance-endpoint}}.{{AWS_account}}.{{AWS_Region}}.rds.amazonaws.com -P 3306 -u {{database_user}} -p
   ```

   For example:

   ```
   mysql -h my-aurora-cluster-instance.c1xy5example.123456789012.eu-central-1.rds.amazonaws.com -P 3306 -u admin -p
   ```

1. Enter the password for the database user.

   You should see output similar to the following.

   ```
   Welcome to the MariaDB monitor.  Commands end with ; or \g.
   Your MySQL connection id is 1770
   Server version: 8.0.23 Source distribution
   
   Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.
   
   Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
   
   MySQL [(none)]>
   ```

1. Enter your SQL commands.

### Connecting to Aurora MySQL with the Amazon Web Services (AWS) JDBC Driver
<a name="Aurora.Connecting.JDBCDriverMySQL"></a>

The Amazon Web Services (AWS) JDBC Driver is designed as an advanced JDBC wrapper. This wrapper is complementary to and extends the functionality of an existing JDBC driver to help applications take advantage of the features of clustered databases such as Aurora MySQL. The driver is drop-in compatible with the community MySQL Connector/J driver and the community MariaDB Connector/J driver.

To install the AWS JDBC Driver, append the AWS JDBC Driver .jar file (located in the application `CLASSPATH`), and keep references to the respective community driver. Update the respective connection URL prefix as follows:
+ `jdbc:mysql://` to `jdbc:aws-wrapper:mysql://`
+ `jdbc:mariadb://` to `jdbc:aws-wrapper:mariadb://`

For more information about the AWS JDBC Driver and complete instructions for using it, see the [Amazon Web Services (AWS) JDBC Driver GitHub repository](https://github.com/aws/aws-advanced-jdbc-wrapper).

**Note**  
Version 3.0.3 of the MariaDB Connector/J utility drops support for Aurora DB clusters, so we highly recommend moving to the AWS JDBC Driver.

### Connecting to Aurora MySQL with the Amazon Web Services (AWS) Python Driver
<a name="Aurora.Connecting.PythonDriverMySQL"></a>

The Amazon Web Services (AWS) Python Driver is designed as an advanced Python wrapper. This wrapper is complementary to and extends the functionality of the open-source Psycopg driver. The AWS Python Driver supports Python versions 3.8 and higher. You can install the `aws-advanced-python-wrapper` package using the `pip` command, along with the `psycopg` open-source packages.

For more information about the AWS Python Driver and complete instructions for using it, see the [Amazon Web Services (AWS) Python Driver GitHub repository](https://github.com/aws/aws-advanced-python-wrapper).

### Connecting to Aurora MySQL with the Amazon Web Services (AWS) ODBC Driver for MySQL
<a name="Aurora.Connecting.ODBCDriverMySQL"></a>

The AWS ODBC Driver for MySQL is a client driver designed for the high availability of Aurora MySQL. The driver can exist alongside the MySQL Connector/ODBC driver and is compatible with the same workflows.

For more information about the AWS ODBC Driver for MySQL and complete instructions for installing and using it, see the [Amazon Web Services (AWS) ODBC Driver for MySQL](https://github.com/aws/aws-mysql-odbc) GitHub repository.

### Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced NodeJS Wrapper
<a name="Aurora.Connecting.NodeJSDriverMySQL"></a>

The AWS Advanced NodeJS Wrapper is complementary to and extends the functionality of an existing NodeJS driver. It helps applications take advantage of the features of clustered databases such as Aurora MySQL.

For more information about the AWS Advanced NodeJS Wrapper and complete instructions for using it, see the [Amazon Web Services (AWS) Advanced NodeJS Wrapper GitHub repository](https://github.com/aws/aws-advanced-nodejs-wrapper).

### Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced Ruby Driver Wrapper
<a name="Aurora.Connecting.RubyDriverMySQL"></a>

The AWS Advanced Ruby Driver Wrapper builds on top of the community mysql2 driver to help applications take advantage of the features of clustered databases such as Aurora MySQL. It integrates with ActiveRecord through the drop-in `aws_mysql2` adapter. You can install the wrapper by adding the `aws_advanced_ruby_driver_wrapper` gem to your Gemfile, along with the `mysql2` gem, and running `bundle install`.

For more information about the AWS Advanced Ruby Driver Wrapper and complete instructions for using it, see the [AWS Advanced Ruby Driver Wrapper GitHub repository](https://github.com/aws/aws-advanced-ruby-driver-wrapper).

### Connecting to Aurora MySQL with the Amazon Web Services (AWS) Advanced Rust Driver Wrapper
<a name="Aurora.Connecting.RustDriverMySQL"></a>

The AWS Advanced Rust Driver Wrapper builds on top of the community sqlx driver to help applications take advantage of the features of clustered databases such as Aurora MySQL. You can install the wrapper by adding the `aws-advanced-rust-wrapper-sqlx-mysql` crate to your `Cargo.toml` file, or by running `cargo add aws-advanced-rust-wrapper-sqlx-mysql`.

You open connections through the `App` type of the wrapper, and you set wrapper properties in the connection string alongside the properties of the driver.

For more information about the AWS Advanced Rust Driver Wrapper and complete instructions for using it, see the [Amazon Web Services (AWS) Advanced Rust Driver Wrapper GitHub repository](https://github.com/aws/aws-advanced-rust-driver-wrapper).

### Connecting to Aurora MySQL using SSL
<a name="Aurora.Connecting.SSL"></a>

You can use SSL encryption on connections to an Aurora MySQL DB instance. For information, see [TLS connections to Aurora MySQL DB clusters](AuroraMySQL.Security.md#AuroraMySQL.Security.SSL).

To connect using SSL, use the MySQL utility as described in the following procedure. If you are using IAM database authentication, you must use an SSL connection. For information, see [IAM database authentication ](UsingWithRDS.IAMDBAuth.md). 

**Note**  
To connect to the cluster endpoint using SSL, your client connection utility must support Subject Alternative Names (SAN). If your client connection utility doesn't support SAN, you can connect directly to the instances in your Aurora DB cluster. For more information on Aurora endpoints, see [Amazon Aurora endpoint connections](Aurora.Overview.Endpoints.md).

**To connect to a DB cluster with SSL using the MySQL utility**

1. Download the public key for the Amazon RDS signing certificate.

   For information about downloading certificates, see [Using SSL/TLS to encrypt a connection to a DB cluster](UsingWithRDS.SSL.md).

1. Type the following command at a command prompt to connect to the primary instance of a DB cluster with SSL using the MySQL utility. For the `-h` parameter, substitute the endpoint DNS name for your primary instance. For the `-u` parameter, substitute the user ID of a database user account. For the `--ssl-ca` parameter, substitute the SSL certificate file name as appropriate. Type the master user password when prompted.

   `mysql -h mycluster-primary.123456789012.us-east-1.rds.amazonaws.com -u {{admin_user}} -p --ssl-ca={{[full path]}}global-bundle.pem --ssl-verify-server-cert`

You should see output similar to the following.

```
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 350
Server version: 8.0.26-log MySQL Community Server (GPL)

Type 'help;' or '\h' for help. Type '\c' to clear the buffer.

mysql>
```

For general instructions on constructing RDS for MySQL connection strings and finding the public key for SSL connections, see [ Connecting to a DB instance running the MySQL database engine](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html).

## Connecting to an Amazon Aurora PostgreSQL DB cluster
<a name="Aurora.Connecting.AuroraPostgreSQL"></a>

You can connect to a DB instance in your Amazon Aurora PostgreSQL DB cluster using the same tools that you use to connect to a PostgreSQL database. As part of this, you use the same public key for Secure Sockets Layer (SSL) connections. You can use the endpoint and port information from the primary instance or Aurora Replicas in your Aurora PostgreSQL DB cluster in the connection string of any script, utility, or application that connects to a PostgreSQL DB instance. In the connection string, specify the DNS address from the primary instance or Aurora Replica endpoint as the host parameter. Specify the port number from the endpoint as the port parameter.

When you have a connection to a DB instance in your Amazon Aurora PostgreSQL DB cluster, you can run any SQL command that is compatible with PostgreSQL. 

In the details view for your Aurora PostgreSQL DB cluster you can find the cluster endpoint name, status, type, and port number. You use the endpoint and port number in your PostgreSQL connection string. For example, if an endpoint value is `mycluster.cluster-123456789012.us-east-1.rds.amazonaws.com`, then you specify the following values in a PostgreSQL connection string:
+ For host or host name, specify `mycluster.cluster-123456789012.us-east-1.rds.amazonaws.com`
+ For port, specify `5432` or the port value you used when you created the DB cluster

The cluster endpoint connects you to the primary instance for the DB cluster. You can perform both read and write operations using the cluster endpoint. Your DB cluster can also have up to 15 Aurora Replicas that support read-only access to the data in your DB cluster. Each DB instance in the Aurora cluster (that is, the primary instance and each Aurora Replica) has a unique endpoint that is independent of the cluster endpoint. This unique endpoint allows you to connect to a specific DB instance in the cluster directly. The cluster endpoint always points to the primary instance. If the primary instance fails and is replaced, the cluster endpoint points to the new primary instance.

To view the cluster endpoint (writer endpoint), choose **Databases** on the Amazon RDS console and choose the name of the DB cluster to show the DB cluster details.

![Aurora PostgreSQL writer endpoint.](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/images/AuroraPostgreSQLConnect.png)


### Connection utilities for Aurora PostgreSQL
<a name="Aurora.Connecting.AuroraPostgreSQL.Utilities"></a>

Some connection utilities you can use are the following:
+ **Command line** – You can connect to Aurora PostgreSQL DB clusters by using tools like psql, the PostgreSQL interactive terminal. For more information on using the PostgreSQL interactive terminal, see [psql](https://www.postgresql.org/docs/current/app-psql.html) in the PostgreSQL documentation.
+ **GUI** – You can use the pgAdmin utility to connect to Aurora PostgreSQL DB clusters by using a UI interface. For more information, see the [Download](https://www.pgadmin.org/download/) page from the pgAdmin website.
+ **AWS drivers**:
  + [Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) JDBC Driver](#Aurora.Connecting.JDBCDriverPostgreSQL)
  + [Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Python Driver](#Aurora.Connecting.PythonDriverPostgreSQL)
  + [Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Advanced NodeJS Wrapper](#Aurora.Connecting.NodeJSDriverPostgreSQL)
  + [Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Advanced Ruby Driver Wrapper](#Aurora.Connecting.RubyDriverPostgreSQL)
  + [Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Advanced Rust Driver Wrapper](#Aurora.Connecting.RustDriverPostgreSQL)

### Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) JDBC Driver
<a name="Aurora.Connecting.JDBCDriverPostgreSQL"></a>

The Amazon Web Services (AWS) JDBC Driver is designed as an advanced JDBC wrapper. This wrapper is complementary to and extends the functionality of an existing JDBC driver to help applications take advantage of the features of clustered databases such as Aurora PostgreSQL. The driver is drop-in compatible with the community pgJDBC driver.

To install the AWS JDBC Driver, append the AWS JDBC Driver .jar file (located in the application `CLASSPATH`), and keep references to the pgJDBC community driver. Update the connection URL prefix from `jdbc:postgresql://` to `jdbc:aws-wrapper:postgresql://`.

For more information about the AWS JDBC Driver and complete instructions for using it, see the [Amazon Web Services (AWS) JDBC Driver GitHub repository](https://github.com/aws/aws-advanced-jdbc-wrapper).

### Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Python Driver
<a name="Aurora.Connecting.PythonDriverPostgreSQL"></a>

The Amazon Web Services (AWS) Python Driver is designed as an advanced Python wrapper. This wrapper is complementary to and extends the functionality of the open-source Psycopg driver. The AWS Python Driver supports Python versions 3.8 and higher. You can install the `aws-advanced-python-wrapper` package using the `pip` command, along with the `psycopg` open-source packages.

For more information about the AWS Python Driver and complete instructions for using it, see the [Amazon Web Services (AWS) Python Driver GitHub repository](https://github.com/aws/aws-advanced-python-wrapper).

### Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Advanced NodeJS Wrapper
<a name="Aurora.Connecting.NodeJSDriverPostgreSQL"></a>

The AWS Advanced NodeJS Wrapper is complementary to and extends the functionality of an existing NodeJS driver. It helps applications take advantage of the features of clustered databases such as Aurora PostgreSQL.

For more information about the AWS Advanced NodeJS Wrapper and complete instructions for using it, see the [Amazon Web Services (AWS) Advanced NodeJS Wrapper GitHub repository](https://github.com/aws/aws-advanced-nodejs-wrapper).

### Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Advanced Ruby Driver Wrapper
<a name="Aurora.Connecting.RubyDriverPostgreSQL"></a>

The AWS Advanced Ruby Driver Wrapper builds on top of the community pg driver to help applications take advantage of the features of clustered databases such as Aurora PostgreSQL. It integrates with ActiveRecord through the drop-in `aws_postgresql` adapter. You can install the wrapper by adding the `aws_advanced_ruby_driver_wrapper` gem to your Gemfile, along with the `pg` gem, and running `bundle install`.

For more information about the AWS Advanced Ruby Driver Wrapper and complete instructions for using it, see the [AWS Advanced Ruby Driver Wrapper GitHub repository](https://github.com/aws/aws-advanced-ruby-driver-wrapper).

### Connecting to Aurora PostgreSQL with the Amazon Web Services (AWS) Advanced Rust Driver Wrapper
<a name="Aurora.Connecting.RustDriverPostgreSQL"></a>

The AWS Advanced Rust Driver Wrapper builds on top of the community tokio-postgres and sqlx drivers to help applications take advantage of the features of clustered databases such as Aurora PostgreSQL. You can install the wrapper by adding either the `aws-advanced-rust-wrapper-tokio-postgres` crate or the `aws-advanced-rust-wrapper-sqlx-postgres` crate to your `Cargo.toml` file, depending on which driver your application uses. You can also run `cargo add` with that crate name.

You open connections through the `App` type of the wrapper, and you set wrapper properties in the connection string alongside the properties of the driver.

For more information about the AWS Advanced Rust Driver Wrapper and complete instructions for using it, see the [Amazon Web Services (AWS) Advanced Rust Driver Wrapper GitHub repository](https://github.com/aws/aws-advanced-rust-driver-wrapper).

## Troubleshooting Aurora connection failures
<a name="Aurora.Connecting.Troubleshooting"></a>

Common causes of connection failures to a new Aurora DB cluster include the following:
+ **Security group in the VPC doesn't allow access** – Your VPC needs to allow connections from your device or from an Amazon EC2 instance by proper configuration of the security group in the VPC. To resolve, modify your VPC's Security group Inbound rules to allow connections. For an example, see [Tutorial: Create a VPC for use with a DB cluster (IPv4 only)](CHAP_Tutorials.WebServerDB.CreateVPC.md).
+ **Port blocked by firewall rules** – Check the value of the port configured for your Aurora DB cluster. If a firewall rule blocks that port, you can re-create the instance using a different port. 
+ **Incomplete or incorrect IAM configuration** – If you created your Aurora DB instance to use IAM–based authentication, make sure that it's properly configured. For more information, see [IAM database authentication ](UsingWithRDS.IAMDBAuth.md).

For more information about troubleshooting Aurora DB connection issues, see [Can't connect to Amazon RDS DB instance](CHAP_Troubleshooting.md#CHAP_Troubleshooting.Connecting). 