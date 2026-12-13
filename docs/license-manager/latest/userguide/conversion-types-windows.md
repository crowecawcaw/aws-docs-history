

# Eligible license types for Windows and SQL Server in License Manager

**Important**  
Instances that were originally launched from an Amazon provided Amazon Machine Image (AMI) are not eligible for license type conversion to BYOL.

Windows and SQL Server must meet certain requirements in order to be eligible for license type conversion.

**Topics**
+ [SQL Server editions](#conversion-types-windows-sql-editions)
+ [SQL Server versions](#conversion-types-windows-sql-versions)
+ [Usage operation values](#usage-operation-values)
+ [Media compatibility](#media-compatibility)
+ [Conversion paths](#conversion-paths)

## SQL Server editions
<a name="conversion-types-windows-sql-editions"></a>

License Manager supports the following SQL Server editions:
+ SQL Server Standard edition
+ SQL Server Enterprise edition
+ SQL Server Web edition

## SQL Server versions
<a name="conversion-types-windows-sql-versions"></a>

License Manager supports the following SQL Server versions:
+ SQL Server 2005
+ SQL Server 2008
+ SQL Server 2012
+ SQL Server 2014
+ SQL Server 2016
+ SQL Server 2017
+ SQL Server 2019
+ SQL Server 2022
+ SQL Server 2025

## Usage operation values
<a name="usage-operation-values"></a>

A license type conversion changes the usage operation value associated with your instance. Usage operation values for each supported operating system are provided in the following table. For more information, see [AMI billing information fields](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/billing-info-fields.html).


|  Operating system details  |  Usage operation  | 
| --- | --- | 
| Windows Server as BYOL | RunInstances:0800 | 
| Windows Server as BYOL<br />SQL Server (any edition) as BYOL | RunInstances:0800 | 
| Windows Server as license included | RunInstances:0002 | 
| Windows Server as license included<br />SQL Server (any edition) as BYOL | RunInstances:0002 | 
| Windows Server as license included<br />SQL Server Web as license included | RunInstances:0202 | 
| Windows Server as license included<br />SQL Server Standard as license included | RunInstances:0006 | 
| Windows Server as license included<br />SQL Server Enterprise as license included | RunInstances:0102 | 

## Media compatibility
<a name="media-compatibility"></a>

The following table confirms which media can be used on which instance licensing models.

<a name="media-compatibility-table"></a>
<table>
<thead>
  <tr><th>Source</th><th colspan="2">Target</th></tr>
</thead>
<tbody>
  <tr><th></th><td>BYOL</td><td>License included</td></tr>
  <tr><td>AWS provided Windows Server image</td><td>No</td><td>Yes</td></tr>
  <tr><td>AWS provided SQL Server image</td><td>No</td><td>Yes</td></tr>
  <tr><td>Your Windows Server media<sup>1</sup></td><td>Yes</td><td>Yes</td></tr>
  <tr><td>Your SQL Server media<sup>2</sup></td><td>Yes</td><td>Yes</td></tr>
</tbody>
</table>


<sup>1</sup> Denotes that the instance was originally launched from your own imported virtual machine (VM). You can import your VM using a service such as [VM Import/Export](https://docs.aws.amazon.com/vm-import/latest/userguide/what-is-vmimport.html) or [AWS Transform MGN](https://docs.aws.amazon.com/mgn/latest/ug/what-is-application-migration-service.html).

<sup>2</sup> Denotes that you have sourced your own SQL Server installation media (.iso, .exe).

## Conversion paths
<a name="conversion-paths"></a>

The following table confirms if the source license model can be converted to another between BYOL and license included. For more information, see [Convert a license type in License Manager](conversion-procedures.md).

**Important**  
Windows Server as BYOL with SQL Server as license included is an unsupported configuration.
Conversions that are specified as "Not needed" won't change the usage operation value.

<a name="conversion-path-table"></a>
<table>
<thead>
  <tr><th>Source</th><th colspan="6">Target</th></tr>
</thead>
<tbody>
  <tr><th></th><td>Windows Server as BYOL</td><td>Windows Server as license included</td><td>Windows Server as BYOL<br />SQL Server as BYOL</td><td>Windows Server as license included<br />SQL Server as BYOL</td><td>Windows Server as BYOL<br />SQL Server as license included</td><td>Windows Server as license included<br />SQL Server as license included</td></tr>
  <tr><td>Windows Server as BYOL (your media)</td><td>Not needed</td><td>Yes</td><td>Not needed</td><td>Yes<sup>1</sup></td><td>Unsupported</td><td>Yes<sup>1</sup></td></tr>
  <tr><td>Windows Server as license included (your media)</td><td>Yes<sup>2</sup></td><td>Not needed</td><td>Yes<sup>1,</sup><sup>2</sup></td><td>Not needed<sup>3</sup> </td><td>Unsupported</td><td>Yes<sup>1</sup></td></tr>
  <tr><td>Windows Server as license included (AWS provided image)</td><td>No✗</td><td>Not needed</td><td>No✗</td><td>Not needed<sup>3</sup> </td><td>Unsupported</td><td>Yes<sup>3</sup></td></tr>
  <tr><td>Windows Server as BYOL (your media)<br />SQL Server as BYOL (your media)</td><td>Not needed<sup>4</sup></td><td>Yes</td><td>Not needed</td><td>Yes</td><td>Unsupported</td><td>Yes</td></tr>
  <tr><td>Windows Server as license included (your media)<br />SQL Server as BYOL (your media)</td><td>Yes<sup>2</sup></td><td>Not needed<sup>4</sup></td><td>Yes<sup>2</sup></td><td>Not needed</td><td>Unsupported</td><td>Yes</td></tr>
  <tr><td>Windows Server as license included (AWS provided image)<br />SQL Server as BYOL (your media)</td><td>No✗</td><td>Not needed<sup>4</sup></td><td>No✗</td><td>Not needed</td><td>Unsupported</td><td>Yes</td></tr>
  <tr><td>Windows Server as BYOL (your media)<br />SQL Server as license included</td><td>Unsupported</td><td>Unsupported</td><td>Unsupported</td><td>Unsupported</td><td>Unsupported</td><td>Unsupported</td></tr>
  <tr><td>Windows Server as license included (AWS provided image or your media)<br />SQL Server as license included (AWS provided image)</td><td>No✗</td><td>No✗</td><td>No✗</td><td>No✗</td><td>Unsupported</td><td>Not needed</td></tr>
  <tr><td>Windows Server as license included (your media)<br />SQL Server as license included (your media)</td><td>Yes<sup>2,</sup><sup>5,</sup><sup>6</sup></td><td>Yes<sup>5</sup></td><td>Yes<sup>2</sup></td><td>Yes</td><td>Unsupported</td><td>Not needed</td></tr>
  <tr><td>Windows Server as license included (AWS provided image)<br />SQL Server as license included (your media)</td><td>No✗</td><td>Yes<sup>5</sup></td><td>No✗</td><td>Yes</td><td>Unsupported</td><td>Not needed</td></tr>
</tbody>
</table>


✗ You must deploy a new instance with an alternate configuration, as converting to the target license type(s) is not supported. For more information, see [Media compatibility](#media-compatibility).

For other conversion scenarios, you might need to take the following steps to perform a license conversion:

<sup>1</sup> You must first **install** SQL Server before converting to BYOL for SQL Server.

<sup>2</sup> You must first modify your Windows configuration to use your own KMS server for license activation. For more information, see [Convert Windows Server from license included to BYOL](conversion-procedures-windows.md#convert-to-byol).

<sup>3</sup> You must first **install** SQL Server when you convert from a source without SQL Server to a target with SQL Server (regardless of the SQL Server license type).

<sup>4</sup> You must first **uninstall** SQL Server when you convert from a source with SQL Server to a target without SQL Server (regardless of the SQL Server license type).

<sup>5</sup> You must first **uninstall** SQL Server before converting to license-included SQL Server.

<sup>6</sup> You must first perform the steps for <sup>2</sup> and <sup>5</sup>. Once these steps are complete, you must convert the license type to Windows Server as license included, and then convert the license type once more to Windows Server as BYOL.