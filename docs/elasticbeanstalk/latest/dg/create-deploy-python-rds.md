

# Adding an Amazon RDS DB instance to your Python Elastic Beanstalk environment

This topic provides instructions to create an Amazon RDS using the Elastic Beanstalk console. You can use an Amazon Relational Database Service (Amazon RDS) DB instance to store data gathered and modified by your application. The database can be coupled to your environment and managed by Elastic Beanstalk, or it can be created as decoupled and managed externally by another service. In these instructions the database is coupled to your environment and managed by Elastic Beanstalk. For more information about integrating an Amazon RDS with Elastic Beanstalk, see [Adding a database to your Elastic Beanstalk environment](using-features.managing.db.md).

**Topics**
+ [Adding a DB instance to your environment](#python-rds-create)
+ [Downloading a driver](#python-rds-drivers)
+ [Connecting to a database](#python-rds-connect)

## Adding a DB instance to your environment
<a name="python-rds-create"></a>

**To add a DB instance to your environment**

1. Open the [Elastic Beanstalk console](https://console.aws.amazon.com/elasticbeanstalk), and in the **Regions** list, select your AWS Region.

1. In the navigation pane, choose **Environments**, and then choose the name of your environment from the list.

1. In the navigation pane, choose **Configuration**.

1. In the **Database** configuration category, choose **Edit**.

1. Choose a DB engine, and enter a user name and password.

1. To save the changes choose **Apply** at the bottom of the page.

Adding a DB instance takes about 10 minutes. When the environment update is complete, the DB instance's hostname and other connection information are available to your application through the following environment properties:


| Property name | Description | Property value | 
| --- | --- | --- | 
| `RDS_HOSTNAME` | The hostname of the DB instance. | On the **Connectivity & security** tab on the Amazon RDS console: **Endpoint**. | 
| `RDS_PORT` | The port where the DB instance accepts connections. The default value varies among DB engines. | On the **Connectivity & security** tab on the Amazon RDS console: **Port**. | 
| `RDS_DB_NAME` | The database name, **ebdb**. | On the **Configuration** tab on the Amazon RDS console: **DB Name**. | 
| `RDS_USERNAME` | The username that you configured for your database. | On the **Configuration** tab on the Amazon RDS console: **Master username**. | 
| `RDS_PASSWORD` | The password that you configured for your database. | Not available for reference in the Amazon RDS console. | 

For more information about configuring a database instance coupled with an Elastic Beanstalk environment, see [Adding a database to your Elastic Beanstalk environment](using-features.managing.db.md).

## Downloading a driver
<a name="python-rds-drivers"></a>

Add the database driver to your project's [requirements file](python-configuration-requirements.md).

**Example requirements.txt – Django with MySQL**  

```text
Django==5.2.19
mysqlclient==2.3.2
```

The `mysqlclient` package is built from source when it's installed, so it needs the MariaDB client development libraries. The platform's Python already includes its header files, and a C compiler is preinstalled. Use the [packages](customize-containers-ec2.md#linux-packages) key in a [configuration file](ebextensions.md) to install the libraries. The following example installs the build dependencies for `mysqlclient` on Amazon Linux 2023 platform branches.

**Example .ebextensions/mysqlclient.config**  

```yaml
packages:
  yum:
    mariadb-connector-c-devel: []
```

**Common driver packages for Python**
+ **MySQL** – `mysqlclient`
+ **PostgreSQL** – `psycopg2`
+ **Oracle** – `cx_Oracle`
+ **SQL Server** – `adodbapi`

For more information see [Python DatabaseInterfaces](https://wiki.python.org/moin/DatabaseInterfaces) and [Django 5.2 - supported databases](https://docs.djangoproject.com/en/5.2/ref/databases/).

## Connecting to a database
<a name="python-rds-connect"></a>

Elastic Beanstalk provides connection information for attached DB instances in environment properties. Use `os.environ['{{VARIABLE}}']` to read the properties and configure a database connection.

**Example Django settings file – DATABASES dictionary**  

```python
import os

if 'RDS_HOSTNAME' in os.environ:
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.mysql',
            'NAME': os.environ['RDS_DB_NAME'],
            'USER': os.environ['RDS_USERNAME'],
            'PASSWORD': os.environ['RDS_PASSWORD'],
            'HOST': os.environ['RDS_HOSTNAME'],
            'PORT': os.environ['RDS_PORT'],
        }
    }
```