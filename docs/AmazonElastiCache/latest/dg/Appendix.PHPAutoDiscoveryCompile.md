

# Compiling the source code for the ElastiCache cluster client for PHP

This section covers how to obtain and compile the source code for the ElastiCache Cluster Client for PHP.

There are two packages you need to pull from GitHub and compile; [aws-elasticache-cluster-client-libmemcached](https://github.com/awslabs/aws-elasticache-cluster-client-libmemcached) and [aws-elasticache-cluster-client-memcached-for-php](https://github.com/awslabs/aws-elasticache-cluster-client-memcached-for-php).

**Topics**
+ [Compiling the ElastiCache cluster client for PHP 8.x on Amazon Linux 2023](#Appendix.PHPAutoDiscoveryCompile.AL2023)
+ [Compiling the libmemcached library](#Appendix.PHPAutoDiscoveryCompile.Libmemcached)
+ [Compiling the ElastiCache Memcached auto discovery client for PHP](#Appendix.PHPAutoDiscoveryCompile.Client)

## Compiling the ElastiCache cluster client for PHP 8.x on Amazon Linux 2023
<a name="Appendix.PHPAutoDiscoveryCompile.AL2023"></a>

Use the following procedure to compile the client on Amazon Linux 2023 instead of installing a prebuilt client, for example to build against your own PHP installation. You need `sudo` access and access to GitHub. The `php8.x` branch of `aws-elasticache-cluster-client-memcached-for-php` compiles with PHP 8.3 and PHP 8.4. This branch doesn't compile with PHP 8.5 or later.

**To compile the client for PHP 8.x on Amazon Linux 2023**

1. Launch an Amazon EC2 instance from an Amazon Linux 2023 AMI.

1. Install PHP, the PHP development package, and the build dependencies. The following `dnf` command installs PHP 8.4. Replace `8.4` with your PHP version.

   ```
   sudo dnf install -y php{{8.4}}-cli php{{8.4}}-devel gcc gcc-c++ make autoconf automake libtool zlib-devel openssl-devel git
   ```

1. Compile and install the `aws-elasticache-cluster-client-libmemcached` library. The following commands install the library into `/usr/local/libmemcached`.

   ```
   git clone https://github.com/awslabs/aws-elasticache-cluster-client-libmemcached.git
   cd aws-elasticache-cluster-client-libmemcached
   touch configure.ac aclocal.m4 configure Makefile.am Makefile.in
   mkdir BUILD
   cd BUILD
   ../configure --prefix=/usr/local/libmemcached --with-pic --disable-sasl
   make
   sudo make install
   cd ../..
   ```

1. Compile and install the PHP extension from the `php8.x` branch.

   ```
   git clone https://github.com/awslabs/aws-elasticache-cluster-client-memcached-for-php.git
   cd aws-elasticache-cluster-client-memcached-for-php
   git checkout php8.x
   phpize
   mkdir BUILD
   cd BUILD
   ../configure --with-libmemcached-dir=/usr/local/libmemcached --disable-memcached-sasl
   make
   sudo make install
   ```

   The `make install` command installs `memcached.so` into the PHP extension directory, for example `/usr/lib64/php8.4/modules/`.

1. Create the `/etc/php.d/50-memcached.ini` file to load the extension.

   ```
   echo "extension=memcached.so" | sudo tee /etc/php.d/50-memcached.ini
   ```

1. Verify that PHP loads the extension. The output includes `memcached`.

   ```
   php -m | grep memcached
   ```

## Compiling the libmemcached library
<a name="Appendix.PHPAutoDiscoveryCompile.Libmemcached"></a>

**To compile the aws-elasticache-cluster-client-libmemcached library**

1. Launch an Amazon EC2 instance.

1. Install the library dependencies.
   + On Amazon Linux 201509 AMI

     ```
     sudo yum install gcc gcc-c++ autoconf libevent-devel
     ```
   + On Ubuntu 14.04 AMI

     ```
     sudo apt-get update
     sudo apt-get install libevent-dev gcc g++ make autoconf libsasl2-dev
     ```

1. Pull the repository and compile the code.

   ```
   Download and install [ https://github.com/awslabs/aws-elasticache-cluster-client-libmemcached/archive/v1.0.18.tar.gz]( https://github.com/awslabs/aws-elasticache-cluster-client-libmemcached/archive/v1.0.18.tar.gz)
   ```

## Compiling the ElastiCache Memcached auto discovery client for PHP
<a name="Appendix.PHPAutoDiscoveryCompile.Client"></a>

The following sections describe how to compile the ElastiCache Memcached Auto Discovery Client

**Topics**
+ [Compiling the ElastiCache Memcached client for PHP 7](#Appendix.PHPAudiscoveryCompile.Client.PHP7)
+ [Compiling the ElastiCache Memcached client for PHP 5](#Appendix.PHPAudiscoveryCompile.PHP5)

### Compiling the ElastiCache Memcached client for PHP 7
<a name="Appendix.PHPAudiscoveryCompile.Client.PHP7"></a>

Run the following set of commands under the code directory. In these commands, replace {{<libmemcached-install-directory>}} with the path where you installed the `aws-elasticache-cluster-client-libmemcached` library in the previous step. If you compiled and installed with the default prefix, this path is typically `/usr/local`.

```
git clone https://github.com/awslabs/aws-elasticache-cluster-client-memcached-for-php.git
cd aws-elasticache-cluster-client-memcached-for-php 
git checkout php7
sudo yum install php70-devel
phpize
./configure --with-libmemcached-dir={{<libmemcached-install-directory>}} --disable-memcached-sasl
make
make install
```

**Note**  
You can statically link the libmemcached library into the PHP binary so it can be ported across various Linux platforms. To do that, run the following command before `make`:  

```
sed -i "s#-lmemcached#{{<libmemcached-install-directory>}}/lib/libmemcached.a -lcrypt -lpthread -lm -lstdc++ -lsasl2#" Makefile 
```

### Compiling the ElastiCache Memcached client for PHP 5
<a name="Appendix.PHPAudiscoveryCompile.PHP5"></a>

Compile the `aws-elasticache-cluster-client-memcached-for-php` by running the following commands under the `aws-elasticache-cluster-client-memcached-for-php/` folder. In these commands, replace {{<libmemcached-install-directory>}} with the path where you installed the `aws-elasticache-cluster-client-libmemcached` library. If you compiled and installed with the default prefix, this path is typically `/usr/local`.

```
git clone https://github.com/awslabs/aws-elasticache-cluster-client-memcached-for-php.git
cd aws-elasticache-cluster-client-memcached-for-php 
sudo yum install zlib-devel
phpize
./configure --with-libmemcached-dir={{<libmemcached-install-directory>}}
make
make install
```