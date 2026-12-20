

# Previous versions of the Athena JDBC 4.x driver

We highly recommended that you use the [latest version](jdbc-v4-driver.md) of the JDBC 4.x driver. The latest version of the driver contains the most recent improvements and fixes. Use an older version only if your application experiences incompatibilities with the latest version.

## JDBC driver uber jar
<a name="jdbc-v4-driver-download-uber-jar-previous"></a>

To download an uber jar that packages the driver and all its dependencies in the same `.jar` file, choose a driver version. This package is commonly used for third-party SQL clients.
+ [4.0.0 uber jar](https://aws-analytics-downloads-us-east-1.s3.us-east-1.amazonaws.com/athena/JDBC/4.0.0/athena-jdbc-4.0.0-with-dependencies.jar)

## JDBC driver lean jar
<a name="jdbc-v4-driver-download-lean-jar"></a>

To download a `.zip` file that contains the lean `.jar` for the driver and separate `.jar` files for its dependencies, choose a driver version. This package is commonly used for custom applications that might have dependencies that conflict with the driver's dependencies. It lets you choose which driver dependencies to include and which to exclude if your application already contains one or more of them.
+ [4.0.0 lean jar](https://aws-analytics-downloads-us-east-1.s3.us-east-1.amazonaws.com/athena/JDBC/4.0.0/athena-jdbc-4.0.0-lean-jar-and-separate-dependencies-jars.zip)